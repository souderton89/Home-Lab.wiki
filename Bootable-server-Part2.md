## Installing apps to the install.wim 
#Change path P:\Hamed-Linux\Application\WIM\Windows_installs\Windows_home.wim
mkdir "P:\Hamed-Linux\Application\WIM\Windows_installs\mount"

DISM /Mount-Wim /WimFile:"P:\Hamed-Linux\Application\WIM\Windows_installs\Windows_home.wim" /Index:1 /MountDir:"P:\Hamed-Linux\Application\WIM\Windows_installs\mount"



## Coppy exe to mount. 

