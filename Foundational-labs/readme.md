# CCNA Foundation Labs

## Overview
This collection of labs covers foundational switching, routing, redundancy, and network services concepts aligned with CCNA-level networking skills. Each lab includes a network topology, configuration tasks, and verification commands to validate connectivity and functionality.

## Labs

### 1. VLANs and 802.1Q Trunking

**Objectives**
- Create and assign VLANs to switch access ports.
- Configure an 802.1Q trunk between switches.
- Control which VLANs are allowed across a trunk.
- Verify VLAN segmentation and trunk operation.

**Skills Demonstrated**
- VLAN configuration
- Access and trunk ports
- Inter-switch connectivity
- Layer 2 segmentation

### 2. Router-on-a-Stick Inter-VLAN Routing

**Objectives**
- Configure router subinterfaces for multiple VLANs.
- Implement 802.1Q encapsulation.
- Assign default gateways to VLAN hosts.
- Verify inter-VLAN connectivity.

**Skills Demonstrated**
- Inter-VLAN routing
- Router subinterfaces
- VLAN gateway configuration
- Layer 2 and Layer 3 troubleshooting

### 3. Layer 3 Switch with DHCP Relay

**Objectives**
- Configure SVIs on a multilayer switch.
- Enable IP routing between VLANs.
- Configure DHCP relay using `ip helper-address`.
- Verify DHCP address assignment and inter-VLAN connectivity.

**Skills Demonstrated**
- Layer 3 switching
- SVI configuration
- DHCP relay
- Inter-VLAN routing

### 4. LACP EtherChannel Trunk

**Objectives**
- Bundle multiple physical links into a logical EtherChannel.
- Configure LACP negotiation.
- Implement EtherChannel trunking.
- Verify channel consistency and link redundancy.

**Skills Demonstrated**
- Link aggregation
- LACP configuration
- Trunk configuration
- EtherChannel troubleshooting

### 5. Floating Static Routes for a Backup Link
**Objectives**
- Configure a primary static route.
- Implement a floating static route with a higher administrative distance.
- Simulate primary path failure.
- Verify routing failover and recovery.

**Skills Demonstrated**
- Static routing
- Administrative distance
- Route redundancy
- Failover troubleshooting

### 6. Port Forwarding: Publish One Server Safely

**Objectives**
- Configure static NAT or port forwarding to expose a specific internal service.
- Restrict access using appropriate ACLs.
- Verify external reachability to the published service.
- Confirm that unrelated internal services remain inaccessible.

**Skills Demonstrated**
- NAT configuration
- ACL implementation
- Service publishing
- Network security fundamentals

## Lab Documentation

Each lab will include:

- Network topology
- IP addressing table
- Configuration steps
- Verification commands and results
- Troubleshooting scenarios
- Lessons learned

## Technologies
- Cisco IOS / IOS-like CLI
- VLANs and 802.1Q
- Inter-VLAN routing
- Layer 3 switching
- LACP EtherChannel
- Static routing
- DHCP relay
- NAT and ACLs

## Goal
Build practical networking knowledge through configuration, verification, and troubleshooting of common enterprise network scenarios.
