sudo dnf install -y curl git


curl -sSL https://install.pi-hole.net -o install.sh

chmod +x install.sh

sudo ./install.sh



**Bypass Both OS and SELinux Checks**

sudo nano /etc/selinux/config

**NOT COMMAND**
Change
SELINUX=enforcing

to SELINUX=permissive

and reboot
