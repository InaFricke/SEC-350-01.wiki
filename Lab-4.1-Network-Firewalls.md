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
