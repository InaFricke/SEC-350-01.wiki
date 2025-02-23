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
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"   
show firewall name WAN-to-DMZ
```
![{77FEADF8-C91F-4DDB-B827-BEB3E878F88B}](https://github.com/user-attachments/assets/714ac4db-981e-4722-9ca5-0ff10f3fe01b)

Try to connect via http, the connection should still fail or RW01

![{0267D343-C134-4E9D-88C2-4F98FF31DEA4}](https://github.com/user-attachments/assets/4e523598-63e4-4c23-a520-2ce51cded8cb)


### Step 3: Allowing established connections back out again.

We will reserve rule 1 for two conditions.  The first is to allow established connections back out again, the second would be to have an open rule where all connections are allowed.  Typically this would be the only rule in such a firewall.

updated DMZ-to-WAN firewall rule that will allow connections that were let in the door, back out again.

```sh
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state establish 'enable'
```
Deliverable 2:  

![{60FD9C8A-7F91-4692-8CA4-5D733D8C6882}](https://github.com/user-attachments/assets/dcfbb42a-cc16-4d4d-93b9-5fb272905c5c)

### Step 4: DMZ and LAN Traffic Firewalls

We are going to continue our firewalling by creating default firewalls for LAN and DMZ and link them to zone policies. 

```sh
set firewall name LAN-to-DMZ default-action drop

set firewall name DMZ-to-LAN default-action drop

set firewall name LAN-to-DMZ enable-default-log

set firewall name DMZ-to-LAN enable-default-log

set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN

set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ

```
![{BAB12D8C-465F-4235-A242-CF3324BE27D0}](https://github.com/user-attachments/assets/f1bc9e9f-f006-4c96-86dc-ce64fcecaadc)

### Step 5: Wassup with Wazuh?

Right now we have firewalls whose only rules are to drop everything (except port 80 to web01 from the WAN).  We are now going to use debugging techniques shown earlier to find out why our wazuh traffic doesn’t work between DMZ and LAN (actually MGMT, but fw01 does not know about the MGMT network, just the LAN).

The Wazuh server expects clients to connect to it via tcp/1514 and tcp/1515, this is a good connection to start with.  We will examine or logs to see if there are any drop messages for these ports.


Deliverable 3 (Does it matter if I am not getting 1515 for DPT?)
![{AD03D8E4-A210-45FB-A67A-6FCC351FDD56}](https://github.com/user-attachments/assets/915d6184-eca7-4588-b851-a6c81ee55073)

### Step 6: Allow Wazuh agent communications

The following firewall rule allows 1514,1515 TCP through the DMZ-to-LAN firewall

```sh
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 source address 172.16.50.3
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 establish enable

```
# ERROR from `set firewall name LAN-to-DMZ rule 1 establish enable`

![{58B1FFDE-E352-4089-BF5C-E77064EC5BA3}](https://github.com/user-attachments/assets/7e38c8cd-8c17-4ced-989e-68c4d6bd151f)

![{0BE745B5-697D-4BC3-932D-1EB82FF79F88}](https://github.com/user-attachments/assets/9def84ad-da79-4e91-baf8-9bc4bcc045b0)

`set firewall name DMZ-to-LAN rule 1 action accept`

Step 7: Allowing established wazuh traffic back (NOT WORKING)

Deliverable 4

![{9C5D02B5-7F9F-428A-AC17-F985EEEDADCC}](https://github.com/user-attachments/assets/6fb92964-9b41-42d8-8425-c4ece3d5186c)

### Step 8: Configure LAN-TO-WAN Firewall

LAN to WAN

```sh
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set firewall name LAN-to-WAN rule 1 action accept
commit
save
```

WAN to LAN

```sh
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable
commit
save

```





