## Useful Commands
### Datacenter Router
```
router ospf 1
network 10.16.1.0 0.0.0.7 area 0
network 10.16.1.32 0.0.0.3 area 0
network 10.16.1.20 0.0.0.3 area 0
```

### East Router
```
router ospf 1
network 10.16.1.20 0.0.0.3 area 0
network 10.16.20.0 0.0.0.255 area 0
```

### West Router
```
router ospf 1
network 10.16.1.32 0.0.0.3 area 0
network 10.16.40.0 0.0.0.255 area 0
```

### Border Router
```
router ospf 1
network 10.16.1.0 0.0.0.7 area 0
```



## Wild cards
This is simple subtraction. If the subnet mask of a network is 255.255.255.0 you subtract that from 255.255.255.255 and would get 0.0.0.255.  
Examples:  
255.255.255.255 - 255.255.255.0 = 0.0.0.255  
255.255.255.255 - 255.255.255.248 = 0.0.0.7  
255.255.255.255 - 255.255.255.252 = 0.0.0.3  
