- Add a firewall rule so web01 can access the internet and download mod_security + php
![image](https://github.com/RigPig/SEC-350/assets/90580134/e809cb33-f66b-439f-ac1a-f094b0cf1da7)

![image](https://github.com/RigPig/SEC-350/assets/90580134/1f0369e5-2ba1-444f-bca8-4f97d1b38696)

(also need this rule for traffic from WAN to enter DMZ)
![image](https://github.com/RigPig/SEC-350/assets/90580134/ce30f76f-87fe-4b12-9dd0-887921a84551)


Install mod_security + php:

`sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`

