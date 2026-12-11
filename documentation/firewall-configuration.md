# Firewall Configuration

## 1. Overview

MikroTik Cloud Hosted Router (CHR) serves as the central router and firewall for the homelab.

Firewall policies are configured to control access to the router itself, while source NAT provides internet connectivity to internal network segments.

The current implementation primarily focuses on securing access to the router through the input chain.

## 2. Input Chain

The input chain controls traffic destined for the MikroTik CHR itself.

| Rule | Action | Description |
|---|---|---|
| Established / Related | Accept | Allow established and related connections |
| Invalid Connections | Drop | Discard invalid connection states |
| SOC Laptop ICMP | Accept | Permit ICMP traffic from the SOC laptop |
| SOC Laptop WinBox | Accept | Permit WinBox administration (TCP 8291) |
| WAN DHCP | Accept | Permit WAN DHCP client responses (UDP 67–68) |
| Internal DNS | Accept | Permit DNS requests (UDP 53) from internal zones |
| SOC Laptop WebFig | Accept | Permit WebFig HTTP administration (TCP 80) |
| Default Input Policy | Drop | Drop all other traffic destined for the router |

### Management Access

Router management access is restricted to the SOC laptop.

| Service | Protocol | Port | Source |
|---|---|---|---|
| ICMP | ICMP | - | 192.168.1.9 |
| WinBox | TCP | 8291 | 192.168.1.9 |
| WebFig | TCP | 80 | 192.168.1.9 |

## 3. NAT Configuration

Source NAT masquerading is configured on the WAN-facing interface.

| Parameter | Value |
|---|---|
| Chain | srcnat |
| Action | masquerade |
| Out Interface | ether5 |

This allows devices within the internal network segments to access external networks through the MikroTik CHR.

## 4. Forward Chain

Inter-zone traffic filtering has not yet been fully documented as an implemented policy.

Additional firewall rules are planned to control communication between the Server, Endpoint, and Attacker zones.

## 5. Security Considerations

- Router management services are restricted to the SOC laptop.
- Invalid connection states are dropped.
- DNS requests are permitted from designated internal interfaces.
- Unspecified traffic destined for the router is dropped.
- Inter-zone traffic restrictions require separate forward-chain policies.

## 6. Planned Improvements

- Implement explicit inter-zone firewall policies.
- Restrict attacker-zone access to authorized testing targets.
- Define permitted communication between monitored endpoints and Wazuh infrastructure.
- Introduce selective firewall logging for security monitoring.
- Review and harden router management services.