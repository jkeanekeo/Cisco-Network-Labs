Objective
Configure VLAN segmentation across two Cisco switches and establish an 802.1Q trunk to carry multiple VLANs between switches.
Verify that devices in the same VLAN can communicate across the trunk while devices in different VLANs remain isolated without Layer 3 routing.

Technologies
VLANs and Layer 2 segmentation
Access ports
IEEE 802.1Q trunking
Native VLAN configuration
DTP negotiation control
Spanning Tree PortFast
Layer 2 connectivity verification

ADDRESSING TABLE
Device: PC1
Interface: NIC
IP Address: 192.168.10.11/24
VLAN: 10 STAFF
Device: PC2
Interface: NIC
IP Address: 192.168.20.11/24
VLAN: 20 GUEST
Device: PC3
Interface: NIC
IP Address: 192.168.10.12/24
VLAN: 10 STAFF
Device: PC4
Interface: NIC
IP Address: 192.168.20.12/24
VLAN: 20 GUEST
Default gateways are not configured because this lab does not include a router or Layer 3 switch.

TASKS
1. Create VLAN 10 STAFF, VLAN 20 GUEST, and VLAN 999 NATIVE-UNUSED on both switches.
2. Configure Fa0/1 as a VLAN 10 access port on each switch.
3. Configure Fa0/2 as a VLAN 20 access port on each switch.
4. Enable Spanning Tree PortFast on all PC-facing access ports.
5. Configure Gi0/1 as a static 802.1Q trunk.
6. Disable DTP negotiation.
7. Set native VLAN 999 and allow only VLANs 10, 20, and 999.
8. Verify same-VLAN connectivity across the trunk.
9. Verify inter-VLAN communication fails without Layer 3 routing.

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
PC1 to PC3: Success
PC2 to PC4: Success
PC1 to PC2: Failure
PC1 to PC4: Failure
From PC1:
ping 192.168.10.12
Expected: Successful replies from PC3.
ping 192.168.20.11
Expected: Failure because PC2 is in a different VLAN and no Layer 3 routing is configured.

TROUBLESHOOTING EXERCISE 1 - ALLOWED VLAN MISMATCH
Introduce the fault on SW1:
interface gi0/1
switchport trunk allowed vlan 30
Symptoms:
- PC1 can no longer reach PC3.
- PC2 can no longer reach PC4.
- The trunk no longer carries VLANs 10 and 20.
Investigation:
show interfaces trunk
show vlan brief
Resolution:
interface gi0/1
switchport trunk allowed vlan 10,20,999
Repeat the ping tests and confirm connectivity is restored.
TROUBLESHOOTING EXERCISE 2 - NATIVE VLAN MISMATCH
Introduce the fault on SW2:
interface gi0/1
switchport trunk native vlan 1
Symptoms:
- CDP reports a native VLAN mismatch.
- Tagged traffic for VLANs 10 and 20 can continue working.
- Untagged traffic on the trunk may be classified into different VLANs at each end.

Investigation:
show interfaces trunk
show cdp neighbors
show logging
Resolution:
interface gi0/1
switchport trunk native vlan 999
Verify both switches use native VLAN 999 and confirm the trunk is operating correctly.
LESSONS LEARNED
- VLANs provide Layer 2 segmentation.
- 802.1Q trunks carry multiple VLANs over one physical link.
- Access ports associate end devices with a single VLAN.
- Native VLAN settings should match at both ends of a trunk.
- Allowed VLAN lists must include the VLANs that need to traverse the trunk.
- Devices in different VLANs require Layer 3 routing to communicate.
LAB REFERENCE
https://clifford.network/labs#vlans-trunk