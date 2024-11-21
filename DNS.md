**steps to share FS01-username**

Add Hamed-adm to sales share file.
Blog01-Hamed run sudo -i
dnf install cifs-utils
mkdir windows_share 
nano /etc/fstab 
//fs01-hamed/sales /root/windows_share cifs username=hamed-adm,password=XXXX,uid=1000,gid=1000
![image](https://github.com/user-attachments/assets/4ae5c31c-2d6d-49cd-8cf9-23ec5dad964e)

**mount -a**

systemctl daemon-reload

**Exports Dns Zones**


dnscmd /ZoneExport Hamed.local Hamed.local.dns.new

dnscmd /ZoneExport 5.0.10.in-addr.arpa 5.0.10.in-addr.arpa.dns

files are located in 

![image](https://github.com/user-attachments/assets/5bd946af-6e75-4755-92a2-6237dee34c73)

move both files to: FS01-Hamed

**On blog01-hamed**
sudo dnf install bind bind-utils

cp Hamed.local Hamed.local.dns.new /var/named/
cp 5.0.10.in-addr.arpa 5.0.10.in-addr.arpa.dns /var/named/ 



**nano /etc/named.conf**


options {
    listen-on port 53 { 127.0.0.1; 10.0.5.22; };
![image](https://github.com/user-attachments/assets/c3cdc871-c129-43d2-ac9a-7410a01e8698)

**Comment out IPV6 (#)**

**query any**
![image](https://github.com/user-attachments/assets/8221a5cf-1fbd-4525-80a5-5d4ae476f539)


zone "Hamed.local" {
    type master;
    file "/var/named/Hamed.local.dns.new";  # Adjust path if different
};
 

zone "5.0.10.in-addr.arpa" {
    type master;
    file "/var/named/5.0.10.in-addr.arpa.dns";  # Adjust path if different
};



sudo chown named:named /var/named/Hamed.local.dns.new
sudo chown named:named /var/named/5.0.10.in-addr.arpa.dns
sudo chmod 640 /var/named/Hamed.local.dns.new
sudo chmod 640 /var/named/5.0.10.in-addr.arpa.dns

nano /var/named/Hamed.local.dns.new **add** $TTL 3600 ; 1 hour
![image](https://github.com/user-attachments/assets/26ae7527-60a6-4a8f-b8f0-358ea2071748)


![image](https://github.com/user-attachments/assets/1ac199b5-f43a-4f92-b990-ebb1441d5ba0)



Open Server Manager on your Windows Domain Controller.

Navigate to Tools → DNS to open the DNS Manager.

Modify the Forwarders:

In DNS Manager, right-click on the DNS server (e.g., DC-01) and select Properties.
Go to the Forwarders tab.
Click Edit and add the IP address of your Linux DNS server.
Click OK to save the settings.
Modify the Preferred DNS Server:

Open Control Panel → Network and Sharing Center → Change Adapter Settings.
Right-click on the network adapter and select Properties.
Select Internet Protocol Version 4 (TCP/IPv4) → Properties.
Change the Preferred DNS server to the IP of your Linux DNS server.


**Run on AD**
nslookup
> server 10.0.5.22
> set type=SRV
> _ldap._tcp.hamed.local


uncheck IPV6!!!

![image](https://github.com/user-attachments/assets/9904dd7f-d348-4f65-818b-8a0995c7bc73)

![image](https://github.com/user-attachments/assets/5525a3aa-dcf1-4bd8-b998-90f131eaa91e)

![image](https://github.com/user-attachments/assets/7f78307c-b6d5-433b-9d17-ad611c38cde4)

![image](https://github.com/user-attachments/assets/e914efa2-f84b-40ef-ada8-76b7b559a5f0)

![image](https://github.com/user-attachments/assets/80bd36d5-9f92-4b25-a3c3-8f420d30d65f)

![image](https://github.com/user-attachments/assets/036705b7-c099-44e9-b229-9e8c73f174f2)

**Make sure named is enabled**
sudo systemctl enable named

