# VLAN Setup
## West Distribution MLS
```
enable
configure terminal
vlan 10
name Guest
exit
vlan 20
name Clinic
exit
vlan 30
name BuildingControl
exit
vlan 40
name Backbone
exit
vlan 50
name Counseling
exit

enable  
configure terminal  
ip routing
interface vlan 10
ip address 172.16.0.1 255.255.252.0
exit

ip routing
interface vlan 20
ip address 172.16.4.1 255.255.252.0
exit

ip routing
interface vlan 30
ip address 172.16.8.1 255.255.254.0
exit

ip routing
interface vlan 40
ip address 172.16.10.1 255.255.255.0
exit

ip routing
interface vlan 50
ip address 172.16.11.1 255.255.255.0
no shutdown
exit
```

## Main Central Distribution
```
enable
configure terminal
vlan 10
name Guest
exit
vlan 20
name Clinic
exit
vlan 30
name BuildingControl
exit
vlan 40
name Backbone
exit
vlan 60
name Production
exit
vlan 70
name Development
exit
vlan 80
name HealthRecords
exit


enable  
configure terminal  
ip routing
interface vlan 10
ip address 172.16.0.1 255.255.252.0
exit

ip routing
interface vlan 20
ip address 172.16.4.1 255.255.252.0
exit

ip routing
interface vlan 30
ip address 172.16.8.1 255.255.254.0
exit

ip routing
interface vlan 40
ip address 172.16.10.1 255.255.255.0
exit

ip routing
interface vlan 60
ip address 172.16.12.1 255.255.255.0
exit

ip routing
interface vlan 70
ip address 172.16.13.1 255.255.255.0
exit

ip routing
interface vlan 80
ip address 172.16.14.1 255.255.255.0
exit
```

## Main East Distribution
```
enable
configure terminal
vlan 10
name Guest
exit
vlan 20
name Clinic
exit
vlan 30
name BuildingControl
exit
vlan 40
name Backbone
exit
vlan 90
name Psych
exit


enable  
configure terminal  
ip routing
interface vlan 10
ip address 172.16.0.1 255.255.252.0
exit

ip routing
interface vlan 20
ip address 172.16.4.1 255.255.252.0
exit

ip routing
interface vlan 30
ip address 172.16.8.1 255.255.254.0
exit

ip routing
interface vlan 40
ip address 172.16.10.1 255.255.255.0
exit

ip routing
interface vlan 90
ip address 172.16.15.1 255.255.255.0
exit

```