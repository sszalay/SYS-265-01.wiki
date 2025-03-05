### **Creating an OU**

Creating an OU and adding Users and Computers to them is pretty simple.

#### *On mgmt01*

* Open *Server Manager*
* Click *Tools* and then *Active Directory Users and Computers*
* Click into your domain then you can right click and create a new OU
* Here I made one called *Test OU*

#### *In the Test OU*

* Right click and then add a user and a computer
* I added a basic user and wks01

#### *Ok, but now with Powershell*

Using powershell I ran these commands to create the new OU
move the user and computer in Test OU and then delete Test OU.

```
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=scott,DC=local"

Move-ADObject -Identity "CN=wks01-scott,OU=Test OU,DC=scott,DC=local" -TargetPath "OU=Software Deploy,DC=scott,DC=local"

Move-ADObject -Identity "CN=Scott Szalay,OU=Test OU,DC=scott,DC=local" -TargetPath "OU=Software Deploy,DC=scott,DC=local"

Get-ADOrganizationalUnit -identity "OU=Test OU,DC=scott,DC=local" | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false
```

### **Deploying Software via GPO**

Before I was able to create a Share with mgmt01 I had to install the *File Server and File Server Resource Manager* sharing feature.
Then I was able to add the mgmt01 machine as a share.

You also might have to run this powershell command to allow the share through the firewall.

```
netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
```

Then just click through the wizard to share the folder you want on mgmt01.


