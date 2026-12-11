# Network Configuration

## 1. Overview

The homelab uses MikroTik Cloud Hosted Router (CHR) as its central router and firewall. It manages communication between multiple isolated virtual network segments hosted in VMware Workstation.

The network is divided into three internal zones and one WAN-facing network.

### Network Segmentation

| Network Zone | Subnet | Gateway | Purpose |
|---|---|---|---|
| WAN | 192.168.1.0/24 | 192.168.1.1 | External network connectivity |
| Server Zone | 10.10.10.0/24 | 10.10.10.1 | Hosts server infrastructure |
| Endpoint Zone | 192.168.100.0/24 | 192.168.100.1 | Hosts client endpoints |
| Attacker Zone | 172.16.16.0/24 | 172.16.16.1 | Hosts internal security testing machines |

## 2. Network Interfaces

The MikroTik CHR uses separate Ethernet interfaces for each network segment.

| Interface | IP Address | Connected Network | Description |
|---|---|---|---|
| ether5 | 192.168.1.7/24 | WAN | External network connectivity |
| ether6 | 10.10.10.1/24 | Server Zone | Server network gateway |
| ether7 | 192.168.100.1/24 | Endpoint Zone | Client network gateway |
| ether8 | 172.16.16.1/24 | Attacker Zone | Internal testing network gateway |

## 3. Network Architecture

### WAN

The WAN interface connects the MikroTik CHR to the physical network through the host's physical router.

- Network: 192.168.1.0/24
- Gateway: 192.168.1.1
- CHR Address: 192.168.1.7/24
- NAT: Source NAT (masquerade)

### Server Zone

Dedicated network segment for server infrastructure.

- Network: 10.10.10.0/24
- Gateway: 10.10.10.1
- IP Assignment: Static

### Endpoint Zone

Dedicated network segment for client operating systems and monitored endpoints.

- Network: 192.168.100.0/24
- Gateway: 192.168.100.1
- IP Assignment: DHCP or static, depending on endpoint requirements.

### Attacker Zone

Isolated network segment for security testing and attack simulation.

- Network: 172.16.16.0/24
- Gateway: 172.16.16.1
- IP Assignment: DHCP or static, depending on endpoint requirements.

## 4. Network Design Considerations

- Separate network segments are used to distinguish server infrastructure, client endpoints, and security testing machines.
- MikroTik CHR provides routing between network segments.
- Firewall policies control traffic destined for the router and traffic forwarded between network segments.
- Source NAT allows internal machines to access external networks through the WAN interface.
- Static IP addressing is preferred for server infrastructure to maintain predictable network configurations.

## 5. Network Diagram

![Network Topology](../images/network-topology.png)