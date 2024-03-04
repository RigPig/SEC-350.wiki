### Updating VyOS
- New system images can be added using the `add system image` command. The command will extract the chosen image and will prompt you to use the current system configuration and SSH security keys, allowing for the new image to boot using the current configuration.
`add system image <url | path> [vrf name] [username user [password pass]]`
- Use this command to install a new system image. You can reach the image from the web (http://, https://) or from your local system, e.g. /tmp/vyos-1.2.3-amd64.iso.
***
### Configuring RIP 

- Enable RIP on eth2(LAN) and advertise the DMZ Network on fw01

`set protocols rip interface eth2`

`set protocols rip network 172.16.50.0/29`
- Enable RIP on eth0(LAN) and advertise the MGMT network on fw-mgmt

`set protocols rip interface eth0`

`set protocols rip network '172.16.200.0/28'`
***
### Firewall Zones Creation, assigning zone to adapter
`set zone-policy zone 'Name of zone' firewall name 'name of firewall'`

`set zone-policy zone 'name of zone' interface 'name of interface'`
***
### Firewall rule creation
`set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 action 'accept'`

`set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 description 'wazuh agent communications with wazuh'`

`set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 destination address '172.16.200.10'`

`set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 destination port '1514-1515'`

`set firewall name <NETWORK-NAME>-to-<NETWORK-NAME-2> rule 10 protocol 'tcp'`
***
### Debugging and troubleshooting
- Double check that the commands are spelled correctly and on the correct firewalls
- traceroute icmp packets between the segmented networks can help determine which rule is misconfigured

[fw01 config commands](https://github.com/RigPig/SEC-350/blob/main/fw01-config.week4.txt)
[fw01-mgmt config commands](https://github.com/RigPig/SEC-350/blob/main/fw-mgmt.week4.txt) 
