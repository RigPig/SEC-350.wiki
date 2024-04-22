- After the assessment, my linux road warrior device has been replaced with a windows traveler device. 
- I also had already setup jump in the assessment
![image](https://github.com/RigPig/SEC-350/assets/90580134/fdce5310-3036-4424-aa3b-bde7d950bd7a)

Traveler network settings

![image](https://github.com/RigPig/SEC-350/assets/90580134/4af21f45-708d-487e-a4b8-564841c606fe)

- The netplan setup for jump

![image](https://github.com/RigPig/SEC-350/assets/90580134/c6c656c6-ba28-4006-a1f1-2a2b842697a2)

## port forwarding and firewall adjustments 
I needed to add rules so that traveler can really perform its functionality of an administrator that needs remote and secure access to the network. Specific rules needed to be added

ssh listen address for fw-mgmt:
`set service ssh listen-address 172.16.150.2`

NAT rules so traveler in WAN can SSH to jump:
`set nat destination rule 20 destination port 22`
`set nat destination rule 20 inbound-interface eth0`
`set nat destination rule 20 protocol tcp`
`set nat destination rule 20 translation address 172.16.50.4`
`set nat destination rule 20 translation port 22`
`set nat destination rule 20 description WAN->JUMP`

firewall rules for WAN-to-DMZ to be allowed:
`set firewall name WAN-to-DMZ rule 20 action 'accept'`
`set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'`
`set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'`
`set firewall name WAN-to-DMZ rule 20 destination port 22`
`set firewall name WAN-to-DMZ rule 20 protocol 'tcp'`

Web Server NAT rule:
`set nat destination rule 10 destination port 80`
`set nat destination rule 10 inbound-interface eth0`
`set nat destination rule 10 protocol tcp`
`set nat destination rule 10 translation address 172.16.50.3`
`set nat destination rule 10 translation port 80`
`set nat destination rule 10 description HTTP->WEB01`

### Problem with traveler / reflection
- Traveler can't access inside my network and devices in my network can't access traveler from any segment. Traveler is pretty much just floating outside  my WAN without the ability to perform its functionality. traceroute showed packets dropped at the interfaces of the firewall and even with the right NAT and firewall rules SSH is not being allowed. 
- Thinking about this scenario, the environment is functional except it can not be managed remotely because of my problems with traveler. 

- Wazuh Agent on Jump
I ran the basic curl command to get the wazuh agent package on Jump and it connects to my wazuh server.

![image](https://github.com/RigPig/SEC-350/assets/90580134/ba117f93-2021-4ef2-a360-c88220cf3858)
