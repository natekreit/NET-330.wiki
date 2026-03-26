## Useful Commands
### Router 3 (Standard ACL)
```
en
cisco #this is the password
conf t
ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface serial 0/0/0
ip access-group STND-1 in
exit
exit
copy run start
```

### Router 2 (Extended ACL)
```
en
cisco #this is the password
conf t
ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-1 out
exit
exit
copy run start
```

### Router 1 (Deny all access from ISP to file server)
```
en
cisco #this is the password
conf t
ip access-list extended FILE-1
deny ip 200.200.200.0 0.0.0.3 host 192.168.20.210
permit ip any any
exit
interface serial 0/2/0
ip access-group FILE-1 in
exit
exit
copy run start
```

### Router 1 (Only web access to web server)
```
en
cisco #this is the password
conf t
ip access-list extended WEB-1
permit tcp any host 192.168.20.201 eq www
exit
interface FastEthernet 0/0
ip access-group WEB-1 out
exit
exit
copy run start
```