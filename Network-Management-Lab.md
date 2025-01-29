**configure fw01's snmp service**
* on wks01 acces fw01 from the browser
* sign in with admin/pfsense
* follow this config image:
<img width="481" alt="Screenshot 2025-01-28 at 11 56 50 AM" src="https://github.com/user-attachments/assets/bdd88b60-8140-4815-a8da-dcc4f280e19f" />

* after configuring snmp on the browser there is a restart snmp service button press that

**configuring nmon01**
* BEFORE GOING ON NMON01 CABLE IT SO IT IS CONNECTED TO LAN!!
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

* next go onto mgmt01-scott
* open DNS manager
* add an A record for nmon01-scott and make sure to make a PTR record as well
* after this sshing to nmon01-scott from mgmt01-scott should work

**install snmpd on web01**
* setup web01 the same way that you setup nmon01-scott
* DON'T FORGET TO CABLE THE MACHINE TO LAN
* AND CREATE A AND PTR RECORDS
* after it is setup run this command
* sudo yum install net-snmp-utils net-snmp
* after goto this folder:
* /etc/snmp and create a copy of snmpd.conf with this command:
* sudo cp snmpd.conf snmpd_copy.conf
* after open the original select all text and delete then add these lines:
<img width="489" alt="Screenshot 2025-01-28 at 12 09 31 PM" src="https://github.com/user-attachments/assets/3276fe58-dfdf-4015-91c3-72431cd8ab88" />

* enable and start the service with these commands:
* systemctl enable snmpd
* systemctl start snmpd
* then add the snmp service to the firewall with these commands:
* firewall-cmd --permanent --add-service=snmp
* firewall-cmd --reload
* then run this command to make sure it is running:
* systemctl status snmpd

**Install snmp service on ad01 & Install snmp tools on mgmt01**
* on server manager right click on ad01
* click add roles and features
* go to the features section and select SNMP
* do the same form the mgmt01 server

**enable remote management on ad01**
* right click the ad01 server
* and click on computer management
* YOU WILL get an error
* in order to get around this error run this POWERSHELL command on the ad01 server:
* Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
* try to use computer management again it should work
* goto services and click on SNMP
* right click goto properties and switch to the security tab
* add SYS265 as a community string 
* and limit the queries to nmon01-scott
