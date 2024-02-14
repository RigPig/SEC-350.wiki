## Goal: Segment my network by adding a new firewall, a new network, retiring my old log01 server, and replacing it on my new MGMT network

### Configure wks01
- Client on internal LAN
- Assign hostname, addresses, named user -> in local admin group
***

### Update fw01 - Lan config
- NAT source rule from MGMT to WAN
- wks01 can now communicate with DMZ
***

### configure fw-mgmt
**The Management Firewall is going to separate the main LAN production network from the systems used by administrators to manage this network (MGMT)**

![image](https://github.com/RigPig/SEC-350/assets/90580134/02508b7c-30f8-4d90-865b-df582865bfed)

I followed my [vyos](https://github.com/RigPig/SEC-350/wiki/Vyos) configuration notes for this setup.
- Set the eth0 eth1 interfaces
- set the next-hop  
- set dns forwarding rules 
- set dns name server interface 
now my mgmt subnet can escape
![image](https://github.com/RigPig/SEC-350/assets/90580134/522e91f3-c47d-4e4a-bc04-28f163689c67)
***
### mgmt02 configuration
- Windows server on my management segment
- Set IP, Netmask, Gateway, DNS, hostname, added named admin user
***
### Configuring [RIP](https://github.com/RigPig/NET-150-Tech-Journal/wiki/Lab-10-1-Packet-Tracer---RIP-Lab) on FW1 and FW-MGMT

