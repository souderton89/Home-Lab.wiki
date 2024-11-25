Try 
dnf install samba


[www_html]
path = /var/www/html
browseable = yes
read only = no
valid users = Hamed                   Or remove current line and add guest = yes


## if need add Hamed to the group### 


### ### ### Very important ### ### ### 
 This gives apache root of all file create in Linux and Windows 

````sudo chmod g+s /var/www/html````



**Network access **

sudo setsebool -P samba_export_all_rw 1

sudo chcon -t samba_share_t /var/www/html

sudo chcon -R -t samba_share_t /var/www/html

sudo semanage fcontext -a -t samba_share_t "/var/www/html(/.*)?"

sudo restorecon -R /var/www/html


**Makes it permanent**
sudo setenforce 1        




**next steps add firewall and permission**


ls -ld /var/www/html

sudo chown -R Hamed:www-data /var/www/html         1. replace: www-data with name showned above    example: 
![image](https://github.com/user-attachments/assets/32c7a579-9995-4621-a169-72fed7c91c7e)


sudo chmod -R 775 /var/www/html

**if needed firewall**


`sudo firewall-cmd --add-service=samba --permanent`
`sudo firewall-cmd --reload`



![image](https://github.com/user-attachments/assets/1a787e2e-8327-4fb7-aaec-c627a9a7b953)
