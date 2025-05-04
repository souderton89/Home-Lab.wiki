
for apache 


sudo dnf install cifs-utils

![image](https://github.com/user-attachments/assets/28000c04-f863-4e0b-b6f9-e8b35b7e0477)


##Tell SELinux to allow Apache to read from mounted network
![image](https://github.com/user-attachments/assets/0afe20a1-a732-43ef-ab22-232acbdc8391)

setsebool -P httpd_use_cifs on
