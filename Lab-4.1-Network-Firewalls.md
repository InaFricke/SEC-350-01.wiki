# Lab 4.1 Network Firewalls 1

### Pre-Req

`rw01 can ping web01 via its static route, rw01 can browse to web01` `172.16.50.3`  

`wks01 can browse web01` `http://172.16.50.3/`  

`wks01 can browse wazuh ` `https://172.16.200.10`

`web01 can ping wazuh`

ALL WORKING SNAPSHOTS DONE

## Task 1: Configuring fw01 

Create and link firewall zones to interfaces (eth0, eth1, eth2)

```sh
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
```

# Creating default drop and log rules across fw01

### Step 1: WAN and DMZ firewalls

we have created firewalls for WAN to DMZ and DMZ to WAN, we are going to lock them down with a default drop directive, and we will log violations of the firewall rules.  We have also assigned firewalls to the respective direction of communication between zones.

```sh
#Firewalls for WAN and DMZ

 set firewall name WAN-to-DMZ default-action drop

 set firewall name DMZ-to-WAN default-action drop

 set firewall name WAN-to-DMZ enable-default-log

 set firewall name DMZ-to-WAN enable-default-log

#Assigning Firewalls to Zones

set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ

```
rw01 should not be able to ping web01

#### Deliverable 1

This screenshot indicates
* That the default drop rule for WAN-TO-DMZ via eth0 was invoked. 
* The source ip is rw01
* The destination ip is web01
* The protocol was ICMP

![{30E639AE-9EED-4B3B-8D99-79ED5DD244C5}](https://github.com/user-attachments/assets/2f699ffd-9f03-48cf-83cd-e05c4931b4e1)

### Step 2: Allow http inbound

updated DMZ-to-WAN firewall rule that will allow connections that were let in the door, back out again

```sh
set firewall name WAN-to-DMZ rule 10 action 'accept'  
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'  
set firewall name WAN-to-DMZ rule 10 destination port 80  
set firewall name WAN-to-DMZ rule 10 protocol tcp    
```



