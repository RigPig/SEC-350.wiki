## I am going to be spending time implementing security controls and  the means to monitor said controls. An understanding of logging and logging architecture is critical for my continued pursuit of this field. I will be starting with traditional syslog servers. 

### Setup of mgmt01
![image](https://github.com/RigPig/SEC-350/assets/90580134/14acbeb6-d590-48d6-9a24-251398233d0b)

**An xubuntu system that I will use to simplify remote management**
- I changed the default root password and added a named sudo user for myself, changed hostname
- on fw01, I added NAT source rules so LAN devices can communicate with DMZ devices

In total now, I have NAT rules for my DMZ to my WAN, my LAN to my WAN, my LAN to my DMZ, and my DMZ to my LAN. 
 - I also added DNS forwarding to listen on both interfaces facing my DMZ and LAN, allowing traffic from the DMZ and LAN
![image](https://github.com/RigPig/SEC-350/assets/90580134/bd306d30-5de4-4e0a-b4e5-b23ee76a7d73)

- With devices in my DMZ and LAN being able to talk to eachother, I SSH from mgmt01 to log01. I made an RSA key pair to make this process more secure.

`ssh-keygen -t rsa` - makes the key pair

`ssh-copy-id user@ip`

***
### Log organization 
- edit the rsyslog.conf file and comment out the UDP and  TCP rules so a custom file can be added
- /etc/rsyslog.d `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`
- restart rsyslog 

***
### Web01 log authorization events 
- modify the sec350.conf file and wrote the line `authpriv.* @172.16.50.5`
- I failed an ssh attempt into web01, in log01s logs we can see the rule in action
![image](https://github.com/RigPig/SEC-350/assets/90580134/dfd9b699-d776-4076-8608-d7859e3b3116)

***
### Fw01 log authorization events
- `set system syslog host 172.16.50.5 facility authpriv level info` 
- enter invalid logins via ssh
- we can see the failed login attempts in log01
![image](https://github.com/RigPig/SEC-350/assets/90580134/f8b41457-52b1-49c6-88ed-ae5d4c151f45)

***
### Misc
- to change a vyos password

`configure`

`set system login user [username] authentication plaintext-password [password]`

`commit`

`save`

-Logging Authpriv Messages on Linux Systems

ensure that the rsyslog configuration file comtains a line like

`authpriv.*    /var/log/auth.log`

This line instructs rsyslog to log authpriv messages to /var/log/auth.log. After making changes to the rsyslog configuration, restart the rsyslog service

-Forwarding Authentication Events from VyOS to a Remote Syslog Server 
in configure mode,
`set system syslog host <remote_server_ip> facility all level debug`
***
### Reflections
Understanding the impact of the NAT and DNS forwarding rules from the beginning of the lab was very insightful. I had to look at a visual to understand what I was actually doing to my network. In lab 1, I had setup NAT (in red) and DNS forwarding for my DMZ to my WAN. After lab 1, devices in my DMZ could communicate with hosts on the internet, and DNS requests from devices in my DMZ can be forwarded outward. 
![image](https://github.com/RigPig/SEC-350/assets/90580134/8fa8d9d0-892b-4396-b555-0b2cec885fa4)


In this lab, I was having trouble thinking of the NAT rules to configure and what DNS forwarding rules to set. I had to walk myself through it step by step. What DNS forwarding and NAT is actually doing, and connecting the dots between the commands to visually understanding it. In concept, after working it out visually, it is rather simple, but I still had to do it to fully understand.

Before I fully walked myself through the NAT rules, I had implemented NAT rules between my LAN and DMZ, thinking they needed some sort of network translation to communicate with each other. When I stopped and thought about what NAT's purpose actually serves, I went back and removed these arbitrary NAT rules from my configuration. 

![image](https://github.com/RigPig/SEC-350/assets/90580134/1de2b8ce-6ce1-4549-bd79-3f740a6c65d3)






