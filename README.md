[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![CESAE Digital](https://img.shields.io/badge/CESAE-Digital-blue)](https://www.cesae.pt/)
[![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-00A6D6)](https://wazuh.com/)
[![Suricata](https://img.shields.io/badge/Suricata-IDS-EF3B2D)](https://suricata.io/)

# 🔍 Wazuh SIEM — Suricata IDS Integration

> **Network Intrusion Detection with Suricata integrated into Wazuh SIEM** | Real-time threat detection, automated blocking & active response

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Installation & Configuration](#installation--configuration)
- [Attack Simulations & Detection Results](#attack-simulations--detection-results)
- [Active Response — Automated NMAP Blocking](#active-response--automated-nmap-blocking)
- [MITRE ATT&CK Mapping](#mitre-attck-mapping)
- [Troubleshooting](#troubleshooting)
- [Key Learnings & Corrections](#key-learnings--corrections)
- [References](#references)

---

## Overview

This project implements a **Network Intrusion Detection System (NIDS)** using Suricata, fully integrated with Wazuh SIEM for centralized security monitoring, alerting, and automated threat response.

The integration enables real-time detection of network-based attacks including port scanning, vulnerability reconnaissance, and denial-of-service attempts, with alerts correlated and displayed in the Wazuh dashboard alongside host-based detections.

### Key Capabilities

- **Real-time network traffic analysis** via Suricata on the monitored host
- **Centralized alert correlation** through Wazuh SIEM dashboard
- **Automated IP blocking** using Wazuh Active Response triggered by Suricata alerts
- **Multi-vector detection** combining NIDS (Suricata) with HIDS (Wazuh Agent)
- **Emerging Threats ruleset** with automatic updates via `suricata-update`

### IDS Types Implemented

| Type | Tool | Function |
|------|------|----------|
| **NIDS** (Network-based) | Suricata | Monitors network traffic, analyzes packets and flows |
| **HIDS** (Host-based) | Wazuh Agent | Monitors host activity — logs, file integrity, processes |

---

## Architecture

```
┌─────────────────────────┐     ┌────────────────────────────────┐     ┌─────────────────────────┐
│    Kali Linux           │     │   Ubuntu 22.04 (Victim)        │     │   Wazuh Server          │
│    (Attacker)           │────▶│   Suricata + Wazuh Agent       │────▶│   Manager + Dashboard   │
│                         │     │                                │     │                         │
│  Tools:                 │     │  Services:                     │     │  Services:              │
│  ├─ NMAP (recon)        │     │  ├─ Suricata 8.0.3 (NIDS)      │     │  ├─ wazuh-manager       │
│  ├─ GoldenEye (DoS)     │     │  ├─ Apache2 (web server)       │     │  ├─ wazuh-indexer       │
│  └─ Hydra (brute force) │     │  ├─ Wazuh Agent                │     │  └─ wazuh-dashboard     │
│                         │     │  └─ YARA (malware detection)   │     │                         │
└─────────────────────────┘     └────────────────────────────────┘     └─────────────────────────┘
         Attack Traffic ──────────▶ Suricata captures & alerts ────────▶ Wazuh correlates & responds
```

### Data Flow

1. **Attacker** sends malicious traffic to the victim machine
2. **Suricata** captures packets on the network interface, matches against ET Open signatures, and logs alerts to `/var/log/suricata/eve.json`
3. **Wazuh Agent** reads the Suricata JSON logs and forwards events to the Wazuh Server
4. **Wazuh Manager** processes alerts, applies rules, and triggers Active Response if configured
5. **Wazuh Dashboard** displays correlated alerts for analysis and investigation

---

## Technologies

| Component | Version | Purpose |
|-----------|---------|---------|
| **Suricata** | 8.0.3 | Network Intrusion Detection System |
| **Wazuh** | 4.x | SIEM — Security Information and Event Management |
| **Ubuntu** | 22.04 LTS | Victim/Agent operating system |
| **Kali Linux** | Latest | Attack simulation platform |
| **Apache2** | 2.4.x | Web server (DoS target) |
| **NMAP** | 7.x | Network reconnaissance tool |
| **GoldenEye** | Latest | HTTP DoS simulation tool |
| **ET Open Rules** | Latest | Emerging Threats signature database |

---

## Installation & Configuration

### Prerequisites

- Wazuh Server installed and operational
- Wazuh Agent installed and connected on the victim machine
- Apache2 installed and running on the victim (required for DoS testing)
- Kali Linux VM available for attack simulation

### Step 1 — Install Suricata (Victim Machine)

```bash
sudo add-apt-repository -y ppa:oisf/suricata-stable
sudo apt-get update
sudo apt-get install suricata -y
```

Verify installation:

```bash
suricata -V
```

### Step 2 — Download & Update Rules

Use `suricata-update` for automatic rule management compatible with the installed version:

```bash
sudo suricata-update
```

Rules are installed to `/var/lib/suricata/rules/`.

> ⚠️ **Note:** Avoid manually downloading version-specific rule archives (e.g., `emerging.rules.tar.gz` for Suricata 6.0.8). The `suricata-update` tool ensures compatibility with the installed Suricata version.

### Step 3 — Configure Suricata

Identify the network interface:

```bash
ip a
```

Edit the configuration file:

```bash
sudo nano /etc/suricata/suricata.yaml
```

Key settings to configure:

```yaml
# Network variables
HOME_NET: "<VICTIM_IP>"
EXTERNAL_NET: "any"

# Rule path (suricata-update location)
default-rule-path: /var/lib/suricata/rules
rule-files:
  - "*.rules"

# Capture interface
af-packet:
  - interface: enp0s3    # Adjust to your interface

# Statistics
stats:
  enabled: yes
```

> ⚠️ **YAML is indentation-sensitive.** A single extra space can prevent Suricata from starting. Always validate with `suricata -T` before restarting.

Validate and restart:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl restart suricata
sudo systemctl status suricata
```

### Step 4 — Integrate with Wazuh Agent

Edit the Wazuh agent configuration on the victim machine:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add before the final `</ossec_config>`:

```xml
<localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
</localfile>
```

Restart the agent:

```bash
sudo systemctl restart wazuh-agent
```

---

## Attack Simulations & Detection Results

### Test 1 — NMAP Reconnaissance

**Attack command (from Kali):**

```bash
nmap -sS --script=vuln <VICTIM_IP>
```

**Detection results in Wazuh:**

| Alert Description | Rule ID | Level | Count |
|-------------------|---------|-------|-------|
| Suricata: ET SCAN Nmap Scripting Engine User-Agent Detected | 86601 | 3 | 3,500+ |
| Web server 400 error code | 31101 | 5 | Multiple |
| Multiple web server 400 error codes from same source IP | 31151 | 10 | Multiple |

**Total alerts generated:** 3,539 hits

✅ **Result:** Suricata successfully detected the NMAP scan and Wazuh correlated multiple alert types from both network (Suricata) and application (Apache) layers.

---

### Test 2 — GoldenEye DoS Attack

**Attack command (from Kali):**

```bash
git clone https://github.com/jseidl/GoldenEye.git
cd GoldenEye
python3 goldeneye.py http://<VICTIM_IP>
```

**Detection results in Wazuh:**

| Alert Description | Rule ID | Level | Significance |
|-------------------|---------|-------|--------------|
| Agent event queue is 90% full | 202 | 7 | Agent overloaded by event flood |
| Agent event queue is back to normal load | 205 | 3 | Recovery after attack stopped |

**GoldenEye output:** 6,202 strikes with "Server may be DOWN!" indicating successful service degradation.

⚠️ **Result:** Suricata did not directly detect the GoldenEye DoS pattern (no specific signature in ET Open rules). However, **indirect indicators** were clearly visible:

- Agent event queue saturation (90% full)
- Mass HTTP errors in Apache logs
- Abnormal connection volume from single source IP
- Web server performance degradation

> Custom Suricata rules would be required for direct GoldenEye detection based on its specific HTTP flood pattern.

---

## Active Response — Automated NMAP Blocking

### Configuration (Wazuh Server)

The Active Response mechanism automatically blocks the attacker's IP when Suricata detects an NMAP scan.

**Added to the Wazuh Server `ossec.conf`:**

```xml
<command>
    <name>firewall-drop</name>
    <executable>firewall-drop</executable>
    <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
    <disabled>no</disabled>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>86601</rules_id>
    <timeout>300</timeout>
</active-response>
```

> ⚠️ **Critical:** The correct XML tag is `<rules_id>` (plural with **s**), not `<rule_id>`. Using `rule_id` causes the error: *"Invalid element in the configuration: 'rule_id'"* and prevents the Wazuh Manager from starting.

### How It Works

```
NMAP Scan → Suricata Alert (Rule 86601) → Wazuh Agent forwards to Manager
    → Manager triggers Active Response → firewall-drop script executes on Agent
    → iptables DROP rule added for attacker IP → Blocked for 300 seconds
```

### Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `command` | firewall-drop | Adds iptables DROP rule for the source IP |
| `location` | local | Executes on the agent that detected the attack |
| `rules_id` | 86601 | Suricata: ET SCAN Nmap Scripting Engine Detected |
| `timeout` | 300 | Block duration in seconds (5 minutes) |

### Verification

After triggering an NMAP scan, verify the block on the victim machine:

```bash
sudo iptables -L -n | grep <ATTACKER_IP>
```

Expected output:

```
DROP    all  --  <ATTACKER_IP>    0.0.0.0/0
```

The rule is automatically removed after the timeout period.

---

## MITRE ATT&CK Mapping

| Tactic | Technique | ID | Detection Method |
|--------|-----------|-----|-----------------|
| **Reconnaissance** | Active Scanning: Vulnerability Scanning | T1595.002 | Suricata NMAP detection (Rule 86601) |
| **Reconnaissance** | Active Scanning: Scanning IP Blocks | T1595.001 | Suricata network monitoring |
| **Impact** | Endpoint Denial of Service | T1499 | Agent queue saturation, HTTP error correlation |
| **Impact** | Network Denial of Service | T1498 | Traffic anomaly detection |

---

## Troubleshooting

### Suricata fails to start

```bash
# Validate configuration
sudo suricata -T -c /etc/suricata/suricata.yaml

# Check logs
sudo journalctl -u suricata --no-pager | tail -30
```

Common causes: YAML indentation errors, incorrect interface name, invalid rule path.

### Wazuh Manager fails after Active Response configuration

```bash
sudo journalctl -u wazuh-manager --no-pager | tail -20
```

Common cause: Using `<rule_id>` instead of `<rules_id>`.

### Agent not connecting to server

```bash
# Check configured server address
grep "<address>" /var/ossec/etc/ossec.conf

# Verify connectivity
ss -an | grep 1514
```

Common cause: Server IP changed between environments (e.g., school vs. home network).

### Suricata generates no alerts

```bash
# Check if Suricata is capturing traffic
tail -f /var/log/suricata/eve.json

# Verify interface configuration
grep "interface" /etc/suricata/suricata.yaml
ip a
```

### Active Response blocks wrong IP (e.g., server IP)

```bash
# View all iptables rules
sudo iptables -L -n --line-numbers

# Remove specific block
sudo iptables -D INPUT -s <IP> -j DROP

# Emergency: flush all rules
sudo iptables -F
```

---

## Key Learnings & Corrections

During implementation, several issues were identified and corrected from the original lab documentation:

| # | Original Issue | Correction Applied |
|---|---------------|-------------------|
| 1 | Manual rule download for Suricata 6.0.8 (version mismatch) | Use `suricata-update` for automatic version-compatible rules |
| 2 | `chmod 777` on rule files (security risk) | Default permissions from `suricata-update` are correct |
| 3 | Rule path `/etc/suricata/rules/` incorrect with `suricata-update` | Correct path: `/var/lib/suricata/rules/` |
| 4 | Em-dash character in nmap command (`–` vs `--`) | Use double hyphens: `--script=vuln` |
| 5 | Apache2 not listed as prerequisite for GoldenEye | Added as explicit prerequisite |
| 6 | Configuration file path not specified | Explicitly documented: `/etc/suricata/suricata.yaml` |
| 7 | `add-apt-repository` without `-y` flag | Added `-y` for headless/non-GUI environments |
| 8 | `<rule_id>` tag in Active Response (invalid) | Corrected to `<rules_id>` (plural) |

---

## Essential Commands Reference

```bash
# --- SURICATA ---
suricata -V                                       # Check version
sudo suricata-update                              # Update rules
sudo suricata -T -c /etc/suricata/suricata.yaml   # Validate config
sudo systemctl restart suricata                   # Restart service
tail -f /var/log/suricata/eve.json                # Monitor alerts live

# --- WAZUH AGENT ---
sudo systemctl restart wazuh-agent                # Restart agent
grep "<address>" /var/ossec/etc/ossec.conf        # Check server IP

# --- WAZUH SERVER ---
sudo systemctl restart wazuh-manager              # Restart manager
/var/ossec/bin/agent_control -l                   # List connected agents

# --- ACTIVE RESPONSE ---
sudo iptables -L -n | grep <IP>                  # Check if IP is blocked
sudo iptables -D INPUT -s <IP> -j DROP           # Manual unblock

# --- ATTACK SIMULATION (Kali) ---
nmap -sS --script=vuln <VICTIM_IP>               # Vulnerability scan
python3 goldeneye.py http://<VICTIM_IP>           # HTTP DoS
```

---

## References

- [Wazuh Documentation — Suricata Integration](https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html)
- [Suricata Official Documentation](https://docs.suricata.io/)
- [Emerging Threats Open Rules](https://rules.emergingthreats.net/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Suricata-Update Documentation](https://suricata-update.readthedocs.io/)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

*Developed as part of DETECT Cybersecurity Training Program | CESAE Digital*
