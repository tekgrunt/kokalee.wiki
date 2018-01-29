This is a bit of a scratch pad at this point... I will be back to clean this up :)

## Services

service --status-all
service --status-all | more
service --status-all | grep ntpd
service --status-all | less

The services running on current config:
blinky.service  
mongodb.service 
rocket.chat.service

check the status: sudo service rocket.chat status

start/stop a service: sudo <ServiceName> start/stop

sudo service blinky.service stop

## Setting up DNSMasq

We need to update and then install networking tools
	sudo apt-get update
	sudo apt-get install dnsutils

Then we install DNSMasq

sudo apt-get install -y dnsmasq  