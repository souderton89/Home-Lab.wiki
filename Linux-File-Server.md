with automate Link 

**command to install**
sudo dnf install samba samba-client -y

**command to edit file**
sudo nano /etc/samba/smb.conf

[shared]
path = /srv/samba/share
writable = yes
browsable = yes
guest ok = no
valid users = @sambashare

**Change permission**  **mkdir to what ever director example /root/WIN **  
sudo mkdir -p /srv/samba/share
sudo chown root:root /srv/samba/share
sudo chmod 2775 /srv/samba/share

