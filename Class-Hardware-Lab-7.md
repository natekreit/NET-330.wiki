## Adding Vlans
```
enable
configure terminal
vlan 100
name G1-Admin
exit
vlan 110
name G1-Staff
exit
vlan 200
name G2-Admin
exit
vlan 210
name G2-Staff
exit
```

## Enabling Routing
```
enable  
configure terminal  
ip routing
interface vlan 100
ip address 172.16.10.1 255.255.255.0
exit

ip routing
interface vlan 110
ip address 172.16.11.1 255.255.255.0
exit

ip routing
interface vlan 200
ip address 172.16.20.1 255.255.255.0
exit

ip routing
interface vlan 210
ip address 172.16.21.1 255.255.255.0
exit

ip routing
interface vlan 1
ip address 153.104.1.1 255.255.255.0
no shutdown
exit
```

## Assigning Ports on edge switches
```
enable
configure terminal
interface range FastEthernet0/3-12
switchport access vlan 100
exit

interface range FastEthernet0/13-20
switchport access vlan 110
exit
```

## Configure trunk ports on MLS
```
enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 210
switchport trunk allowed vlan add 1
```