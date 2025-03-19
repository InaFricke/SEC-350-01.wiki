# Lab 6.1  Port Forwarding and Jump Boxes

1. Remove your static route from rw01 `sudo ip route del 172.16.50.0/29 via 10.0.17.133 dev ens160`

![{7D09EDE3-1580-4E6B-A045-11B8478DCD2D}](https://github.com/user-attachments/assets/770bf767-7d9e-4671-a5e6-7069263566a3)

2. 
![{CE3AD8BE-670C-4FE7-8876-21EB1E811866}](https://github.com/user-attachments/assets/54537188-ec46-4dc6-bdc0-d3be03e2bab5)

3. 
![{BF5D135D-E12B-4DBA-A29A-BB0E83BB64B4}](https://github.com/user-attachments/assets/4bb46c7a-fc77-4f7d-b769-db8042e88d86)


![{6283DF0D-EFDA-4186-8D5C-8B44E38E8D9C}](https://github.com/user-attachments/assets/66687da2-dfe8-4218-acb0-aa9b53d82ef4)


![{3C3C9D33-D6B6-4059-947E-28E77470FC18}](https://github.com/user-attachments/assets/2aeef3aa-4345-40f4-868e-04d45b8ddc1e)

4. 
![{C5C2BC10-82AF-498E-AC9B-F077ABCCC838}](https://github.com/user-attachments/assets/b245e126-6f80-48dc-969a-c5791273ed4f)


5. 
![{EDC2D57C-FA22-4A3E-BA84-A93D3768C131}](https://github.com/user-attachments/assets/39896697-3b2e-41fc-84b4-be0aa975bcdd)

6. Restart

7. 
![{A8FCCF14-9F08-41DB-B4F8-8EC8D4D0C640}](https://github.com/user-attachments/assets/1f2cea5e-dd3a-41cd-a39f-4189b106d5e5)

# Firewalls and SSH

1. 
![{CE8DCA05-D50F-47AA-B767-E34DB696BA72}](https://github.com/user-attachments/assets/766cc77c-642e-4b97-b54a-4146d5e3d19c)


2. 
![{3AB29FAB-6CF6-4B85-9138-26916560EC1E}](https://github.com/user-attachments/assets/e85a931b-d7e8-44ac-9cd7-ae35dafbc6f6)

![{C6D15FFE-EDBF-45E6-992C-7C9D1491A472}](https://github.com/user-attachments/assets/4cd3ed74-0922-43ca-9c10-7f660e19dc59)

![{17057526-FA8B-4CFB-BBF9-B7224C8EA7EB}](https://github.com/user-attachments/assets/f51e1b0d-57ac-404c-bc94-126dcb82695c)

# Key Generation on rw01
1. `sudo ssh-keygen -t ed25519`

save to `/root/.ssh/JumpKey`

2.
 ```sh
cd /root/.ssh
ls
mkdir /home/ina/keys
mv JumpKey /home/ina/keys
mv JumpKey.pub /home/ina/keys
cd /home/ina/keys
ls
```

3. On Jump
`scp ina@10.0.17.33:/home/ina/keys/JumpKey.pub /home`

Error rw01 cannot connect to anything on DMZ

### Trouble shooting

1 - Check Network Connectivity on RW01
Network Assignment
rw01 → [10.0.17.33/24]
jump-ina → [172.16.50.4/29]

2 - Test Basic Network Connectivity
rw01 to jump FAILED

3 - Check Firewall Rules on fw01
show firewall name WAN-to-DMZ

```sh
set firewall name WAN-to-DMZ rule 200 action 'accept'
set firewall name WAN-to-DMZ rule 200 protocol 'tcp'
set firewall name WAN-to-DMZ rule 200 destination port '22'
set firewall name WAN-to-DMZ rule 200 source address '10.0.17.33'
set firewall name WAN-to-DMZ rule 200 destination address '172.16.50.4'
```

4 - Allow ICMP
```sh
set firewall name WAN-to-DMZ rule 201 action 'accept'
set firewall name WAN-to-DMZ rule 201 protocol 'icmp'
set firewall name WAN-to-DMZ rule 201 source address '10.0.17.33'
set firewall name WAN-to-DMZ rule 201 destination address '172.16.50.4'
```

5 - Verify NAT Rules

```sh
show nat destination
set nat destination rule 100 description 'Redirect SSH to jump-syed'
set nat destination rule 100 destination address '10.0.17.133'  # Firewall's WAN IP
set nat destination rule 100 destination port '22'
set nat destination rule 100 inbound-interface 'eth0'
set nat destination rule 100 protocol 'tcp'
set nat destination rule 100 translation address '172.16.50.4'
```

6 - Restart Network Services

7 - Failed so I tried adding

```sh
set firewall name WAN-to-DMZ rule 202 action 'accept'
set firewall name WAN-to-DMZ rule 202 protocol 'icmp'
set firewall name WAN-to-DMZ rule 202 source address 172.16.50.4
set firewall name WAN-to-DMZ rule 202 destination address 10.0.17.33
```
8 - 

7 - Try SSH Again
ssh -i /home/syed/Desktop/syed_jump_key [syed@172.16.50.4]

`scp ina@10.0.17.33:/home/ina/keys/JumpKey.pub /home`



![image](https://github.com/user-attachments/assets/20f99447-25c7-44a3-9a9f-e08b2916bc54)
THIS WAS THE ISSUE!!!!










Key: SHA256:AhFm5QGgv9atuJFWF+3lVOpg3MauNVeNfUOz+8t2fXs 

![{9ADF5997-3CE5-44CE-87A5-7840A183A3B8}](https://github.com/user-attachments/assets/a22339a3-1398-4886-b731-286730fccae1)

![{128C01D4-820B-440C-8267-C93EF085AEF9}](https://github.com/user-attachments/assets/b6a7252e-785d-4765-8db7-f3747907e05c)

![{FDB77023-5B9E-46A5-9800-37CBC4B3CB13}](https://github.com/user-attachments/assets/da05e822-d3ce-494e-9e69-d7b83a6f667f)




