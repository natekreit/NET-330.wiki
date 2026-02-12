# Small Enterprise-Class Lab

## MLS commands
1. Adding VLANs to the MLS/Router 
``` 
enable
configure terminal
vlan 100
name Clinic
exit
vlan 110
name Office
exit
vlan 120
name Visitor
exit
vlan 50
name Counseling
exit
```

2. Enable Routing  
```
enable  
configure terminal  
ip routing
interface vlan 100
ip address 10.14.0.1 255.255.254.0
exit

ip routing
interface vlan 110
ip address 10.14.2.1 255.255.254.0
exit

ip routing
interface vlan 120
ip address 10.14.4.1 255.255.254.0
exit

ip routing
interface vlan 50
ip address 10.14.6.1 255.255.255.0
exit

ip routing
interface vlan 1
ip address 10.14.7.1 255.255.255.0
no shutdown
exit
```  
3. Configuring trunk ports to connect to edge switches.  
```
interface range FastEthernet 0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 50
switchport trunk allowed vlan add 1
```

## Core Switch commands
1. Adding VLANs to the Core switches
```  
enable
configure terminal
vlan 100
name Clinic
exit
vlan 110
name Office
exit
vlan 120
name Visitor
exit
vlan 50
name Counseling
exit
```
2. Configuring trunk ports to Router and Edge
```
enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 50
switchport trunk allowed vlan add 1
```

## Edge Switch commands
1. Adding VLANs to the Core switches  
```  
enable
configure terminal
vlan 100
name Clinic
exit
vlan 110
name Office
exit
vlan 120
name Visitor
exit
vlan 50
name Counseling
exit
```

2. Assigning ports  
```
enable
configure terminal
interface range FastEthernet0/2-7
switchport access vlan 100
exit

interface range FastEthernet0/8-13
switchport access vlan 110
exit

interface range FastEthernet0/14-17
switchport access vlan 120
exit

interface range FastEthernet0/18-20
switchport access vlan 50
exit

interface range FastEthernet0/21-23
switchport access vlan 1
exit
```

3. Configure Trunk to Core
```
enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 50
switchport trunk allowed vlan add 1
```
