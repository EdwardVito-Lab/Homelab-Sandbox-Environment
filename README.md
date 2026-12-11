# Cybersecurity Homelab | SOC & Network Security Lab

A personal cybersecurity homelab designed to simulate a small enterprise network environment for hands-on learning, security monitoring, threat detection, and incident investigation.

This project focuses on building practical experience with Security Operations Center (SOC) workflows, endpoint monitoring, network security, and defensive security tools.

## 🎯 Project Objectives

- Build and manage a segmented virtual network environment.
- Implement centralized security monitoring and log management.
- Monitor endpoint activities and identify suspicious behavior.
- Explore network traffic monitoring and intrusion detection.
- Simulate security events and investigate potential threats.
- Develop practical skills in SOC operations, threat detection, and incident response.

## 🏗️ Lab Architecture

The lab consists of two physical machines:

1. **SOC Machine:** Hosts the Wazuh SIEM platform using Docker.
2. **Virtualization Machine:** Runs the virtual network infrastructure and endpoints using VMware Workstation.

### Network Topology


![Cybersecurity Homelab Network Diagram](images/network-topology.png)

### Infrastructure Overview

| Component | Technology | Purpose |
|---|---|---|
| Firewall / Router | MikroTik CHR | Network routing, segmentation, and firewall management |
| SIEM | Wazuh | Centralized log collection, security monitoring, and alerting |
| Containerization | Docker | Deployment and management of Wazuh components |
| Virtualization | VMware Workstation | Virtual machine and network environment |
| Client Endpoint | Ubuntu Desktop | Linux endpoint monitoring |
| Client Endpoint | Windows 11 | Windows endpoint monitoring |
| Server Endpoint | Ubuntu Server | Server monitoring and security logging |
| Testing Machine | Kali Linux | Internal security testing and attack simulation |

*Additional components, including Suricata IDS/IPS, may be integrated as the lab evolves.*

## 🛠️ Technologies & Tools

| Category | Tools |
|---|---|
| SIEM / Security Monitoring | Wazuh |
| Network Security | MikroTik CHR |
| Intrusion Detection | Suricata (planned) |
| Virtualization | VMware Workstation |
| Containerization | Docker |
| Operating Systems | Ubuntu, Windows 11, Kali Linux |

## 🔍 Implemented Features

- [x] Virtual network infrastructure using VMware Workstation.
- [x] MikroTik CHR deployment and basic network configuration.
- [x] Network segmentation and inter-network connectivity.
- [x] Firewall configuration and traffic control.
- [x] Wazuh single-node deployment using Docker.
- [x] Wazuh agent deployment on Ubuntu and Windows endpoints.
- [x] Centralized endpoint log collection and security monitoring.
- [ ] Suricata IDS/IPS integration.
- [ ] Network intrusion detection and traffic analysis.
- [ ] Security event simulation and investigation.
- [ ] Incident response documentation and playbooks.

## 🧪 Planned Security Exercises

The lab will be used to conduct controlled security exercises, including:

- Authentication monitoring and brute-force detection.
- Suspicious process and command execution monitoring.
- File integrity monitoring.
- Privilege escalation detection.
- Network reconnaissance and port scanning detection.
- Malware behavior and suspicious activity analysis.
- Investigation and triage of security alerts.

All security testing is performed within the isolated lab environment.

## 📊 Learning Outcomes

This project is intended to develop practical knowledge and experience in:

- SIEM deployment and administration.
- Endpoint Detection and Monitoring.
- Log analysis and security event correlation.
- Network segmentation and firewall administration.
- Threat detection and security investigation.
- SOC alert triage and incident response workflows.

## 📁 Repository Structure

```text
cybersecurity-homelab/
│
├── README.md
│
├── images/
│   └── network-topology.png
│
├── documentation/
│   ├── network-configuration.md
│   ├── wazuh-deployment.md
│   ├── endpoint-configuration.md
│   └── suricata-integration.md
│
├── investigations/
│   └── README.md
│
└── screenshots/
    ├── wazuh-dashboard/
    └── security-alerts/
```

## 🚀 Project Status

This homelab is an ongoing personal learning project. Its infrastructure and capabilities will continue to evolve as additional security tools, detection rules, and investigation scenarios are implemented.

**Disclaimer:** This environment is intended for educational purposes and authorized security testing only.