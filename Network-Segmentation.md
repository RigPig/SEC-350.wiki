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
[vyos](https://github.com/RigPig/SEC-350/wiki/Vyos)

