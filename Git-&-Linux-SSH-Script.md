### **part 1: git**
* clone your repo with this command
* git clone https://github.com/sszalay/SYS-265-01
* add a folder and use cp to copy config files into it
* add, commit, push
* git add .
* git config user.email "EMAIL HERE"
* git config user.name "GITHUB USERNAME HERE"
* git commit -m "MESSAGE HERE"
* git push
* if entering your password doesn't work generate a personal token for github and copy paste that instead
* once pushed, you can always recover files deleted locally by doing a git checkout. 
*on mgmt01 download git 64-bit online
* execute git-bash then clone the repo again
* add another folder and readme file
* you can use git pull to pull down the changes made on github
### **part 2: hardening ssh**
* install git
* yum install git
* commands for this part:
* mkdir -p linux/ {public-keys,centos7}
* inside linux run:
* vi centos7/secure.ssh.sh
* chmod +x centos7/secure.ssh.sh
* git push
* inside the public keys folder run:
* ssh-keygen -t rsa -C "sys265"
* cp ~/.ssh/id_rsa.pub .
* add, commit, push


