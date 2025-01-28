`sudo nano /etc/rsyslog.conf`

`ctrl o` `ctrl x`
comment out this line

<img width="577" alt="image" src="https://github.com/user-attachments/assets/96f5f035-d1e0-47ec-b6cc-44e584f70d7f" />

 By default, rsyslog does not use high precision timestamps.  Make sure to restart rsyslog on rw01

`systemctl restart rsyslog.service `
`systemctl status rsyslog.service `

![image](https://github.com/user-attachments/assets/0285ee90-5ddf-4378-8b57-8fd1609ab545)

`logger -t test whattimeisit2`

`sudo cat /var/log/syslog | grep whattimeisit`

### Deliverable 1

![image](https://github.com/user-attachments/assets/7263b6ab-2752-46a1-bcb8-9502398fa092)

## Apply change to web01 and log01

Log1

 `sudo nano /etc/rsyslog.conf`  


 `systemctl restart rsyslog.service ` or `sudo systemctl restart rsyslog`


`systemctl status rsyslog.service `
 
 `logger -t test time10nlog01` 

`sudo cat /var/log/syslog | grep time1`

Web1

![image](https://github.com/user-attachments/assets/b6919f0e-1746-46c2-b87f-68556a5db1c3)
![image](https://github.com/user-attachments/assets/bbc3dd97-8e4a-4ce5-9f2e-666104b4690b)

# time settings for various operating system logs, you can start with ubuntu and rocky linux.  How do you enhance the logs so that time stamp information is captured? Provide a link.






