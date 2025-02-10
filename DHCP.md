### **DHCP**
* go onto mgmt01
* click ad01 and click add roles and features
* click through the wizard and add DHCP then wait for install then close window
* restart ad01
* back on mgmt01 in server manager there should be a DHCP tab on the side click that
* there should be a yellow error message at the top click on the more at the end
* then click on where is says complete DHCP configuration
* click next and commit then close
* then in the top left corner of server manager click on tools and then on DHCP
* ad ad01 as the sever then in the drop down click and right click on IPv4
* click new scope then go through the wizard 
* naming the scope
* and giving it and address range
* for this lab it was .150 --> .175
* for router add the gw address --> 10.0.5.2
* click next until you get to the finish
* then on wks01 go to IPv4 configuration and get rid of the static ip and check dynamic ip
* then restart wks01
* run a ipconfig /all and if DHCP is enabled and you can ping google it worked