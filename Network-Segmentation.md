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
***
### mgmt02 configuration
- Windows server on my management segment
- Set IP, Netmask, Gateway, DNS, hostname, added named admin user
***
### Configuring [RIP](https://github.com/RigPig/NET-150-Tech-Journal/wiki/Lab-10-1-Packet-Tracer---RIP-Lab) on fw1 and fw-mgmt
- I could set up NAT rules on fw-mgmt, but configuring RIP is easier overall
- on fw01 I enabled RIP on LAN interface, advertising my DMZ segment

`set protocols rip interface eth2`
`set protocols rip network 172.16.50.0/29`

- on fw-mgmt, I enabled RIP on LAN interface, advertising my MGMT segment

`set protocols rip interface eth0`
`set protocols rip network 172.16.200.0/28`
- now after setting up fw-mgmt with its interfaces, rip protocols, dns forwarding services, system name server, and next hop, devices in my mgmt networks segment have a path outward.
![image](https://github.com/RigPig/SEC-350/assets/90580134/522e91f3-c47d-4e4a-bc04-28f163689c67)
***
### Configuring wazuh server
- ubuntu server on mgmt network segment

Netplan is a utility for configuring network interfaces on modern Linux distributions, particularly those based on Ubuntu. Netplan configuration files use YAML syntax, which is sensitive to indentation

![image](https://github.com/RigPig/SEC-350/assets/90580134/9f213b3c-0f8c-42aa-b657-98fdec13a93c)
***
### Updating logging configs
Since I am decommissioning log01 and replacing it with this new wazuh server, fw01 and web01 have syslog configs that need to be dealt with

- removing rsyslog config on web01

![image](https://github.com/RigPig/SEC-350/assets/90580134/a1487008-8cde-4602-b79a-288458e391f8)

- removing syslog host from fw01
![image](https://github.com/RigPig/SEC-350/assets/90580134/e0babc16-2c22-4ee6-afe4-1356fd782f89)

