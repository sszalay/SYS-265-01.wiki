**fw01**
* network adapter 1 --> WAN
* network adapter 2 --> LAN
Now on the fw01 command line:
* select option 2 to set up the IP's
* pick WAN
* enter the WAN IPv4 --> 10.0.17.120 
* subnet bit count --> 24
* upstream gateway address --> 10.0.17.2
* no IPv6
* select option 2 to set up the other IP
* pick LAN
* LAN address --> 10.0.5.2
* subnet bit count --> 24
* no IPv6

**wks01**
* goto change network adapter settings
* then goto properties
* the goto IPv4 properties
* IPv4 --> 10.0.5.100
* netmask --> 255.255.255.0
* DNS --> 10.0.5.2
* set hostname to --> wks01-scott
* goto https://10.0.5.2
* login is admin/pfsense
* hostname --> fw01-scott
* domain --> scott.local
* Primary DNS Server --> 8.8.8.8
* Uncheck block RFC1918 (Step4)

**ad01**
* make sure ad01 is connected to LAN
* use to sconfig to configure the following:
* in network settings:
* IP --> 10.0.5.5
* Netmask --> 255.255.255.0
* Gateway --> 10.0.5.2
* Preferred DNS --> 10.0.5.2
* Computer Name --> ad01-scott
* Manual Windows Update
* reboot
* invoke powershell
* install AD server Core with is command:
* Install-WindowsFeature AD-Domain-Services -IncludeManagementTools 
* then install forest with this command:
* Install-ADDSForest -DomainName scott.local

**mgmt01**
* using sconfig make sure Windows Update is Manual
* IP --> 10.0.5.10
* netmask 255.255.255.0
* gateway --> 10.0.5.2
* DNS --> 10.0.5.5
* hostname --> mgmt01-scott
* join it to the domain with these credentials:
* User: --> Administrator@scott
* Password: --> password of admin on ad01 (Admin1)
* reboot
* login to the domain using the same credentials
* using Server Manager install in features:
* Remote Server Administration Tools
* Role Administration Tools
* AD DS and AD LDS Tools
* DHCP Server Tools
* DNS Server Tools
* File Service Tools
* then add ad01-scott to Server Manager
* right-click on ad01-scott in Sever Manager
* and click on Active Directory Users and Computers
* make two new users
* scott.szalay (domain named user)
* scott-szalay-adm (domain named admin)
* make sure to add the domain named admin to the Domain Admins group
* open up DNS
* create a new zone in Reverse Lookup Zones
* then make PTR records for ad01, mgmt01, and wks01
* double check that there are A, and PTR records for all of these machines
* you also may need to close and reopen DNS for the changes to show up
* logout and sign in with the -adm account

**wks01 again**
* go back on wks01 and join them to the domain
* use the same method as the mgmt01 computer



