## Useful Commands
### BTV-Router
'''
en
conf t
hostname btv-router
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit
interface Serial 0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown
exit

router ospf 1
default-information originate
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
exit
'''

### MTL-Router
'''
en
conf t
hostname mtl-router
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit
interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
exit

router ospf 1
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
exit
'''

### BTV-Dist-Multi-Layer-Switch
'''
en
conf t
hostname btv-multi-layer-switch
ip routing
interface vlan 1
no shutdown
exit
interface vlan 5
no shutdown
ip address 172.16.5.1 255.255.255.0
exit
interface vlan 6
no shutdown
ip address 172.16.6.1 255.255.255.0
exit
interface vlan 10
no shutdown
ip address 172.16.10.2 255.255.255.0
exit

interface range FastEthernet 0/2
switchport acess vlan 5
exit
interface range FastEthernet 0/6
switchport access vlan 6
exit
interface range FastEthernet 0/1
switchport access vlan 10
exit

router ospf 1
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
'''