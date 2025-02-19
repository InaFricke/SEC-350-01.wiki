### Student IP assignments

restart things if nessisary

/29 issues

[IP's](https://docs.google.com/spreadsheets/d/1QfUMFhFyiDqfvJU24Fav5s71LYY_LKGA/edit?gid=2000835468#gid=2000835468)

[Passwords](https://docs.google.com/document/d/1wjmwMDLJtMoMqJArgHfmQad8MMVdXeqb0SIperU1IbA/edit?tab=t.0#heading=h.m87nwp9nkyur)

# Configuring rw01

`passwd` (changing the password)

`sudo adduser ina` (create new user)

`sudo usermod -aG sudo ina`

`su ina`

`sudo hostnamectl set-hostname rw01-ina`

`nmtui`

edit connection
switch from automatic to manual for IP config

![{DFF34C83-4595-44A0-8FA6-3099E8731F80}](https://github.com/user-attachments/assets/1ff361e6-def0-4ade-9c4a-67cf796f260e)

activate a connection and close

![{566E2154-9120-4189-8543-C1F32E4C239C}](https://github.com/user-attachments/assets/abafc3a9-c97a-4c82-a69d-5b710da7bbf9)

`ip a`


### Deliverable 1

![{3D72A260-E698-4A11-A863-881796632F62}](https://github.com/user-attachments/assets/4e6439b6-2a68-43b0-be93-fa80f9dad7bf)

# configure FW01

add and edit vm Hardware Network addapters

![{E0299857-C52C-4DD6-A142-929D5F2D52E3}](https://github.com/user-attachments/assets/6f74e3a8-b412-4610-8785-fc8b6f0e6ebe)

`configure `
`set system host-name fw1-ina`
`commit`
`save`
`exit`

`configure `
`set interfaces ethernet eth2 description ina-LAN`
`commit`
`save`
`exit`

![{2B23DD4C-5E89-4C00-A864-344BB0203E26}](https://github.com/user-attachments/assets/b924d19f-5042-439e-a27e-c19cc5e0e243)

`show interfaces` (good for checking work)


![{1F129378-33A3-4360-86CC-C44F61BD2C13}](https://github.com/user-attachments/assets/9fab2d78-d043-4d18-9fd8-57230f17b676)

![{27F81DF1-5A88-4155-9060-336A6EB89103}](https://github.com/user-attachments/assets/b11f08e1-919a-49e3-a192-80b21d66e077)

### Gateway and DNS on FW1-ina

![{4CCF0F91-4C2D-45B3-B0AB-6F3B8CCBD61D}](https://github.com/user-attachments/assets/a5c1c547-c35f-48c6-9e95-85957a09994a)

### Deliverable 2

ping google

![{8F6F3C04-E596-4881-BD81-5FA41E4C9611}](https://github.com/user-attachments/assets/0811095b-17a6-43e9-a488-9b41e5c1d6f9)

# Configuring web01

change network addapter to the DMZ

`useradd ina`

`usermod -aG wheel ina`

![{BADF3DB8-302B-4E37-918E-5E7058F5E2E1}](https://github.com/user-attachments/assets/b726bd4d-c896-4959-9c54-92f33183a968)

`passwd root` (to change passwords for root and Ina)

`nmtui`

![{B0BE77AB-03B0-49E7-9AF9-68A28F5386C6}](https://github.com/user-attachments/assets/9ca193f2-bb84-4954-9b9c-769d93d03925)

# Configuring fw01 for NAT and DNS Forwarding on fw01

![{A2DEEB2D-E0B4-4EE6-B031-4A850C4E1C90}](https://github.com/user-attachments/assets/56dbc8c8-b0ea-41b4-813f-28db2f4b4ddb)

### Deliverable 3

![{1BB810BC-E4F4-440F-8FD2-8D9EA112E133}](https://github.com/user-attachments/assets/df152493-f5c3-4cc5-99bb-7d09755357bc)

# Configuring fw01 for DNS forwarding

![{543A171A-EA3F-43F5-8F04-741473F0ECDD}](https://github.com/user-attachments/assets/de664240-9d09-4cfb-8f49-820e899a20ab)

### Deliverable 4

successful ping to google.com from web01, and make sure your hostname is correct as well

![{B56217F1-F0E5-498C-B82B-2368940E4E28}](https://github.com/user-attachments/assets/384af6f9-6a7a-46f2-b83d-57c0e603cd0a)

# Configuring log01

switch from WAN to DMZ before turning on

`nmtui`

change hostname to log01-ina

edit connection, manual ip config

![{1097E78B-E432-4C34-83BE-6FCB3622C0E1}](https://github.com/user-attachments/assets/c2c9b373-4f62-4e64-bdca-3d2945eec563)

`passwd` (changing the password)

`sudo adduser ina` (create new user)

`sudo usermod -aG wheel ina`

`su ina`

### Deliverable 5

![{DF29962B-1DD7-49F9-8A3A-48C4F51AED48}](https://github.com/user-attachments/assets/e6725556-ff77-443f-8919-30b39226e195)


# Configuring httpd on web01

`sudo yum install httpd`

`sudo systemctl enable httpd`

`sudo systemctl start httpd`

# Configuring firewall on web01 https://gist.github.com/cruepprich/821e60852bee6acb630fe0dbda64653e

![{B9640289-9737-44C5-8250-30A9683F1C36}](https://github.com/user-attachments/assets/6eb81376-7e1f-47f1-9c2a-656e2ee0d0f7)

# Testing httpd on web01 from rw01

edit connections
![{582D9C2C-FD70-41C8-9FED-34FEB8942E64}](https://github.com/user-attachments/assets/13f0920a-1a49-4210-b2a2-4c4af0ca1957)

switched netmask to 24

![{12C4E4B4-98AC-4CAD-80A0-C2B66844F54E}](https://github.com/user-attachments/assets/8b93ee92-e284-45f9-a37d-7e34f5d0ba12)

routes

![{E05C6DF3-4DF5-4187-8049-64E0C4FC4CCE}](https://github.com/user-attachments/assets/da8d52bb-2469-4ff9-aa9e-53e096beb95b)

`systemctl restart NetworkManager`

netplan define a route for ethernet

Open terminal on rw01 create a static route

`sudo ip route add 172.16.50.0/29 via 10.0.17.133`

![{26EE9B6C-F103-4AB2-9121-423A969BA85B}](https://github.com/user-attachments/assets/8f8bb114-3bb8-4bcc-8ada-9e97af332af3)

### Deliverable 6:  Submit a screenshot showing rw01 successfully browsing the test page on your httpd server.

![{C16B481F-23A7-4384-9E30-4E3A26CA92B2}](https://github.com/user-attachments/assets/583496da-3257-4630-a405-6c4ee0850b00)

### Configuring rsyslog services on log01

`systemctl status rsyslog` check that it is up and running

`sudo firewall-cmd --list-all`

![{32C4A3B9-F24D-424A-9B8B-04D14635113E}](https://github.com/user-attachments/assets/de4c624c-0ff6-4d84-bf8d-9f66d5e63c53)

`nano /etc/rsyslog.conf` ctr X (yes save)

![{D70B8094-A7D3-4E0C-9D6A-B092AAEBE7ED}](https://github.com/user-attachments/assets/0d7d1b1a-0aed-4c45-ab66-b28b92acf3da)

`systemctl restart rsyslog`

![{DADB9BFD-1468-4543-BE67-03E428029DF4}](https://github.com/user-attachments/assets/0470f3fe-05a9-48fb-8076-8a14a8fe4054)

### Configuring rsyslog client on web01

`systemctl status rsyslog`

`sudo yum install rsyslog`

`sudo nano /etc/rsyslog.d/sec350.conf`

![{BC623CDF-4800-4421-B798-A7FA7E563F76}](https://github.com/user-attachments/assets/6400066e-ad23-4168-8f0f-46f260195558)

`ctrl X` `y`

`systemctl restart rsyslog`

#### Trouble shooting (DO ON LOG and WEB) (run log do not stop it and then send the message)

verify tcp udp http https on log web and firewall then reboot

`sudo firewall-cmd --zone=public --list-ports`

none showed up. add tcp

`sudo firewall-cmd --zone=public --add-port=443/tcp --permanent`
`sudo firewall-cmd --zone=public --add-port=80/tcp --permanent`
`sudo firewall-cmd --zone=public --add-port=514/udp --permanent`

![{570F5F2E-D56A-4D4A-93AF-CE97AE44F64E}](https://github.com/user-attachments/assets/8b515dbf-bd9e-403f-8b71-64dbe0b468a8)

`systemctl restart firewalld`

`systemctl status firewalld`
(added port 433 should be 443)

on firewall 
![{923BB071-BC0E-4954-909B-A35F86A15473}](https://github.com/user-attachments/assets/ddf085dd-f18b-46e0-8366-fe1799c727e8)

### Deliverable 7:  Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01.  It should look like the last line:

![{9E917ADA-8D25-4BF6-8E9C-68056943DE08}](https://github.com/user-attachments/assets/63691fd7-b3d3-4e67-aa05-f52854fce987)


### rw01->SSH->web01->SSH->log01

From rw01, use a SSH session to login to web01, from that SSH session login to log01.
Deliverable 8:  Provide a screenshot that shows this layered ssh session.  It should look similar to this:

![{75002FF2-1469-4376-8E03-16770DBB43CA}](https://github.com/user-attachments/assets/13bc66c7-fd79-4338-9a6c-519d6c1f0ee4)


# NOTES

https://www.youtube.com/watch?v=JxH-qxOjzS0



