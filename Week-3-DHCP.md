[Home](https://github.com/natekreit/NET-330/wiki)  
Useful Commands:  
* `config t`, `interface vlan [VLANNUM]`, `ip helper-address [IPADDRofDHCPSERVER]`  
These commands allow you to forward dhcp addresses on the vlans.  

Kali Keyring issue:  
[Link to blog](https://www.kali.org/blog/new-kali-archive-signing-key/)  
* sudo wget https://archive.kali.org/archive-keyring.gpg -O /usr/share/keyrings/kali-archive-keyring.gpg  
changes public key  
* sudo timedatectl set-ntp true  
changes time to sync to ntp server  
* sudo apt update  
* sudo apt install isc-dhcp-server  
installs dhcp as a server