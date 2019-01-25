This is a bit of a scratch pad at this point... I will be back to clean this up :)

## Headless Setup

Headlessly set the SSID (wifi - network & password): https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

## Services

` service --status-all`

` service --status-all | more`

` service --status-all | grep ntpd`

` service --status-all | less`

The services running on current config:

`blinky.service  `
`mongodb.service `
`rocket.chat.service`

check the status: 

`sudo service rocket.chat status`

`start/stop a service: sudo <ServiceName> start/stop`

`sudo service blinky.service stop`

Remove a Service

`systemctl stop [servicename]`

`systemctl disable [servicename]`

`rm /etc/systemd/system/[servicename]`

`rm /etc/systemd/system/[servicename] symlinks that might be related`

`systemctl daemon-reload`

`systemctl reset-failed`

## Setting up DNSMasq

We need to update and then install networking tools

`sudo apt-get update`

`sudo apt-get install dnsutils`

Then we install DNSMasq

> sudo apt-get install -y dnsmasq

> Then you can test with this: 

> dig @192.168.178.28 +short www.facebook.com 

## Debugging DNSMasq

I was able to run the dig command above (pointed at the machine with the DNS server on it) and get back the expected IP. Once that was done I tried pointing the dig command directly at the router which had the machine with the DNS server set as the primary DNS server for the router through the UI config (192.168.0.1). The command seemed to hang and I was not sure where the problem was or how to approach it. Joel suggested I run:

`cat /etc/resolv.conf`

This file holds the IP addresses of the DNS servers returned from the router. The IPs recorded here after I ran the test sequence did not match what was set in the router which leads me to believe that the router is not returning the primary DNS server as it is set for some reason. The next step is to get the router to return the expected IP address as set in its conifg.

## Device Config

`cd /etc/hosts `

and set respective pi name to master and slave

change the password for the default user pi by running the passwd command. For now I am using 'neversaydie' but this should be made more secure and the whole thing should be mitigated by ssh key.

## Headless SSID Config

`sudo vim /etc/wpa_supplicant/wpa_supplicant.conf`

Then...

`network={`
    `ssid="«your_SSID»"`
    `psk="«your_PSK»"`
`}`