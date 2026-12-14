# wazuh-soc-homelab
Building a SOC monitoring and defensive security lab using Wazuh SIEM, Docker and Kali Linux.

# Wazuh SOC Homelab

A hands-on Security Operations Center (SOC) and defensive security lab built using Wazuh SIEM, Docker, and Kali Linux.

## Project Overview

This project documents the deployment and practical use of Wazuh for endpoint monitoring, security event detection, log analysis, and incident investigation.

The lab runs on Kali Linux inside a virtual machine on an Apple Silicon Mac.

## Lab Environment

| Component | Configuration |
|---|---|
| Host machine | MacBook Air M4 |
| Virtualization | UTM |
| Operating System | Kali Linux ARM64 |
| SIEM Platform | Wazuh 4.14.11 |
| Deployment | Docker Compose |
| Endpoint Agent | Wazuh Agent 4.14.11 |
| Monitoring Dashboard | Wazuh Dashboard |

## Implemented Labs

### 1. Wazuh Deployment
- Deployed Wazuh Indexer, Manager, and Dashboard using Docker Compose.
- Configured certificates and local service access.
- Verified container status and dashboard availability.

### 2. Endpoint Agent Integration
- Installed Wazuh Agent on Kali Linux ARM64.
- Registered endpoint: `kali-aninda-lab`.
- Verified successful connection to Wazuh Manager.
- Confirmed agent status as Active.

### 3. SSH Authentication Failure Detection
- Enabled SSH service on Kali Linux.
- Generated a controlled failed SSH authentication attempt.
- Examined authentication events using systemd journal.
- Verified Wazuh event collection and detection.

### 4. Alert Investigation

| Attribute | Finding |
|---|---|
| Agent | kali-aninda-lab |
| Rule ID | 5760 |
| Rule Level | 5 |
| Description | sshd: authentication failed |
| Username | aninda |
| Source IP | 127.0.0.1 |
| Log source | journald |

**Result:** Wazuh successfully detected and recorded the controlled SSH authentication failure.

## Skills Demonstrated

- SIEM deployment and configuration
- Linux system administration
- Docker and Docker Compose
- Endpoint monitoring
- Linux authentication log analysis
- Security alert investigation
- Wazuh detection rules
- MITRE ATT&CK awareness

## Project Status

**Ongoing**

Future practical labs:
- File Integrity Monitoring (FIM)
- Vulnerability Detection
- SSH brute-force detection
- Active Response and IP blocking
- Linux security hardening
- Incident response and reporting

## Disclaimer

This project is conducted in a personal, isolated cybersecurity lab for educational purposes. All security testing is performed on systems under my control.

---

**Author:** Aninda Mazumder  
**Project:** Wazuh SOC Homelab
