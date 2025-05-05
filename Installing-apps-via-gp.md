## Make a file
Name.bat 
and in file write this 
## @echo off
@echo off
REM Install Npcap silently
\\C-FS.Cyber.local\APPS\npcap-1.79.exe /S

REM Install Wireshark silently
\\C-FS.Cyber.local\APPS\Wireshark-4.4.3-x64.exe /S /desktopicon=no /quicklaunchicon=no /D=C:\Program Files\Wireshark
