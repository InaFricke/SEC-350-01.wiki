## Firewall Config
show configuration commands | grep -v "syslogglobal"\|:ntp\|:login\|:console\|:config\|:hw-id\|:loopback\|:contrack
#### fw01
```sh

```


#### mgmt-fw
```sh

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
