dnf install samba











**Network access **

sudo setsebool -P samba_export_all_rw 1

sudo chcon -t samba_share_t /var/www/html

sudo chcon -R -t samba_share_t /var/www/html

sudo semanage fcontext -a -t samba_share_t "/var/www/html(/.*)?"

sudo restorecon -R /var/www/html

sudo setenforce 1         **Makes it permanent**

