# Lab 5.1 Wazuh WAF

WAN-to-DMZ

![{38398907-A074-4D1B-B3E4-C3EFC21776D3}](https://github.com/user-attachments/assets/52a7644a-d743-4d5a-847a-774cfcd41a7c)

DMZ-to-WAN

```sh
set firewall name DMZ-to-WAN rule 999 action accept

set firewall name DMZ-to-WAN rule 999 description "Temp rule for software updates"

set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
```

### Adding mod_security, the core rule set and php to web01

On web01

1. `sudo -i`

2. `sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`

3. Complete!

On FW01 

`set firewall name DMZ-to-WAN rule 999 disable`

#### Deliverable 1.  Restart httpd on web01.  Provide two screenshots similar to the ones below that shows that the security2_module is loaded.

1. `systemctl restart httpd`

2. `systemctl status httpd`

3. 
![{6A02EFF2-5889-4C34-88DB-483660E576F8}](https://github.com/user-attachments/assets/f732791a-0dd8-4551-9544-962762eb433c)

4. `cd /var/log/httpd`

5. `cat error_log | grep ModSecurity`

![{6EC8D11D-BE5B-4692-B94C-1E5CCFFB932A}](https://github.com/user-attachments/assets/4bdaf8c1-2225-4a58-b665-2f889883eb85)

### Testing Mod security

On RW01

1. 
```sh
sudo apt upgrade
sudo apt update
sudo apt install curl -y
```
2. On web01 `vi /var/www/html/index.html`

![{E1B0E02D-F2EE-4E32-9ECD-AA550FD3AABF}](https://github.com/user-attachments/assets/e26ca186-ff53-42d0-bee1-68555854e36d)

3. On web01 `vi /var/www/html/index.php`

![image](https://github.com/user-attachments/assets/f75c5d3f-5137-453d-ac27-95b48bb90683)

4. `cd /var/www/html`

5. `mv index.html index `

6. `rm /etc/httpd/conf.d/welcome.conf`

7. `systemctl restart httpd`

Deliverable 2.  Provide a screenshot showing that you can get to web01 from rw01.  Make sure you show your are on rw01 (hostname).  Depending on the default rules, modsecurity may not allow you to browse by IP.  If this happens, figure out how to allow IP's in urls.

![image](https://github.com/user-attachments/assets/c759fd68-f1b8-4349-baf4-d20a7c0c2fa0)

Something broke, I reset all my vms and tried again the `sudo systemctl restart NetworkManager` fixed my DNS issues. rw01 could not ping google.com

Deliverable 3.  Use the php webshell to execute a command like ifconfig, hostname or whoami.  Provide a screenshot showing remote code execution like the one below.  You may need to be explicit about the path of the program you wish to run

1. On rw01 enter `/sbin/ifconfig ` and press the execute button

![image](https://github.com/user-attachments/assets/e2582151-091d-4de4-b53f-7b125368174a)

Deliverable 4. provide a screenshot that shows what happens when you attempt to run the following command within your webshell.

1. On rw01 enter ` cat /etc/passwd`


Deliverable 5.  Find the error or warning associated with Deliverable 4 in the apache error_log.  Provide a screenshot.

1. On web01 enter `cd /etc/httpd/logs` then `cat error_log | grep ModSecurity`

<img width="551" alt="image" src="https://github.com/user-attachments/assets/4e50b5fe-c722-4a27-b5f4-36e10f8cf4b4" />


Deliverable 6.  Find the same alert in wazuh, provide a screenshot similar to the one below.  You will see two types of events. 404 events directly from the apache logs but you should see some modsecurity events as well.







