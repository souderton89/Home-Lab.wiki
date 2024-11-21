to check for ip on rocky OS IFconfig 
to go in the connection ****NMTUI ** will take you to connection use tab to navigate. set IP V4 to Manuel and show net mask is CIDR /24 add DNS and domain 
.Local 
ip 10.0.5.3/24
Gateway 10.0.5.2
DNS 10.0.5.5
add Hamed.local
check auto connect set system HOSTNAMEN DHCP01-Hamed
restart DHCP and sudo dnf update 
sudo dnf install net-tools 

sudo dnf install dhcp-server

sudo dnf install nano  / vim

sudo dnf install rsyslog

CASE Sensitive. 
cat /var/log/messages | grep WKS

![image](https://github.com/user-attachments/assets/43e16fe8-5b31-4cba-91f4-602212e120ae)

![image](https://github.com/user-attachments/assets/f9f6045e-f435-432f-bb62-95fee8e30c7b)

**Example of config**

subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.100 192.168.1.200;
    option routers 192.168.1.1;
    option subnet-mask 255.255.255.0;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    option domain-name "example.com";
    default-lease-time 600;
    max-lease-time 7200;
}


**firewall-cmd --add-service=dhcp --permanent **
**firewall-cmd --reload **
**firewall-cmd --list-all **

![image](https://github.com/user-attachments/assets/b5c56645-ac2b-4296-bb7b-d91a3db55591)
**Make sure to enable and start dhcpd**












