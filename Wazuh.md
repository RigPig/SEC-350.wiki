Wazuh is an open-source security monitoring platform that helps organizations detect and respond to security threats across their IT infrastructure. It provides an extensive set of features for threat detection, log analysis, intrusion detection, vulnerability detection, and compliance management.

I will be installing wazuh on a designated VM

![image](https://github.com/RigPig/SEC-350/assets/90580134/20553e9d-f151-4dc8-a8ca-eec3046548bb)

### Wazuh Install
`curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`
- Take note of the wazuh password after install
- On my device mgmt01 on the same network segment, I can now open the wazuh dashboard in a web browser

### Agent Setup
- agents tab 
![image](https://github.com/RigPig/SEC-350/assets/90580134/779bd462-f27c-4057-89bc-8bf4bf38e27c)
- Fill out the information for the device the agent is being installed on
- Command will be given to run on the device to install the agent 
![image](https://github.com/RigPig/SEC-350/assets/90580134/7b22b1ed-63d1-45d7-bf60-1469e514903d)

- Run the command, enable and start the agent
`sudo systmectl deamon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent`

With the agent installed, the agents tab back in the wazuh dashboard should now be populated, showing that wazuh is monitoring the device.

### Agent Files
- Located /var/ossec/etc/shared 

![image](https://github.com/RigPig/SEC-350/assets/90580134/e2a02e1d-368d-470f-8135-051d7c1107a0)

