![image](https://github.com/user-attachments/assets/98954d60-07f1-4a27-843d-802657800ec5)
config:
  dynamic:
    authc:
      internal_auth:
        order: 0
        description: "HTTP basic authentication using the internal user database"
        http_enabled: true
        transport_enabled: true
        http_authenticator:
          type: basic
          challenge: false
        authentication_backend:
          type: internal 

      ldap_auth:
        order: 1
        description: "Active Directory Login"
        http_enabled: true
        transport_enabled: true
        http_authenticator:
          type: basic
          challenge: true
        authentication_backend:
          type: ldap
          config:
            enable_ssl: true
            enable_start_tls: false
            enable_ssl_client_auth: false
            verify_hostnames: true
            hosts:
              - "10.100.0.10:636"
            bind_dn: "CN=hamed,CN=Users,DC=Hamed,DC=local"
            password: "XXXXXXXXXXXXXX"
            userbase: "DC=Hamed,DC=local"
            usersearch: "(sAMAccountName={0})"
            username_attribute: "cn"


## RUN THIS

cd /opt/opensearch
bash plugins/opensearch-security/tools/securityadmin.sh \
  -cd config/opensearch-security/ \
  -cacert config/certs/cacert.pem \
  -cert config/certs/admin.crt \
  -key config/certs/admin-key.pem \
  -icl -nhnv

![image](https://github.com/user-attachments/assets/7fb9ecd7-24fa-40cc-be48-ad590b1c3073)

![image](https://github.com/user-attachments/assets/978d0691-0203-48e0-a5ed-e4ac902e0bb7)

