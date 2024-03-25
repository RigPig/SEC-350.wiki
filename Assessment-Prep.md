My router / firewall connecting my network segments to WAN has been removed, my road warrior device in my WAN segment has been removed, and my web server in my DMZ segment has been removed. I will need to reconfigure all three before next week.
## Firewall setup
- Three interfaces facing each network segment
![image](https://github.com/RigPig/SEC-350/assets/90580134/1a7c6380-93a5-4016-b94e-f0e4b8a72f1e)
### VYos - set interfaces
- [Set the hostname, interface descriptions, and IP / masks](https://github.com/RigPig/SEC-350/wiki/Vyos)
- Set NAT rules

![image](https://github.com/RigPig/SEC-350/assets/90580134/598118f6-22e6-4754-9537-57ca07757f5e)

- Set DNS forwarding, name-server, ssh listen address

![image](https://github.com/RigPig/SEC-350/assets/90580134/054cd5a4-be94-4f2c-8b9a-6ee7e7f87c07)

`set system name-server '10.0.17.2'`

- Set rip routing

`set protocols rip interface eth2`

`set protocols rip network '172.16.50.0/29'`

- Set firewall rules

![image](https://github.com/RigPig/SEC-350/assets/90580134/d76f4d03-a131-400c-9a28-1b51bc303290)

- Set zone policies

![image](https://github.com/RigPig/SEC-350/assets/90580134/12d72988-6caf-4c0d-8be6-98473c99d902)

***

## ngnix setup
- network config via /etc/netplan:
![image](https://github.com/RigPig/SEC-350/assets/90580134/fa0ed701-0a51-480b-a54f-f4deea5295cc)

- download ngnix server 

`sudo apt update`
`sudo apt install nginx`

- Remove a rule so mgmt can access nginx web server

![image](https://github.com/RigPig/SEC-350/assets/90580134/997544bd-7e1e-46f5-80ba-b709ad752baa)

***
Keypair for passwordless login

- on wks01
`ssh-keygen -t ed25519`
- transfer public key to nginx linux device, add the public key to /home/champuser/.ssh/authorized_keys
- ssh from wks01 to nginx-kevin without a password 
![image](https://github.com/RigPig/SEC-350/assets/90580134/597a1cc0-64e8-4afc-ae65-9365458ab7e5)


