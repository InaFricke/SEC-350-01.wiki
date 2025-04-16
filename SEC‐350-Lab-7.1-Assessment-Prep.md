
![{6198CC27-229D-4EFA-811D-E3D961A2F4A4}](https://github.com/user-attachments/assets/59c5bab5-949b-41a0-a71f-3cf4f3489dd6)

## Firewall Config
show configuration commands | grep -v "syslogglobal"\|:ntp\|:login\|:console\|:config\|:hw-id\|:loopback\|:contrack | more
#### fw01
```sh
### Base Config  
configure  
set system name-server 10.0.17.2  
set system host-name edge-ina  
set protocol static route 0.0.0.0/0 next-hop 10.0.17.2  

### Ethernet Setup  
set interfaces ethernet eth0 description 'Sec350-WAN'  
set interfaces ethernet eth1 description 'Sec350-DMZ'  
set interfaces ethernet eth2 description 'Sec350-LAN'  
set interfaces ethernet eth0 address '10.0.17.133/24'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 address '172.16.150.2/24'  

### Setting up NAT Rules  
set protocols rip interface 'eth2'  
set protocols rip network '172.16.50.0/29'  

set nat source rule 10 description 'Nat DMZ to WAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address masquerade  

set nat source rule 20 description 'NAT FROM DMZ to WAN'  
set nat source rule 20 outbound-interface 'eth0'  
set nat source rule 20 source address '172.16.150.0/24'  
set nat source rule 20 translation address masquerade  

###  DNS Forwarding Setup
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.3'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding system  

commit  
save  

### MGMT Network Forwarding NAT  
configure  
set nat source rule 30 description 'MGMT TO WAN'  
set nat source rule 30 outbound-interface 'eth0'  
set nat source rule 30 source address '172.16.200.0/28'  
set nat source rule 30 translation address masquerade  
set service dns forwarding listen-address '172.16.200.2'  

```


#### mgmt-fw
```sh
set system conntrack modules ftp
set system conntrack modules h323
set system conntrack modules nfs
set system conntrack modules pptp
set system conntrack modules sip
set system conntrack modules sqlnet
set system conntrack modules tftp

set system console device ttyS0 speed '115200'
set system host-name 'fw-mgmt-ina'

set system login user vyos authentication encrypted-password '$6$YUTCBnI17XuxPfv7$UQXsMiDLSJsDs9MPJ2PQ.9IjMk5MrKu6IIQRJsS.UVkvYeQXFvuJvZMTQFYjkbTkRshVAYECJS337kHAS/'
set system login user vyos authentication plaintext-password ''

set system name-server '172.16.150.2'
set system ntp server time1.vyos.net
set system ntp server time3.vyos.net

set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'

set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'
set zone-policy zone LAN interface 'eth0'
set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'
set zone-policy zone MGMT interface 'eth1'

set firewall name MGMT-to-LAN rule 10 action 'accept'
set firewall name MGMT-to-LAN rule 10 state established 'enable'
set firewall name MGMT-to-LAN rule 10 state related 'enable'
set firewall name MGMT-to-LAN rule 20 action 'drop'
set firewall name MGMT-to-LAN rule 20 state new 'enable'

set firewall name LAN-to-MGMT rule 10 action 'accept'
set firewall name LAN-to-MGMT rule 10 state established 'enable'
set firewall name LAN-to-MGMT rule 10 state related 'enable'
set firewall name LAN-to-MGMT rule 20 action 'drop'
set firewall name LAN-to-MGMT rule 20 state new 'enable'

set interfaces ethernet eth0 address '192.168.1.1/24'
set interfaces ethernet eth1 address '172.16.150.1/24'

set nat source rule 100 outbound-interface 'eth0'
set nat source rule 100 source address '172.16.150.0/24'
set nat source rule 100 translation address masquerade

```


## Nginx Webserver

```sh
sudo apt update
sudo apt upgrade
sudo apt install nginx php
sudo systemctl status nginx
```

```sh
rm /var/www/html/*
vi /var/www/html/index.html
```

![image](https://github.com/user-attachments/assets/0723e18e-25bf-49d8-9dda-a49b54ad9003)

```sh
systemctl restart nginx
```

Test:
`curl http//172.16.50.4`

![image](https://github.com/user-attachments/assets/c39a58d3-6338-48b0-a387-bc7238ca5f5d)

## Key Pair for Passwordless Login (Windows to Linux)

On Windows open powershell

```sh
ssh-keygen -t rsa -b 2048
cat C:\Users\ina\.ssh\id_rsa.pub
scp C:\Users\ina\.ssh\id_rsa.pub ina@172.16.50.4:/home/ina/.ssh/authorized_keys
```

On Linux 

```sh
cd ~/.ssh
cat authorized_keys
mkdir -p ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

On Windows open powershell

```sh
ssh ina@ip
```
