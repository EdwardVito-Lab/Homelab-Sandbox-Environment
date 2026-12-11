# Backup and Recovery

## 1. Overview

This document describes the backup and recovery procedures for the cybersecurity homelab infrastructure.

The objective is to preserve essential network configurations, application configurations, persistent data, and virtual machine environments to support infrastructure restoration in case of configuration errors, data loss, or system failure.

### Infrastructure Components

| Component | Technology | Backup Scope |
|---|---|---|
| Firewall / Router | MikroTik CHR | Router configuration exports |
| SIEM Platform | Wazuh | Application configuration, certificates, and persistent data |
| Containerization | Docker | Docker Compose configuration and named volumes |
| Virtualization | VMware Workstation | Virtual machine files and snapshots |

## 2. MikroTik CHR Backup

MikroTik CHR configuration is backed up using RouterOS configuration exports (`.rsc`).

### 2.1 Configuration Export

A configuration export generates a readable RouterOS script containing the router's configuration.

Execute the following command in the MikroTik terminal:

```routeros
/export file=homelab-config
```

The resulting file:

```text
homelab-config.rsc
```

can be downloaded through WinBox or WebFig under the **Files** menu.

### 2.2 Backup Storage

Configuration exports are maintained for reference, version control, and recovery purposes.

- **Public repository:** Sanitized RouterOS configuration exports.
- **Private storage:** Original configuration exports.

Configuration exports should be reviewed before publication to ensure that sensitive information is not exposed.

### 2.3 Recovery Procedure

To restore the configuration:

1. Access MikroTik CHR through WinBox or WebFig.
2. Upload the configuration export file.
3. Open the MikroTik terminal.
4. Execute:

```routeros
/import file-name=homelab-config.rsc
```

5. Verify the imported configuration.
6. Check interface addresses, routing, NAT, and firewall rules.
7. Test connectivity between network segments.

**Note:** Configuration imports execute RouterOS commands. Review the export and ensure the target router is compatible before importing. An export does not necessarily reproduce every aspect of the original system state.

## 3. Wazuh Docker Backup

The Wazuh deployment consists of three Docker containers:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

The deployment uses Docker Compose and named volumes to maintain persistent application data.

### 3.1 Configuration Backup

The following files and directories should be preserved:

| Item | Description |
|---|---|
| `docker-compose.yml` | Docker deployment configuration |
| `.env` | Environment variables and credentials |
| `config/` | Wazuh configuration files and TLS certificates |
| Docker Compose project details | Container and volume configuration |

The `.env` file and private certificates must be stored securely and excluded from the public repository.

The public repository should contain sanitized configuration examples rather than operational credentials.

### 3.2 Persistent Data Backup

Docker named volumes store important application data and configuration.

Examples from the current deployment include:

- `wazuh_etc`
- `wazuh_logs`
- `wazuh_queue`
- `wazuh_api_configuration`
- `wazuh-indexer-data`
- `wazuh-dashboard-config`
- `wazuh-dashboard-custom`

The actual Docker volume names may include a Compose project prefix.

List the available Docker volumes using:

```bash
docker volume ls
```

Backup procedures should account for each component:

| Component | Backup Consideration |
|---|---|
| Wazuh Manager | Preserve configuration, rules, integrations, and required application data |
| Wazuh Indexer | Use an OpenSearch snapshot for indexed data |
| Wazuh Dashboard | Preserve dashboard configuration and customizations |

For consistent backups, follow the official Wazuh backup documentation and use the appropriate procedure for the deployed Wazuh version.

Avoid copying an actively written Indexer data directory as a substitute for a proper OpenSearch snapshot.

### 3.3 Recovery Procedure

Recovery requires the original deployment configuration, credentials, certificates, and persistent data backups.

#### Docker Configuration Recovery

1. Install Docker and Docker Compose.
2. Restore the Wazuh deployment directory.
3. Restore the original `.env` file.
4. Restore the required configuration files and certificates.
5. Recreate the required Docker named volumes.
6. Restore the backed-up application data using the appropriate component-specific procedure.
7. Restore the Wazuh Indexer snapshot if available.
8. Start the Wazuh deployment.

Start the deployment using:

```bash
docker compose up -d
```

Verify container status:

```bash
docker compose ps
```

Check container logs:

```bash
docker compose logs --tail 50
```

Verify that the Wazuh Manager, Indexer, Dashboard, and registered agents are functioning correctly.

**Note:** Restoring Docker Compose files alone does not restore Wazuh application data. Persistent volumes and Indexer snapshots must be handled separately.

## 4. VMware Workstation Backup

VMware Workstation hosts the virtual machines used within the homelab environment.

The current virtual machines include:

- Ubuntu-C01
- Windows-C01
- Ubuntu-S01
- Kali Linux testing machine
- MikroTik CHR

### 4.1 Virtual Machine Backup

The following files are important when preserving VMware virtual machines:

| File Extension | Description |
|---|---|
| `.vmx` | Virtual machine configuration |
| `.vmdk` | Virtual disk |
| `.nvram` | Virtual machine BIOS/UEFI state |
| `.vmsd` | Snapshot metadata, when present |

To back up a virtual machine:

1. Shut down the virtual machine.
2. Locate its VMware virtual machine directory.
3. Copy the complete virtual machine directory.
4. Store the copy on separate storage.

Avoid copying only the `.vmx` file because the virtual disks contain the operating system and application data.

### 4.2 Snapshot Management

VMware snapshots can be used to preserve a virtual machine's state before major configuration changes or security exercises.

Recommended snapshot checkpoints:

- Initial operating system installation.
- Wazuh agent installation and registration.
- Before firewall or network configuration changes.
- Before controlled security testing.

Snapshots are useful for reverting temporary changes but are not substitutes for independent backups.

### 4.3 Recovery Procedure

1. Restore the complete virtual machine directory.
2. Open VMware Workstation.
3. Select **Open a Virtual Machine**.
4. Browse to the restored `.vmx` file.
5. Register the virtual machine.
6. Verify virtual network adapter assignments.
7. Start the virtual machine.
8. Verify network connectivity and Wazuh agent communication.

## 5. Backup Security Considerations

- Store operational credentials separately from public repository files.
- Never publish private certificates, keys, or sensitive configuration exports.
- Keep at least one backup on separate storage.
- Verify backup integrity before relying on it.
- Document changes to important network and application configurations.
- Test recovery procedures periodically.
- Avoid storing sensitive endpoint information in public investigation reports.
- Ensure backup storage is protected against unauthorized access.

## 6. Recovery Verification

After restoring the infrastructure, verify the following components.

| Component | Verification |
|---|---|
| MikroTik CHR | Interfaces, IP addresses, routing, NAT, and firewall rules |
| Wazuh Manager | Container status and API availability |
| Wazuh Indexer | Service availability and indexed data |
| Wazuh Dashboard | Web interface accessibility |
| Ubuntu-C01 | Network connectivity and Wazuh agent status |
| Windows-C01 | Network connectivity and Wazuh agent status |
| Ubuntu-S01 | Network connectivity and Wazuh agent status |
| VMware | VM startup and network adapter assignments |

## 7. Backup Schedule

The following schedule is a proposed maintenance policy for the homelab.

| Component | Recommended Frequency |
|---|---|
| MikroTik CHR configuration export | After significant configuration changes |
| Wazuh Docker configuration | After significant deployment changes |
| Wazuh certificates and configuration | After significant changes |
| Wazuh persistent data | Periodically and before major upgrades |
| VMware virtual machines | Before major system changes |
| Investigation reports | After each completed investigation |

## 8. References

### MikroTik

- [RouterOS Configuration Management](https://help.mikrotik.com/docs/)

### Wazuh

- [Wazuh Docker Deployment](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
- [Wazuh Central Components Backup Guide](https://documentation.wazuh.com/current/user-manual/backup-guide/backup-central-components.html)
- [Wazuh Central Components Restoration Guide](https://documentation.wazuh.com/current/user-manual/backup-guide/restore-central-components.html)
- [Wazuh Docker Repository](https://github.com/wazuh/wazuh-docker)

### VMware

- [VMware Workstation Documentation](https://knowledge.broadcom.com/)

## 9. Document Maintenance

This document should be updated whenever significant changes are made to the homelab infrastructure, backup procedures, or recovery processes.

Recovery procedures should be tested periodically to ensure that the documented steps remain valid.