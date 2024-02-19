How can we setup a network in a way with two firewalls where communication is unhindered?
Objective: Configuring network firewalls to manage and secure traffic between various network zones
-LAN
-DMZ
-WAN
-MGMT

***

1. Configuring fw01, create and link firewall zones to their corresponding interfaces
2. WAN and DMZ firewalls, establish strict control over traffic
3. HTTP traffic management, allowing HTTP traffic from WAN to DMZ, specifically to web01.
4. Established Connections Management, firewall rules are adjusted to support responsive web services

 DMZ and LAN traffic firewalls:
1. zone creation and interface assignment
2. LAN to MGMT traffic rules
3. MGMT to LAN traffic rules

***
### Configuring fw01
- create and link firewall zones to interfaces (eth0, eth1, eth2)
![image](https://github.com/RigPig/SEC-350/assets/90580134/65f970ba-66ec-4eca-b0eb-f74b4fd574af)
Step 1: WAN and DMZ firewalls
![image](https://github.com/RigPig/SEC-350/assets/90580134/58ff9546-484d-4d28-b5da-0f865a878e9a)
- Assigning Firewalls to Zones
![image](https://github.com/RigPig/SEC-350/assets/90580134/e3b7c403-a378-4edf-87e4-eb8de1bb632f)
Step 2: Allow http inbound

`set firewall name WAN-to-DMZ rule 10 action accept`

`set firewall name WAN-to-DMZ rule 10 description "allow HTTP from WAN to DMZ"`

`set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3`

`set firewall name WAN-to-DMZ rule 10 destination port 80 `

`set firewall name WAN-to-DMZ rule 10 protocol tcp`

Step 3: Allowing connections back out
- Communication is allowed in, but is stopped by the DMZ-to-WAN firewall on the way out. We change that.

`set firewall name DMZ-to-WAN rule 1 action accept`

`set firewall name DMZ-to-WAN rule 1 established enable`

Step 4: DMZ and LAN traffic firewalls

