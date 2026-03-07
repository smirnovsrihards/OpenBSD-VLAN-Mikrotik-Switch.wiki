* First create backup (if needed)
```
/system backup save name=router_backup_date
/file print
```
* Will ask for admin password to unencrypt backup:
```
/system backup load name=test
```

* Create Bridge:
```
/interface bridge
add name=br-switch vlan-filtering=yes protocol-mode=none
```
* Add Ports to bridge
```
/interface bridge port
add bridge=br-switch interface=ether1 frame-types=admit-only-vlan-tagged
add bridge=br-switch interface=ether2 pvid=10
add bridge=br-switch interface=ether3 pvid=20
```
* Assign VLANs to corresponding ports
```
/interface bridge vlan
add bridge=br-switch vlan-ids=10 tagged=ether1 untagged=ether2
add bridge=br-switch vlan-ids=20 tagged=ether1 untagged=ether3
```
* Switch Management:
```
/interface vlan
add name=mgmt-vlan vlan-id=20 interface=br-switch
```
* Assign IP:
```
/ip address
add address=192.168.20.2/24 interface=mgmt-vlan
```
* Disable unnecessary services:
```
/ip service disable telnet,ftp,www,api,api-ssl
```