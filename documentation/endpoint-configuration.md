# Endpoint Configuration

## 1. Overview

This document describes the endpoints monitored by the Wazuh Manager within the cybersecurity homelab.

Wazuh agents are installed on selected Linux and Windows machines to collect endpoint information, monitor system activities, and forward security events to the centralized Wazuh Manager.

## 2. Endpoint Inventory

The current deployment consists of three monitored endpoints distributed across two network zones.

| Agent ID | Hostname | IP Address | Operating System | Network Zone |
|---|---|---|---|---|
| 001 | Ubuntu-C01 | 192.168.100.198 | Ubuntu 24.04 LTS | Endpoint |
| 002 | Windows-C01 | 192.168.100.197 | Windows 11 Pro | Endpoint |
| 003 | Ubuntu-S01 | 10.10.10.3 | Ubuntu 24.04 LTS | Server |

All endpoints are registered under the default Wazuh agent group.

## 3. Endpoint Roles

### Ubuntu-C01
- Operating System: Ubuntu 24.04 LTS
- Network Zone: Endpoint
- IP Address: 192.168.100.198
- Role: Linux client endpoint

### Windows-C01
- Operating System: Windows 11 Pro
- Network Zone: Endpoint
- IP Address: 192.168.100.197
- Role: Windows client endpoint

### Ubuntu-S01
- Operating System: Ubuntu 24.04 LTS
- Network Zone: Server
- IP Address: 10.10.10.3
- Role: Linux server endpoint

## 4. Wazuh Agent Management

All three endpoints have Wazuh agents registered with the centralized Wazuh Manager.

Agent management includes:
- Agent registration and enrollment.
- Endpoint connectivity monitoring.
- Security event collection.
- Centralized configuration management.
- Security alert monitoring.

## 5. Verification

Endpoint registration and inventory information can be verified through:

- Wazuh Dashboard → Agents Management.
- Wazuh Manager agent management commands.
- Endpoint agent service status.

## 6. Future Improvements

- Configure endpoint-specific monitoring policies.
- Implement File Integrity Monitoring (FIM).
- Develop detection rules for suspicious endpoint activities.
- Integrate endpoint alerts with security investigation workflows.