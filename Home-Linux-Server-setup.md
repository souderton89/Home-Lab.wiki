sudo systemctl status firewalld       # Firewall service
sudo systemctl status rsyslog         # Logging service
sudo systemctl status crond           # Task scheduler



sudo firewall-cmd --list-all

sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload

sudo nano /etc/ssh/sshd_config

PermitRootLogin no

sudo systemctl restart sshd

sudo systemctl enable fail2ban
sudo systemctl start fail2ban

systemctl list-unit-files | grep enabled


sudo systemctl enable dnf-automatic.timer
sudo systemctl start dnf-automatic.timer

sudo logrotate -f /etc/logrotate.conf

htop












