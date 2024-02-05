## I am going to be spending time implementing security controls and  the means to monitor said controls. An understanding of logging and logging architecture is critical for my continued pursuit of this field. I will be starting with traditional syslog servers. 

### Setup of mgmt01
![image](https://github.com/RigPig/SEC-350/assets/90580134/14acbeb6-d590-48d6-9a24-251398233d0b)

**An xubuntu system that I will use to simplify remote management**
- I changed the default root password and added a named sudo user for myself
- on fw01, I added NAT source rules and additional DNS forwarding entries
In total now, I have NAT rules for my DMZ to my WAN, my LAN to my WAN, my LAN to my DMZ, and my DMZ to my LAN. 
 - I also added DNS forwarding to take the new listening address as well as the allowed LAN ip's
![image](https://github.com/RigPig/SEC-350/assets/90580134/9614b42d-5223-4bcb-a441-0da023463324)

![image](https://github.com/RigPig/SEC-350/assets/90580134/fdb3aa9f-7dff-4c03-a2d9-4267a91bf540)

