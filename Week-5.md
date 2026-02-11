# Small Enterprise-Class Lab

## MLS commands
1. Adding VLANs to the MLS/Router  
* enable  
* configure terminal  
* vlan 100  
* name Clinic  
* vlan 110  
* name Office  
* vlan 120  
* name Visitor  
* vlan 50  
* name Counseling

2. Enable Routing  
* enable  
* configure terminal  
* ip routing
* interface vlan 100
* ip address 10.14.0.1 255.255.254.0
* exit

* ip routing
* interface vlan 110
* ip address 10.14.2.1 255.255.254.0
* exit

* ip routing
* interface vlan 120
* ip address 10.14.4.1 255.255.254.0
* exit

* ip routing
* interface vlan 50
* ip address 10.14.6.1 255.255.255.0
* exit

* ip routing
* interface vlan 1
* ip address 10.14.7.1 255.255.255.0
* no shutdown
* exit

## Core Switch commands


## Edge Switch commands
