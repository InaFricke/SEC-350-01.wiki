`sudo nano /etc/rsyslog.conf`

`ctrl o` `ctrl x`
comment out this line

<img width="577" alt="image" src="https://github.com/user-attachments/assets/96f5f035-d1e0-47ec-b6cc-44e584f70d7f" />

 By default, rsyslog does not use high precision timestamps.  Make sure to restart rsyslog on rw01

`systemctl restart rsyslog.service `
systemctl status rsyslog.service 

![image](https://github.com/user-attachments/assets/0285ee90-5ddf-4378-8b57-8fd1609ab545)

`logger -t test whattimeisit2`

`sudo cat /var/log/syslog | grep whattimeisit`

### Deliverable 1

![image](https://github.com/user-attachments/assets/7263b6ab-2752-46a1-bcb8-9502398fa092)

## Apply change to web01 and log01



