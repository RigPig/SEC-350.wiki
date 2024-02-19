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


