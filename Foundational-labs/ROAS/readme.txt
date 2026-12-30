Objective
Configure Router on a Sticket between Cisco switch and Cisco router establishing proper encapsulation so that devices in separate VLANS are able to communicate.
Verify that devices in different VLAN can communicate across the trunk.

Technologies
VLANs and Layer 2 segmentation
Access ports
IEEE 802.1Q trunking
Native VLAN configuration
IP Addressing

ADDRESSING TABLE
Device: PC1
Interface: NIC
IP Address: 192.168.10.11/24
VLAN: 10 

Device: PC2
Interface: NIC
IP Address: 192.168.20.11/24
VLAN: 20 

Device: R1
Interface: g0/0.10
IP Address: 192.168.10.1/24
VLAN: 10 

Device: R1
Interface: g0/0.20
IP Address: 192.168.20.1/24
VLAN: 20

Device: R1
Interface: g0/0.999
IP Address: none
VLAN: Native 

TASKS
1. Build VLANS 10,20 and 999 on SW1
    -Place PC1 and PC2 in VLANS 10 and 20 
2. Make SW1 g0/1 a trunk with native vlan 999 
3. Create R1 g0/0 as a trunk
4. Add subinterface per VLAN, including native VLAN.
5. Confirm PC's are able to ping one another 

VERIFICATION
Command: show vlan brief
Expected:
- VLAN 10 lists Fa0/1.
- VLAN 20 lists Fa0/2.
- VLAN 999 exists.
- Gi0/1 does not appear under VLAN access-port membership.
Command: show interfaces trunk
Expected:
- Gi0/1 is trunking.
- Encapsulation is 802.1Q.
- Native VLAN is 999.
- VLANs 10, 20, and 999 are allowed.
- VLANs 10, 20, and 999 are active and forwarding on the trunk.

CONNECTIVITY TESTING
PC1 to PC2: Success
PC1 to R1 Gateway: Success
PC2 to R1 Gateway: Success


