This page is for the server side of the application 


# Current prototype

The current prototype is running Alpine Linux with ZFS on a raspberry pi 4. It has Apache, MySQL and PHP installed to serve as web server. It is also a Wi-Fi access point providing DHCP as well as DNS in an air-gaped environment.

## Apache Config

## PHP Config

## DHCP Config
```
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp-server/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#
option domain-name-servers 192.168.0.254;
option subnet-mask 255.255.255.0;
option routers 192.168.0.254;
subnet 192.168.0.0 netmask 255.255.255.0{
	range 192.168.0.100 192.168.0.250;
}
```
## DNS Config

## LDAP Config

## Wi-Fi Config
