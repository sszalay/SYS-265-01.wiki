**configure fw01's snmp service**
* on wks01 acces fw01 from the browser
* sign in with admin/pfsense
* follow this config image:
<img width="481" alt="Screenshot 2025-01-28 at 11 56 50 AM" src="https://github.com/user-attachments/assets/bdd88b60-8140-4815-a8da-dcc4f280e19f" />
* after configuring snmp on the browser there is a restart snmp service button press that

**configuring nmon01**
* on nmon01
* run nmtui
* IP --> 10.0.5.11/24
* GW --> 10.0.5.2
* DNS --> 10.0.5.2
* Domain --> scott.local
* hostname --> nmon01-scott
* add a sudo user the same as always
* and disable root SSH
* to do this go to this file
* /etc/ssh/sshd_config
* go into this file and replace the yes after this line to a no
![rootssh](https://github.com/user-attachments/assets/a13f8809-2f86-4ab6-ac16-0367ff94effd)
