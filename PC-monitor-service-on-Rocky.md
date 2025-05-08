## Install 
sudo dnf install java-11-openjdk-devel wget unzip -y
#
sudo dnf install tar -y
#
sudo dnf install openldap-clients -y

## firewall
![image](https://github.com/user-attachments/assets/4e7452b5-ac76-4307-a64c-a396e470e5fb)


## adduser 
sudo useradd -m -s /bin/bash opensearch

## Download & Extract OpenSearch
cd /opt
sudo wget https://artifacts.opensearch.org/releases/bundle/opensearch/2.13.0/opensearch-2.13.0-linux-x64.tar.gz
sudo tar -xzf opensearch-2.13.0-linux-x64.tar.gz
sudo mv opensearch-2.13.0 opensearch
sudo chown -R opensearch:opensearch /opt/opensearch

## this to the opensearch.yml
sudo nano /opt/opensearch/config/opensearch.yml
cluster.name: opensearch-cluster
node.name: node-1
network.host: 0.0.0.0
discovery.seed_hosts: ["127.0.0.1"]
cluster.initial_master_nodes: ["node-1"]

plugins.security.disabled: false

# create a system service
sudo nano /etc/systemd/system/opensearch.service

[Unit]
Description=OpenSearch
After=network.target

[Service]
Type=simple
User=opensearch
Group=opensearch
ExecStart=/opt/opensearch/bin/opensearch
Restart=on-failure
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target

# enable the servcie 

sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable --now opensearch


## Install dashboardss
cd /opt
sudo wget https://artifacts.opensearch.org/releases/bundle/opensearch-dashboards/2.13.0/opensearch-dashboards-2.13.0-linux-x64.tar.gz
sudo tar -xzf opensearch-dashboards-2.13.0-linux-x64.tar.gz
sudo mv opensearch-dashboards-2.13.0 opensearch-dashboards
sudo chown -R opensearch:opensearch /opt/opensearch-dashboards

## Edit file
sudo nano /opt/opensearch-dashboards/config/opensearch_dashboards.yml
#
opensearch.hosts: [https://10.100.0.25:9200]
#
opensearch.ssl.verificationMode: none

#
opensearch.username: kibanaserver
opensearch.password: kibanaserver
#
opensearch.requestHeadersWhitelist: [authorization, securitytenant]
##

opensearch_security.multitenancy.enabled: true
#
opensearch_security.multitenancy.tenants.preferred: [Private, Global]
#
opensearch_security.readonly_mode.roles: [kibana_read_only]

#Use this setting if you are running opensearch-dashboards without https
opensearch_security.cookie.secure: false



server.host: "0.0.0.0"



![image](https://github.com/user-attachments/assets/365b5442-1d33-4482-b2dd-1700094c8b74)

![image](https://github.com/user-attachments/assets/b069fc70-7800-40f3-b07d-b50118b41b68)

#
✅ 2. Check memory (OpenSearch needs 1–2 GB minimum)

sudo sysctl -w vm.max_map_count=262144
#
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p


## Go here for step 2
https://github.com/souderton89/Home-Lab/wiki/SSL-OpenSearch-monitor

