sudo systemctl status firewalld       # Firewall service
sudo systemctl status rsyslog         # Logging service
sudo systemctl status crond           # Task scheduler



sudo firewall-cmd --list-all

sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload
