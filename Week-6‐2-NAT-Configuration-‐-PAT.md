## Useful Commands
1. Configure interfaces on Router 1  
```
Router>enable
Router#configure terminal
Router(config)#hostname Router1
Router1(config)#interface fastEthernet 0/0
Router1(config-if)#ip address 192.168.0.1 255.255.255.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip address 30.0.0.1 255.0.0.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
```  

2.  Configure Interfaces on Router 2
```
Router>enable
Router#configure terminal
Router(config)#hostname Router2
Router2(config)#interface fastEthernet 0/0
Router2(config-if)#ip address 20.0.0.1 255.0.0.0
Router2(config-if)#no shutdown
Router2(config-if)#exit
Router2(config)#interface serial 0/0/0
Router2(config-if)#ip address 30.0.0.2 255.0.0.0
Router2(config-if)#no shutdown
Router2(config-if)#exit
```  