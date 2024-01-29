1. Setting up my Road Warrior virtual machine. I will be using this Ubuntu OS VM to test my firewall defenses.
- I added a sudo user, set my hostname and set my static IP
![image](https://github.com/RigPig/SEC-350/assets/90580134/9c87a7e1-dc4e-4484-b8ee-ff9497951ac6)

Deliverable 1:  Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.
![image](https://github.com/RigPig/SEC-350/assets/90580134/7482288b-46f1-41d7-bd26-96ad12255c86)

2. Configuring basic routing on fw01
I will be using a VyOS firewall configuration.
- Set the hostname 
I am running into an issue where I can not type in the login field. I wonder if my keyboard is being detected in this VM.

![image](https://github.com/RigPig/SEC-350/assets/90580134/78d63c96-1375-473c-9376-d88b95f5eb52)

The virtual keyboard doesn't work. I am going to try and switch browsers to see if its an issue with chrome. 
This did not fix my issue, instead my keyboard was scroll locked. It is now fixed.
![image](https://github.com/RigPig/SEC-350/assets/90580134/cd542ed0-5b10-4285-9a40-431f1034ae6d)
- assigning interface, setting descriptions 
![image](https://github.com/RigPig/SEC-350/assets/90580134/4797525b-7061-4582-b433-a1f7029b8fca)

- My SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet. I set the gateway and DNS server.

Deliverable 2.  Successfully ping google.com and provide a screenshot similar to the one below.
![image](https://github.com/RigPig/SEC-350/assets/90580134/bdd1d52f-b848-4a1a-bc67-cc929a76b3fc)

3. Configuring web01
Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  I will ensure web01’s network adapter is on the SEC350-DMZ Network. I will start off with the usual, setting hostname IP, gateway and DNS. No problems here.

4. Configuring fw01 for NAT and DNS Forwarding on fw01
fw01 is not yet configured to translate IPs from the DMZ, I will fix this:
![image](https://github.com/RigPig/SEC-350/assets/90580134/e5202582-1a3b-4c67-a3fe-35b1cc950d98)

Deliverable 3:  Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com
![image](https://github.com/RigPig/SEC-350/assets/90580134/bd2696f0-5eb6-47a8-b6b6-63f59dcd5558)

5. Configuring fw01 for DNS forwarding
- I told fw1 to forward DNS requests from the DMZ interface with 'set service' commands and now I can ping to resolve DNS.

Deliverable 4:  Submit a successful ping to google.com from web01, and make sure your hostname is correct as well.
![image](https://github.com/RigPig/SEC-350/assets/90580134/93383d56-01ff-4d21-a2cc-cf93391d05db)

6. Configuring log01
- Same starting things here, I am setting hostname and IP

Deliverable 5:  Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01

![image](https://github.com/RigPig/SEC-350/assets/90580134/ab53081e-a78c-4ec6-be42-417f99b17152)

7. Configuring httpd on web01
- I used the standard linux commands to install and enable an apache web server:
_sudo yum update_

_sudo yum install httpd_

_sudo systemctl start httpd_

_sudo systemctl enable httpd_
8. Testing httpd on web01 from rw01
- I need to tell rw01's default gateway that any address in my DMZ needs to route traffic to my firewall. I will set up a static route on rw01.
- I am running into an issue here. I can not access my apache web server setup on web01 from rw01. 
- I have been trouble shooing for some time now. I verified with my group mate Nick, and my rw01 and web01 configs are correct. When I traceroute to the web server from rw01, I see IPs that I have not setup on any interfaces and do not understand why they are there.

![image](https://github.com/RigPig/SEC-350/assets/90580134/52e9716a-9cdf-49aa-9118-636617ea9f88)

What is this 192.168.4.252 address? Why am I directed this way when trying to access my web server?
- I am going to check my fw01 interfaces with my group mate. He concurs that this interfaces, too, is setup perfectly. 
- I found out the problem was my rw01s connection to the WAN interface. Once I restarted all of my VMs I can now access my webpage. 
![image](https://github.com/RigPig/SEC-350/assets/90580134/6aa201bb-e80c-466c-bc8d-5737354322c2)

9. Configuring rsyslog services on log01
- I allowed UDP and TCP traffic on port 514 for prep. 

![image](https://github.com/RigPig/SEC-350/assets/90580134/11733d11-61d7-4ea4-b086-8c98bfb9b979)

I installed rsyslog on log01 and edited the /etc/rsyslog.conf file to be able to recieve syslog messages over ports 514.
Once I restarted rsyslog on my logging server, I can see the test message I sent from web01 to log01.

![image](https://github.com/RigPig/SEC-350/assets/90580134/fa1524d0-8d59-490a-b035-7c8290c8792f)

Also, for future use, I am able to layer my SSH sessions. This in general makes use of my network easier. Here I am SSH'd from rw01 into web01, and then from web01 into log01.
![image](https://github.com/RigPig/SEC-350/assets/90580134/71543756-3210-4ca8-8a11-31062242f89f)






