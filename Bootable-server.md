##Go to Duckduckgo.com seacrch Microsoft evaluation center
Go to windows winddows 10 ISO https://go.microsoft.com/fwlink/p/?linkid=2195587&clcid=0x409&culture=en-us&country=us select 64 BIT
# Also download win 11 https://go.microsoft.com/fwlink/?linkid=2289031&clcid=0x409&culture=en-us&country=us
the source https://www.microsoft.com/en-us/evalcenter/download-windows-11-enterprise

## download power ISO

https://www.poweriso.com/download.php downloads 64 bit

##Once windows 10 is downloaded open it with  
Power ISO go to source and search boot.wim save on desktop
##Once windows 10 is downloaded
open it with Power ISO go to source and search install.wim save on desktop
once save rename to win10_Boot.ISO
and Win11_install.ISO 
![image](https://github.com/user-attachments/assets/09ead6b9-8b9a-4ff4-ac68-994e6efda3f8)

USE POWER ISO to mount Win 10 ad a DVD drive.
## once mounted go Windows deployment services 
right click and add boot images and select dvd 
![image](https://github.com/user-attachments/assets/3fd0fc01-4bae-41f7-a516-5461cd8fc08b)
than right click 
![image](https://github.com/user-attachments/assets/641a264a-09dd-4127-8a3b-c8a648889c28)

![image](https://github.com/user-attachments/assets/a2233a4d-92dc-4013-b45a-4ef7b400d60e)
![image](https://github.com/user-attachments/assets/01dd323f-8c9a-41b0-88c0-47841430fbe0)
![image](https://github.com/user-attachments/assets/cb1a824e-334e-4b34-bd1e-60af05f2219f)

https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/

##Create these directory with the following file from virtio 
![image](https://github.com/user-attachments/assets/a26c29dd-e83a-4800-a83f-1f3c9ec7e756)
## Can Copy from virtio .cat .inf and .sys
![image](https://github.com/user-attachments/assets/87b17cee-2638-4444-9980-6871cf77cbf3)

## Run this in CMD admin 

mkdir C:\mount
dism /Mount-Wim /WimFile:"C:\PXE\boot.wim" /index:1 /MountDir:C:\mount
dism /Image:C:\mount /Add-Driver /Driver:"C:\drivers\virtio\net" /Recurse
dism /Unmount-Wim /MountDir:C:\mount /Commit
![image](https://github.com/user-attachments/assets/fbb1c9a9-c3d2-4e1d-9204-ffc7dfa1dbd3)

