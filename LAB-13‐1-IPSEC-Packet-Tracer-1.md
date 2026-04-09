## Routing Setup
### Champlain Router
```
en 
conf t
interface FastEthernet 0/1
ip address 172.16.84.1 255.255.255.0
no shutdown
exit
interface FastEthernet 0/0
ip address 216.93.144.2 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 216.93.144.1
```

### Middlebury Router
```
en
conf t
interface FastEthernet 0/0
ip address 140.230.18.2 255.255.255.0
no shutdown
exit
interface FastEthernet 0/1
ip address 192.168.25.1 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 140.230.18.1
```

### VTEL ISP
```
en
conf t 
interface FastEthernet 0/0
ip address 216.93.144.1 255.255.255.0
no shutdown
exit
interface FastEthernet 0/1
ip address 140.230.18.1 255.255.255.0
no shutdown
exit
```

## Access Lists
### Champlain Router
```
en
conf t
access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255
```

### Middlebury Router
```
en
conf t
access-list 101 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255
```

## IKE Config Phase 1
### Champlain Router
```
en
conf t
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 140.230.18.2
```

### Middlebury Router
```
en
conf t
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 216.93.144.2
```

## IKE Config Phase 2
### Create transform-set on both Champlain and Middlebury Routers
```
en
conf t
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
```

### Champlain Router
```
en
conf t
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 101
exit
```

### Middlebury Router
```
en
conf t
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Champlain
set peer 216.93.144.2
set transform-set VPN-SET
match address 101
exit
```

## Configure the "crypto map" on the outgoing interface
### Both Champlain and Middlebury Router
```
en
conf t
interface FastEthernet 0/0
crypto map VPN-MAP
```