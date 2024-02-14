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
- set the next-hop for [rip](https://github.com/RigPig/NET-150-Tech-Journal/wiki/Lab-10-1-Packet-Tracer---RIP-Lab) routing to do its thing 
- set dns forwarding rules 
- set dns name server interface 
now my mgmt subnet can escape
![image](https://github.com/RigPig/SEC-350/assets/90580134/522e91f3-c47d-4e4a-bc04-28f163689c67)
***
### mgmt02 configuration

***

# Problem during lab: connectivity from mgmt01
- As I started configuring mgmt02, I noticed that mgmt01 had lost all connectivity to the gateway and wks01, but wks01 and the gateway can reach mgmt01. 
- My first thought was that a NAT rule was the problem. This doesn't make sense because wks01, a device on the same subnet in the same LAN, can reach the outside. Restarting all devices did not fix the problem. I am going to continue troubleshooting 