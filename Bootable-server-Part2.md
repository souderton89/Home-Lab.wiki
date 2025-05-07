## Installing apps to the install.wim 
DISM /Mount-Wim /WimFile:"P:\Hamed-Linux\Application\WIM\Windows_installs\Windows_home.wim" /Index:1 /MountDir:"C:\mount"
![image](https://github.com/user-attachments/assets/dba9ff1a-073e-42a2-a5f6-6df1fcbe58ff)


## Make folders and Coppy exe to mount. 
mkdir "C:\mount\ProgramData\Installers"
copy "P:\Hamed-Linux\Application\googlechromestandaloneenterprise64.msi" "C:\mount\ProgramData\Installers\"
![image](https://github.com/user-attachments/assets/258cbf34-1d36-4c63-91a3-6ef9634b6bfa)

# Create directory for said script and open notpads 
![image](https://github.com/user-attachments/assets/ce2354b9-e1e2-4fb6-9c4d-6886161d6d05)

mkdir "C:\mount\Windows\Setup\Scripts"
notepad "C:\mount\Windows\Setup\Scripts\SetupComplete.cmd"

## Unmount the .wim
DISM /Unmount-Wim /MountDir:"C:\mount" /Commit
