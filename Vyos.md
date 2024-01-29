I setup the firewall for my network using VyOS, an open source router and firewall platform. I am going to document basic commands that VyOS uses.

I was given a fw VM that has VyOS installed on it.

![image](https://github.com/RigPig/SEC-350/assets/90580134/3404e868-5a35-4a77-b512-9ad022fdb36c)

It has three network adapters because my LAN, DNZ and WAN need to be able to filter packets through my firewall.

![image](https://github.com/RigPig/SEC-350/assets/90580134/186a24d1-5994-4b2e-82d1-c67643a1546f)

### Setting the Hostname
VyOS requires you to enter the 'configure' state to make config changes to the system. I entered this mode to set the hostname, and for all steps going forward.
![image](https://github.com/RigPig/SEC-350/assets/90580134/0afe606a-963c-48aa-bed9-313827ef2619)

