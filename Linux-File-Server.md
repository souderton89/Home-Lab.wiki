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

![image](https://github.com/user-attachments/assets/1bd4af3b-bde4-4adc-bca5-bcf99819702f)


**commands add user to the samba **
sudo smbpasswd -a your_user


**enables samba **
sudo systemctl enable --now smb nmb



**opens firewall** 
sudo firewall-cmd --add-service=samba --permanent
sudo firewall-cmd --reload

install mount
sudo dnf install cifs-utils -y

**make directory**
sudo mkdir /mnt/windows_share

**link ** in ### nano /etc/fstab### 
//windows_server_ip/share_name /mnt/windows_share cifs username=your_windows_user,password=your_password 0 0



**creating sync script**
nano /usr/local/bin/sync_windows_to_rocky.sh

![image](https://github.com/user-attachments/assets/23d24fae-7c02-4b9b-8ea2-d8ecc42fdbf6)

**changing permissions**
sudo chmod +x /usr/local/bin/sync_windows_to_rocky.sh


**remove the # on** chmod +x /etc/rc.d/rc.local
sudo nano /etc/rc.d/rc.local




![image](https://github.com/user-attachments/assets/6339fa4c-3250-4c2d-a481-d5ed09d14b6d)



