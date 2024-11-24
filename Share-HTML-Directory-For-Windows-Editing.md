Try 
dnf install samba


[www_html]
path = /var/www/html
browseable = yes
read only = no
valid users = Hamed                   Or remove current line and add guest = yes









**Network access **

sudo setsebool -P samba_export_all_rw 1

sudo chcon -t samba_share_t /var/www/html

sudo chcon -R -t samba_share_t /var/www/html

sudo semanage fcontext -a -t samba_share_t "/var/www/html(/.*)?"

sudo restorecon -R /var/www/html


**Makes it permanent**
sudo setenforce 1        

