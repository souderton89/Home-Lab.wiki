## Install 
sudo dnf install java-11-openjdk-devel wget unzip -y
sudo dnf install tar -y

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
server.host: "0.0.0.0"
opensearch.hosts: ["https://localhost:9200"]
opensearch.username: "admin"
opensearch.password: "admin"
opensearch.ssl.verificationMode: none


![image](https://github.com/user-attachments/assets/cbdfa366-e5aa-40e2-9008-6ebf62c973ca)

![image](https://github.com/user-attachments/assets/365b5442-1d33-4482-b2dd-1700094c8b74)

