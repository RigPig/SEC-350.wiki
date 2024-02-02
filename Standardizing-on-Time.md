### I have setup a [Syslog](https://github.com/RigPig/SEC-350/wiki/Syslog) server on my log01 machine and configured the client on my web01 machine. In logs across all of our systems, time is not consistent. None of my systems record the time zone within the syslog entry. If the time parameters are not consistent across all the devices on an enterprises system, developing a sound timeline for events spanning multiple log sources and time zones is made more difficult. 

1. Changing the rsyslog.conf files

This screenshot demonstrates what I am talking about:
![image](https://github.com/RigPig/SEC-350/assets/90580134/f452606f-d4a6-4095-a6a5-17b1bc20a01c)

The log entry that would be forwarded to my log server has no indication of the year or time zone.
In 'rsyslog.conf', commenting out this line:

![image](https://github.com/RigPig/SEC-350/assets/90580134/b4dd8faa-7dd0-45e0-b648-a8a2f3fd8964)

makes rsyslog use precision timestamps.
We can see the difference now.
![image](https://github.com/RigPig/SEC-350/assets/90580134/bb786f13-2835-49c3-9116-90acac600f16)

I edited the rsyslog.conf file in web01 and log01 so their logs are also more precise. 
![image](https://github.com/RigPig/SEC-350/assets/90580134/9678f67a-f0d6-4609-8cc9-103d75ea9319)
![image](https://github.com/RigPig/SEC-350/assets/90580134/4904054c-c086-486a-ba24-9d6e7cd91092)

2. Changing the time settings for various operating system logs
It may be important to note the difference in editing time settings for logs in different operating systems.

**Ubuntu**

Ubuntu relies on the system's time settings to ensure accurate time stamps in logs. This is configured via systemd.

**Rocky Linux**

Similar to Ubuntu, Rocky Linux log time stamps depend on the system's time configuration set through systemd

**Enhancing Log Time Stamps**
- [Network Time Protocol](https://www.techtarget.com/searchnetworking/definition/Network-Time-Protocol) can be configured for accurate time synchronization across devices. 
- It is important to make sure the linux distro is using the right time zone with 'timedatectl'





