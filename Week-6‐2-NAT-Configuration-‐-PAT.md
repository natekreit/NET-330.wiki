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
3. Configure Routing  
`Router1(config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2`  


4. Configure PAT on Router 1  
* Define "Inside" and "Outside" on your NAT interfaces  
```
Router1(config)#interface fastEthernet 0/0
Router1(config-if)#ip nat inside
Router1(config-if)#exit
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip nat outside
Router1(config-if)#exit
```  

* Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)  
`Router1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`  

* Create an access-list that defines which internal IP's can use the Public IP pool test  
`Router1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`  

* Assign pool and access rule to interface with nat statement  
`Router1(config)#ip nat inside source list 1 pool test overload`  

* To verify PAT, go to Router1 and use this show ip nat translations command.  It show how TCP ports are used to track connections in the  NAT Table  
`Router1#show ip nat translations`