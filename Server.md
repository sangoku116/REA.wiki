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

### named.conf

```
//
// named.conf
//
// Provided by Red Hat bind package to configure the ISC BIND named(8) DNS
// server as a caching only nameserver (as a localhost DNS resolver only).
//
// See /usr/share/doc/bind*/sample/ for example named configuration files.
//

options {
	listen-on port 53 { 127.0.0.1; 192.168.0.254; };
	listen-on-v6 port 53 { ::1; };
	directory 	"/var/named";
	dump-file 	"/var/named/data/cache_dump.db";
	statistics-file "/var/named/data/named_stats.txt";
	memstatistics-file "/var/named/data/named_mem_stats.txt";
	secroots-file	"/var/named/data/named.secroots";
	recursing-file	"/var/named/data/named.recursing";
	allow-query     { localhost; };

	/* 
	 - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
	 - If you are building a RECURSIVE (caching) DNS server, you need to enable 
	   recursion. 
	 - If your recursive DNS server has a public IP address, you MUST enable access 
	   control to limit queries to your legitimate users. Failing to do so will
	   cause your server to become part of large scale DNS amplification 
	   attacks. Implementing BCP38 within your network would greatly
	   reduce such attack surface 
	*/
	recursion yes;

	dnssec-enable yes;
	dnssec-validation yes;

	managed-keys-directory "/var/named/dynamic";
	geoip-directory "/usr/share/GeoIP";

	pid-file "/run/named/named.pid";
	session-keyfile "/run/named/session.key";

	/* https://fedoraproject.org/wiki/Changes/CryptoPolicy */
	include "/etc/crypto-policies/back-ends/bind.config";
};

logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

zone "." IN {
	type hint;
	file "named.ca";
};
zone "tampanama.com" IN {
	type master;
	file "tampanama.zone"
};

zone "0.168.192.in-addr.arpa" {
	type master;
	file "tampanama.rev";
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
```

### tampanama.zone

```
$TTL 7200
; tampanama.com
@	IN	SOA	serv.tampanama.com.	hostmaster.tampanama.com. {
		2021103000	; Serial
		12h		; Refresh
		15m		; Retry
		3w		; Expire
		3h		; Negative Cache TTL
};
	IN	NS	serv.tampanama.com.
serv	IN	A	192.168.0.254
www	IN	CNAME	serv
```

### tampanama.rev

```
$TTL 7200
; 0.168.190.IN-ADDR.ARPA.
@	IN	SOA	serv.tampanama.com hostmaster.tampanama.com. {
				2021103000 ; serial
				3h	; refresh
				15m	; update retry
				3w	; expiry
				3h )	; nx = nxdomain ttl
	IN	NS	serv.tampanama.com.
254	IN	PTR	serv.tampanama.com.
```

## LDAP Config

## Wi-Fi Config

### hostapd.conf

```
interface=wlan0
#bridge=br0

# SSID to be used in IEEE 802.11 management frames
ssid=REA705
# Driver interface type (hostap/wired/none/nl80211/bsd)
driver=nl80211
# Country code (ISO/IEC 3166-1)
country_code=CA

# Operation mode (a = IEEE 802.11a (5 GHz), b = IEEE 802.11b (2.4 GHz)
hw_mode=a
# Channel number
channel=36
# Maximum number of stations allowed
#max_num_sta=5

# Bit field: bit0 = WPA, bit1 = WPA2
wpa=2
# Bit field: 1=wpa, 2=wep, 3=both
auth_algs=1

# Set of accepted cipher suites; disabling insecure TKIP
wpa_pairwise=CCMP
# Set of accepted key management algorithms
wpa_key_mgmt=WPA-PSK
wpa_passphrase=Somepassphrase

# hostapd event logger configuration
logger_stdout=-1
logger_stdout_level=2

# Uncomment and modify the following section if your device supports 802.11ac
## Enable 802.11ac support
ieee80211ac=1
## QoS support
wmm_enabled=1
## Use "iw list" to show device capabilities and modify ht_capab accordingly
#ht_capab=[HT40+][SHORT-GI-40][TX-STBC][RX-STBC1][DSSS_CCK-40]
```
