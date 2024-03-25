My router / firewall connecting my network segments to WAN has been removed, my road warrior device in my WAN segment has been removed, and my web server in my DMZ segment has been removed. I will need to reconfigure all three before next week.
## Firewall setup
- Three interfaces facing each network segment
![image](https://github.com/RigPig/SEC-350/assets/90580134/1a7c6380-93a5-4016-b94e-f0e4b8a72f1e)
### VYos - set interfaces
- [Set the hostname, interface descriptions, and IP / masks](https://github.com/RigPig/SEC-350/wiki/Vyos)
- Set NAT rules

`set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'WAN->JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM LAN to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'`


