###Objective
<<<<<<< HEAD
Configure etherchannel aggregation across two switches. Verify redundancy by removing physical connection 
and testing if PC's are still able to communicate with one another

###Technologies
VLAN's 
LACP 

###ADDRESSING TABLE
Device: PC1 
IP Address: 192.168.10.11 /24
VLAN: 10 

Device: PC2 
IP Address: 192.168.10.12 /24
VLAN: 10

###TASKS
1. Create VLANS and place PC's inside of VLAN10
2. Aggregate ports g0/1 - 2 into active LACP on both switches 
3. Allow VLANS 10,20,999 over the port-channel
    - configure VLAN 999 as native vlan 
4. Create routes between DSW1 and R1
5. Verify port channel is active and can still operate if 1 physical connection is disconnected 

-----------------------------------------------------------------------------------------
###DSW1 LACP Verification 
SW1(config)#do show ether summ
Flags:  D - down        P - in port-channel
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
  
Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Gig0/1(P) Gig0/2(P) 

-----------------------------------------------------------------------------------------
###DSW2 LACP Verification 
SW2(config)#do show ether summ

Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Gig0/1(P) Gig0/2(P) 
-----------------------------------------------------------------------------------------
###CONNECTIVITY TESTING
PC1 to PC2: Success
PC2 to PC1: Success

C:\>ping 192.168.10.12

Pinging 192.168.10.12 with 32 bytes of data:

Reply from 192.168.10.12: bytes=32 time<1ms TTL=128
Reply from 192.168.10.12: bytes=32 time<1ms TTL=128
Reply from 192.168.10.12: bytes=32 time<1ms TTL=128
Reply from 192.168.10.12: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.10.12:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
=======
Configure a router to act as a DHCP server, dynamically assigning IP addresses to PC1 and PC2. Establish SVI's on Layer 3 switch so PC's are able to 
send traffic to one another, also provide a default route for traffic outside of the network. 

###Technologies
SVI's
Routed ports
VLAN's
DHCP relay
DHCP

###ADDRESSING TABLE
Device: PC1 
IP Address: DHCP
VLAN: 10 

Device: PC2 
IP Address: DHCP
VLAN: 20 

Device: R1
Interface: g0/0
IP Address: 10.0.0.2/30

Device: DSW1 
Interface: G0/0
IP Address: 10.10.0.1/30

Device: DSW1 
Interface: Vlan10
IP Address: 10.10.10.1/24

Device: DSW1 
Interface: Vlan20
IP Address: 10.10.20.1/24


###TASKS
1. Enable IP routing on DSW1
    -Create Vlans and SVI's 
    -Place PC1 and PC2 in VLANS 10 and 20 
2. Created a routed port on DSW1 using g0/0
3. Created DHCP Pools for Vlans 10 and 20 
    -Set the correct default router for each pool
    -Exclude addresses .1 to .10
4. Create routes between DSW1 and R1
5. Confirm PC's are obtain a Dynamically given IP and are able to ping one another 

###R1 VERIFICATION

ROUTE VERIFICATION
Command: show ip route
Expected:
- Default route to DSW1 

Gateway of last resort is 10.0.0.1 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/0
L       10.0.0.2/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 10.0.0.1
-----------------------------------------------------------------------------------------
DHCP POOL VERIFICATION
Command: show ip dhcp pool
Expected:
- DHCP pools for 10.10.10.0 & 10.10.20.0 networks 

Pool VLAN10 :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 10.10.10.1           10.10.10.1       - 10.10.10.254      1    / 2     / 254

Pool VLAN20 :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 10.10.20.1           10.10.20.1       - 10.10.20.254      1    / 2     / 254
-----------------------------------------------------------------------------------------
DHCP Verification 
R1#show ip dhcp binding 
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
10.10.10.20      0002.16DA.9C8D           --                     Automatic
10.10.20.11      0040.0BC3.1A79           --                     Automatic
-----------------------------------------------------------------------------------------
CONNECTIVITY TESTING
PC2 to SVI's: Success
PC1 to R1 Gateway: Success
PC2 to R1 Gateway: Success

R1#ping 10.10.10.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.10.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
>>>>>>> 3fca783b04a3f1f70f0d399c74751985eac2b022

R1#ping 10.10.20.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.20.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
<<<<<<< HEAD

C:\>ping 192.168.10.11

Pinging 192.168.10.11 with 32 bytes of data:

Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.10.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
-----------------------------------------------------------------------------------------
=======
-----------------------------------------------------------------------------------------
###DSW1 VERIFICATION

ROUTE VERIFICATION
Command: show ip route
Expected:
- Default route to R1
- Connected routes to SVI's  

Gateway of last resort is 10.0.0.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
C       10.10.10.0/24 is directly connected, Vlan10
C       10.10.20.0/24 is directly connected, Vlan20
S*   0.0.0.0/0 [1/0] via 10.0.0.2
-----------------------------------------------------------------------------------------
IP ADDRESSING VERFICATION
Command: show ip int br
Expected:
- assigned IP's to interfaces
- int range f0/2 - 3 act as layer 2 ports

SW1#show ip int br
FastEthernet0/2        unassigned      YES unset  up                    up 
FastEthernet0/3        unassigned      YES unset  up                    up
GigabitEthernet0/1     10.0.0.1        YES manual up                    up 
Vlan10                 10.10.10.1      YES manual up                    up 
Vlan20                 10.10.20.1      YES manual up                    up
-----------------------------------------------------------------------------------------
MAC ADDRESS VERIFICATION
SW1#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

  10    0002.16da.9c8d    DYNAMIC     Fa0/2
  20    0040.0bc3.1a79    DYNAMIC     Fa0/3
-----------------------------------------------------------------------------------------
>>>>>>> 3fca783b04a3f1f70f0d399c74751985eac2b022
