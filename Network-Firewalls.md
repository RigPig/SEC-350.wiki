### Updating VyOS
- New system images can be added using the `add system image` command. The command will extract the chosen image and will prompt you to use the current system configuration and SSH security keys, allowing for the new image to boot using the current configuration.
`add system image <url | path> [vrf name] [username user [password pass]]`
- Use this command to install a new system image. You can reach the image from the web (http://, https://) or from your local system, e.g. /tmp/vyos-1.2.3-amd64.iso.