# 1. OpenBSD as router configuration.
> [!CAUTION]
DON'T BLINDLY FOLLOW THOSE STEPS!

> [!NOTE]
This guide assumes that your OpenBSD router is running version 7.8 on amd64 and that the machine has two Ethernet ports, while the RouterBoard is running RouterOS 7.20 for the mipsbe architecture. Unbound is already configured on OpenBSD. All commands were run as root.
* First need to setup packets forwarding, open /etc/sysctl.conf and add next line:
```
# echo "net.inet.ip.forwarding=1" > /etc/sysctl.conf
```
> I will use only ipv4

* Then we need to configure and setup interfaces. You need to check your physical interfaces with `ifconfig`. In my case: WAN=em0 and LAN=em1. Create hostname.if files for this interfaces; i will setup static ip for WAN, if you need dynamic add dhcp line to file:
```
# echo "inet 10.0.0.254 255.255.255.0 up" > hostname.em0
```
* For LAN we don't need to add anything, just create hostname.if file:
```
# touch hostname.em1
```
* Now create vlan interfaces, i will create only two:
```
# vim hostname.vlan10
 parent em1
 vlan 10
 inet 192.168.10.1 255.255.255.0
 description "VLAN 10 - Shared Network"
 up
```
```
# vim hostname.vlan20
 parent em1
 vlan 20
 inet 192.168.20.1 255.255.255.0
 description "VLAN 20 - Administration Network"
 up
```
* After interfaces are ready, we need to setup dhcpd:
```
# rcctl enable dhcpd
# rcctl set dhcpd flags vlan10 vlan20
# vim /etc/dhcpd.conf
```
```
# dhcpd.conf example.
option  domain-name "example.net";

subnet 192.168.10.0 netmask 255.255.255.0 {
        option routers 192.168.10.1;
        option domain-name-servers 192.168.10.1;
        range 192.168.10.2 192.168.10.254;
}

subnet 192.168.20.0 netmask 255.255.255.0 {
        option routers 192.168.20.1;
        option domain-name-servers 192.168.20.1;
        range 192.168.20.2 192.168.20.254;
}
```
* Now we need to reload network to create interfaces and start dhcpd:
```
# sh /etc/netstart 
# rcctl start dhcpd
```
> On this step need to restart OpenBSD, so sysctl.conf processed changes.
* The last step is to configure OpenBSD's PF. I wll not copy here my full firewall setup, as example you could you use one from OpenBSD's "Building a Router" faq. I will show only essentials:
```
vim /etc/pf.conf
```
```
#First create Macros
wan = "em0"
vlan = "{ vlan10 vlan20 }"
lan_1 = "192.168.10.0/24"
lan_2 = "192.168.20.0/24"

#Then Options

#Then NAT
match out on $wan from { $lan_1 $lan_2 } nat-to ($wan)

#Filters/Block rules
block all
#This rules will separate both VLANs from each other
block in quick on vlan10 from $lan_1 to $lan_2
block in quick on vlan20 from $lan_2 to $lan_1

#Allow
pass out quick inet
pass in on $vlan inet from { $lan_1 $lan_2 } keep state
```
* Finally check pf.conf and and flush it:
```
# pfctl -vnf /etc/pf.conf
# pfctl -f /etc/pf.conf
```