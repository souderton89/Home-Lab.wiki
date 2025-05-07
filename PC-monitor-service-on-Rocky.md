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


