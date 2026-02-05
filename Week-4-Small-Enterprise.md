### MLS Configuration
`> enable`  
`# configure terminal`  
`(config)# hostname West-MLS`  
`(config)# ip routing`  
`(config)# interface FastEthernet0/1`  
`(config-if)# ip address 192.168.10.1 255.255.255.0`  
`(config-if)# no shutdown`  
`(config-if)# switchport trunk encapsulation dot1q`  
`(config-if)# switchport mode trunk`  
`(config-if)# exit`  
`(config)# interface FastEthernet0/2`  
`(config-if)# ip address 192.168.11.1 255.255.255.0`  
`(config-if)# no shutdown`  
`(config-if)# switchport trunk encapsulation dot1q`  
`(config-if)# switchport mode trunk`  
`(config-if)# exit`  
`(config)# vlan 100`  
`(config-vlan)# name WestClinic`  
`(config-vlan)# exit`  
`(config)# vlan 110`  
`(config-vlan)# name WestAdmin`  
`(config-vlan)# exit`  
`(config)# exit`  
