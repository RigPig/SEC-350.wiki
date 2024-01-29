Logging is crucial in this field. Logs enable accountability and allow for help in making sure people are compliant, they help with investigations, and operations and maintenance. I have a CentOS VM inside my isolated DMZ that is going to record logs. Part of this setup is having syslog traffic move from my other systems to my logging server. 

### Setting up the Syslog Server
I allowed UDP and TCP traffic on port 514, the port for syslog traffic
![image](https://github.com/RigPig/SEC-350/assets/90580134/da05dd2f-180c-466f-a3f9-c7f974b4b077)

On Log01, I need to modify the rsyslog config file to recieve syslog messages over the ports I just opened on my firewall. 

- sudo vi /etc/rsyslog.conf
![image](https://github.com/RigPig/SEC-350/assets/90580134/922d1448-f5e1-4d7a-b8e7-390baecdd7ed)

now, rsyslog is listening on these ports.
![image](https://github.com/RigPig/SEC-350/assets/90580134/4f89ebab-6cf8-4a29-b38d-ca6f0f7e4b08)

### Configuring rsyslog client on web01
- sudo yum install rsyslog
I created a file, 'sec350.conf' in directory /etc/rsyslog.d/, and added this line in the file
![image](https://github.com/RigPig/SEC-350/assets/90580134/aca38d3c-05dc-4d3f-b3cb-385e93a2a972)'

and restarted rsyslog on web01

user=syslog facility

notice=syslog priority

@=UDP, @@ means TCP, so we are only going to send UDP

172.16.50.5=Remote Syslog Server
I sent a syslog message on web01
![image](https://github.com/RigPig/SEC-350/assets/90580134/35551d03-25c4-40a9-8c39-62fd1099fadd)

And we can see it in log01's /var/log/messages file 
![image](https://github.com/RigPig/SEC-350/assets/90580134/5ce7029d-a170-4b6c-80f3-032920257da1)






