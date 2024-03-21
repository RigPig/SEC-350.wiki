- Add a firewall rule so web01 can access the internet and download mod_security + php
![image](https://github.com/RigPig/SEC-350/assets/90580134/e809cb33-f66b-439f-ac1a-f094b0cf1da7)

![image](https://github.com/RigPig/SEC-350/assets/90580134/1f0369e5-2ba1-444f-bca8-4f97d1b38696)

(also need this rule for traffic from WAN to enter DMZ)
![image](https://github.com/RigPig/SEC-350/assets/90580134/ce30f76f-87fe-4b12-9dd0-887921a84551)


Install mod_security + php:

`sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`

### Troubleshooting rw01 device unable to communicate with web01
Process: on rw01, curling http://172.16.50.3 and ping returned nothing. 
- Made sure web01's internal firewall allowed traffic
- Tinkered with WAN-to-DMZ firewall. It looked like the screenshot above.
- Removed state established enable from rule 1. This solved the problem. 
- Thinking about the solution, I need to remind myself what this is specifying. With state established enabled, only packets from established connections would be accepted. Since I am trying to establish a connection with rw01 and web01, the packets were dropped.


This lad was a very good reminder of when I used mod_security [last year](https://github.com/RigPig/Personal-Learning/wiki/Testing-Mod_Security-protection-against-XSS-attack-and-a-Directory-Traversal-Attack) to test XSS attacks on a web server. It was nice brushing up on this knowledge. 
