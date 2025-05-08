**Full Step-by-Step Guide: Secure OpenSearch with TLS and Login Support**

This guide replicates everything completed during this session: enabling OpenSearch Security with custom TLS certificates, allowing user logins via OpenSearch Dashboards.

---

## ✅ Prerequisites

1. A working Certificate Authority (CA)
2. TLS certificates already issued:

   * `node.crt`, `node-key.pem` (used by OpenSearch)
   * `admin.crt`, `admin-key.pem` (used to run securityadmin tool)
   * `cacert.pem` (your CA certificate)
3. OpenSearch and OpenSearch Dashboards installed

---

## ✅ Folder Setup

```bash
sudo mkdir -p /opt/opensearch/config/certs
sudo cp admin.crt admin-key.pem node.crt node-key.pem cacert.pem /opt/opensearch/config/certs
sudo chown -R opensearch:opensearch /opt/opensearch/config/certs
```

Also:

```bash
sudo mkdir -p /opt/opensearch-dashboards/config/certs
sudo cp cacert.pem /opt/opensearch-dashboards/config/certs
```

---

## ✅ Configure OpenSearch (`/opt/opensearch/config/opensearch.yml`)

Ensure the following is set:

```yaml
cluster.name: opensearch-cluster
node.name: node-1
network.host: 0.0.0.0
http.port: 9200

plugins.security.disabled: false

# Enable HTTPS
plugins.security.ssl.http.enabled: true
plugins.security.ssl.http.pemcert_filepath: certs/node.crt
plugins.security.ssl.http.pemkey_filepath: certs/node-key.pem
plugins.security.ssl.http.pemtrustedcas_filepath: certs/cacert.pem

# Enable transport encryption
plugins.security.ssl.transport.enabled: true
plugins.security.ssl.transport.pemcert_filepath: certs/node.crt
plugins.security.ssl.transport.pemkey_filepath: certs/node-key.pem
plugins.security.ssl.transport.pemtrustedcas_filepath: certs/cacert.pem
plugins.security.ssl.transport.enforce_hostname_verification: false

# Allow securityadmin to run
plugins.security.authcz.admin_dn:
  - "CN=admin"
```

---

## ✅ Restart OpenSearch

```bash
sudo systemctl restart opensearch
```

Verify it's listening:

```bash
ss -tulpn | grep 9200
curl -k https://localhost:9200
```

---

## ✅ Run `securityadmin.sh`

```bash
cd /opt/opensearch
sudo bash plugins/opensearch-security/tools/securityadmin.sh \
  -cd config/opensearch-security/ \
  -cacert config/certs/cacert.pem \
  -cert config/certs/admin.crt \
  -key config/certs/admin-key.pem \
  -icl -nhnv
```

Output should say: `Configuration updated`

---

## ✅ Configure OpenSearch Dashboards (`/opt/opensearch-dashboards/config/opensearch_dashboards.yml`)

```yaml
server.host: "0.0.0.0"

opensearch.hosts: ["https://<your-ip>:9200"]
opensearch.ssl.verificationMode: full
opensearch.ssl.certificateAuthorities: ["/opt/opensearch-dashboards/config/certs/cacert.pem"]

opensearch.username: admin
opensearch.password: admin
```

---

## ✅ Restart Dashboards

```bash
sudo systemctl restart opensearch-dashboards
```

---

## ✅ Log In

Visit: `https://<your-ip>:5601`

* Username: `admin`
* Password: `admin`
* Choose a tenant (e.g., `Global`, `Private`, or `admin_tenant`)

---

## ✅ Notes

* If OpenSearch refuses to start, check:

  * `journalctl -u opensearch -n 50`
  * Verify file permissions and YAML indentation
  * Bootstrap errors (e.g., `vm.max_map_count`) can be resolved with:

    ```bash
    sudo sysctl -w vm.max_map_count=262144
    echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
    sudo sysctl -p
    ```
* If `securityadmin.sh` says `CN=admin is not an admin`, make sure it's listed under `plugins.security.authcz.admin_dn`
* Cert pair mismatch can be tested:

  ```bash
  openssl x509 -noout -modulus -in node.crt | openssl md5
  openssl rsa -noout -modulus -in node-key.pem | openssl md5
  ```

  Both should return the same hash.

---

## ✅ Outcome

You now have OpenSearch securely exposed via HTTPS with login support, a working admin user, and Dashboards functioning over TLS.

This process is now fully replicable.
