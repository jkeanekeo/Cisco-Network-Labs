###Objective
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

R1#ping 10.10.20.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.20.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms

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
