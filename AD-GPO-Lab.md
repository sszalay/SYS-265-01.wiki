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

#### *On Group Policy Management*

Go here:

```
Forest: scott.local > Domains > scott.local > Software Deploy 
```

* Right click it and click `Create a GPO in this domain and link it here`
* Called it Deploy SW
* Right click then select edit

Go here:

```
Computer Configuration > Policies > Software Settings > Software Installation
```

* Make a new package and link it to the PuTTY install

#### *On wks01*

The first time I tried to run `gpupdate /force` I got an error that said it could not connect
to the domain controller. This was because I didn't log into wks01 with my domain admin account.

Then I tried to log in to wks01 with my domain admin but go an error about the user and trust issues.

I went back on with my local account and noticed the network said `scott.local 2 (Unauthenticated)`.

So I disconnected from the domain rebooted. Reconnected rebooted. Then logged in with domain admin.

Finally, `gpupdate /force` worked.

Here is the command I used to find the event log:

```
Get-WinEvent -LogName System | Where-Object {$_.Message -like "*The install of application PuTTY release 0.83*"} | Sort-Object TimeCreated -Descending | Select-Object -First 1
```