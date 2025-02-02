# VYOS
### is a fully functional but console based network appliance and it is a favorite among networking and security professionals.

## Configuring basic routing on fw01

Changes are made to the running configuration by entering “configure” mode.  These changes are applied to the running configuration via “commit”.  The changes persist after reload only if you “save” them.  You leave configuration mode via the “exit” command.

#### Setting the Hostname

`configure `

`set system host-name fw1-ina`

`commit`

`save`

`exit`

#### Interface Assignment

First, check if any interfaces are configured with a dhcp. If it is, then you will need to run the delete command as seen below to delete the DHCP configuration. If there is no dhcp configuration, then you do not & can skip it.

![image](https://github.com/user-attachments/assets/9bfb480e-8c71-4bb8-9173-9ec0aab242fd)

`configure `

`set interfaces ethernet eth2 description ina-LAN`

`commit`

`save`

`exit`

`set interfaces ethernet eth1 description ina-DMZ`

`set interfaces ethernet eth0 description SEC350WAN`

Your IPs for DMZ and LAN should be identical to those shown below.  Your WAN IP Address will be individual Again, you are not 10.0.17.110.

`set interfaces ethernet ethX address IPADDRESS/MASK` (I am not sure I did this)

### Gateway and DNS

The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet.  We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.

![image](https://github.com/user-attachments/assets/6e93754a-f120-4492-8403-46a7b01b83cf)

check connectivity with google

### Configuring fw01 for NAT and DNS Forwarding on fw01

![image](https://github.com/user-attachments/assets/b3c207b5-e06e-4b38-a09f-3cb7976d09d1)

![image](https://github.com/user-attachments/assets/398b2a61-8c32-4534-b526-e6f3be0ab65a)

### Change default PW on Vyso

![image](https://github.com/user-attachments/assets/8ae2403b-d8be-4555-bbe1-f50f15ad0dde)
