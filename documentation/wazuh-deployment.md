# Wazuh Deployment

## 1. Overview

Wazuh is deployed using Docker Compose on the SOC laptop. The deployment uses a single-node architecture consisting of three main components: Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard.

The deployment provides centralized security monitoring, endpoint log collection, security event analysis, and alert visualization.

### Deployment Information

| Component | Configuration |
|---|---|
| Deployment Method | Docker Compose |
| Architecture | Single-node |
| Wazuh Version | 4.9.0 |
| Host Machine | SOC Laptop |
| Container Runtime | Docker |

## 2. Architecture

The deployment consists of three separate Docker containers.

### Wazuh Manager

Responsible for receiving endpoint data, analyzing collected events, applying detection rules, and generating security alerts.

### Wazuh Indexer

Responsible for storing and indexing security events to support searching, analysis, and retrieval.

### Wazuh Dashboard

Provides a web-based interface for monitoring endpoints, reviewing security alerts, and investigating events.

## 3. Docker Configuration

The deployment is managed through Docker Compose.

### Container Images

| Container | Docker Image |
|---|---|
| wazuh.manager | wazuh/wazuh-manager:4.9.0 |
| wazuh.indexer | wazuh/wazuh-indexer:4.9.0 |
| wazuh.dashboard | wazuh/wazuh-dashboard:4.9.0 |

### Persistent Storage

Docker named volumes are used to preserve application data and configuration across container restarts.

Important volumes include:

- `wazuh_etc`: Wazuh configuration.
- `wazuh_logs`: Wazuh application logs.
- `wazuh_queue`: Wazuh queue data.
- `wazuh-indexer-data`: Indexer data.
- `wazuh-dashboard-config`: Dashboard configuration.

## 4. Network Configuration

The following ports are published by the Docker Compose deployment.

| Host Port | Container Port | Protocol | Service |
|---|---|---|---|
| 443 | 5601 | TCP | Wazuh Dashboard |
| 1514 | 1514 | TCP | Agent communication |
| 1515 | 1515 | TCP | Agent enrollment |
| 514 | 514 | UDP | Syslog |
| 55000 | 55000 | TCP | Wazuh API |
| 9200 | 9200 | TCP | Wazuh Indexer |

### Agent Communication

Endpoints communicate with the Wazuh Manager using the agent communication and enrollment services.

The Wazuh Dashboard communicates with the Manager API and Indexer to retrieve monitoring information and security events.

## 5. Security Considerations

- Credentials should be stored outside the publicly accessible repository.
- Docker containers use persistent volumes for application data.
- TLS certificates are mounted into the relevant containers.
- Access to management interfaces should be restricted to authorized devices.
- Published Docker ports should be protected by appropriate host firewall policies.

## 6. Deployment Verification

The following command can be used to inspect container status:

```bash
docker compose ps
```

Container logs can be inspected using:

```bash
docker compose logs --tail 50 wazuh.manager
docker compose logs --tail 50 wazuh.indexer
docker compose logs --tail 50 wazuh.dashboard
```

## 7. Current Deployment Status

- [x] Wazuh Manager deployed.
- [x] Wazuh Indexer deployed.
- [x] Wazuh Dashboard deployed.
- [x] Docker Compose configuration established.
- [x] Persistent storage configured.
- [x] TLS certificates configured.
- [x] Ubuntu endpoint agent connected.
- [x] Windows endpoint agent connected.

## 8. Future Improvements

- Integrate Suricata IDS alerts.
- Develop custom detection rules.
- Configure additional monitoring and alerting.
- Document security investigation workflows.
