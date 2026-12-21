# VTP/DTP Lab

## Objective

Explore Dynamic Trunking Protocol (DTP) and VLAN Trunking Protocol (VTP) using physical Cisco switches. Practice trunk negotiation, VLAN configuration, and switchport verification.

## Devices

- PC1: Personal computer
- SW-1: Cisco Catalyst 4948
- SW-S: Cisco Catalyst 4948
- SW-3  Cisco Catalyst 2960
- PC2: Cisco 1841 router acting as an end device

## Network Topology

Upload the network diagram here.

## Commands Used

### DTP and Trunking

```cisco
show interfaces gi1/48 switchport
switchport trunk encapsulation dot1q
switchport mode trunk
switchport mode dynamic auto
switchport mode dynamic desirable
switchport trunk native vlan 999
switchport trunk allowed vlan 2-5,999
switchport nonegotiate 
description TRUNK TO SW-1
```

### Access Ports and Port Protection

```cisco
switchport mode access
switchport access vlan 2
spanning-tree portfast
spanning-tree bpduguard enable
```

### Other Configuration Commands

```cisco
media-type rj45
enable secret
line con 0
line vty 0 4
password
login
no login
```

## VTP Configuration and Verification

Document the VTP modes, VLAN synchronization tests, and verification commands used in this lab.

Used the following command to verify VTP modes:
show vtp status

Device	Model	VTP mode

SW-1	Catalyst 4948	Server
SW-2	Catalyst 4948	Client
SW-3	Catalyst 2960	Transparent

VLAN synchronization tests
Created a Vlan 40 called PRINTERS on SW-1
Verified that the SW-2 also updated its vlan list with Vlan 40 called PRINTERS


Verification commands used in this lab
show vtp password
show vlan brief
show vlan status
show vtp status



## Lab Results

Record the results observed on the physical switches.

Wanted to see if the SW-2 would actually be able to sync with SW-1 if 1. the Domain changed and 2. if the password for the domain changed.

NOTED: That the password and the domain need to be the same as the server switch for the sync to happen. This was tested by changing the password to WRONGPASSWORD
Used the vlan 45 IOT on SW-1 as a test vlan and SW-2 did not have vlan 45 IO in it vlan brief.

## Troubleshooting Notes

Document any problems encountered, their causes, and the fixes tested.

When I was trying to configure the trunk port I had to define the encapsulation protocol by using the command: 
switchport trunk encapsulation dot1q on the 4948 cisco switches, I did not need to do that on the 2960 cisco switches. I needed also to define the media type on the 4948 switches with the command: media-type rj45.

While updating my VTP password on the VTP client noticed that it takes 5 mins to have the VTP server advertise the updated VLAN list. Also, you can create a dummy VLAN on the server and then delete it, this is also another unintrusive way to update the VTP client, without rebooting the VTP client switch.  

## What I Learned

Summarize what DTP and VTP taught me about trunk negotiation and VLAN management.

DTP lab taught me that some switches need to have the encapsulation defined like in the Cisco 4948 switch , but others do not like the Cisco 2960. Also, the last to ports on the Cisco 4948 needs to have the media define with the command: media-type rj45.The switchport nonegotiate command suppresses outgoing DTP frames. When combined with switchport mode trunk, the interface operates as a statically configured trunk without relying on dynamic negotiation. The reasons why you would do this vary, from Lower control-plane overhead to Predictable trunk state (using only mode trunk). The one that I did not know is that DTP advertisements are not Compatibility with non-Cisco gear and can create weird negotiation behavior.

VTP lab showed me that there is a security risk when using VTP that a rogue switch connected to a production switch can rewrite the vlans on a LAN if the Configuration Revision is higher than the server switch that is on the corporate LAN. Before connecting a switch to a corporate Lan you need to do one of two things:

1. Changing the the domain name will reset the Configuration Revision to 0 which will prevent the switch from rewriting the vlans in production.
2. Changing the mode to transparent will also do the same

I also found out that the domain name and the password needs to be the same for vlans to be sync from server to client. Transparent switches will not sync vlans with other switches because it is in transparent mode. However, forwarding behavior depends on the VTP version. Version 2 transparent devices do not need matching domains simply to forward advertisements. Also, I found out that on a client switch you can not create or delete vlans, you must go to the server switch to do that.  
