# How to start MateriApps LIVE! VirtualBox Edition

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA)\]

## Contents of USB stick memory

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBox Installer for macOS
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBox Installer for Windows
* [MateriAppsLive-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE! virtual disk image
* [README-en.html](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova-en) : About MateriApps LIVE! VirtualBox Edition
* [setup-en.pdf](https://github.com/cmsi/malive-tutorial/raw/master/setup/setup-en.pdf) : How to setup MateriApps LIVE!
* MD5SUM : Checksum
* In addition, sample files (* .tar.gz, * .zip, * .iso, etc.) used for hands-on sessions are included

## How to setup MateriApps LIVE!

1. Copy contents of USB memory stick to hard drive

   Copy all the files to your PC (e.g., Desktop).

2. Starts VirtualBox Installer and install VirtualBox software.
3. Starts VirtualBox by double clicking MateriAppsLive-\*-amd64.ova Virtual Disk Image. Click "Import" button in VirtualBox import window.
4. Choose "MateriAppsLive" on Oracle VM VirtualBox Manager panel and click "Start" button.
5. Login to MateriApps LIVE! by using the following username and password
    * Login(user name): `user`
    * Password: `live`

## <a name="sharing"></a>How to transfer files from/to MateriApps LIVE!

1. Settings: browsing contents of ISO image file (* .iso) from the virtual machine
    1. click CD-ROM icon at the bottom of the virtual machine window frame, select "Choose disk image ...", and select the ISO image file
    2. contents of ISO image file are accessible via /media/cdrom0

2. Setting: file sharing between host OS and virtual machine
    1. shutdown the virtual machine, if it is running
    2. choose MateriAppsLive-* in VirtualBox Manager window, and press “Settings”
    3. open “Shared Folders” tab and click “+” on the right
    4. click “v” on the right of “Folder Path”, choose “Other…”, and select the folder to which the files have been copied from the USB stick memory
    5. check “Auto-mount” box and press “OK”.  Then press “OK” again
    6. the folder specified above can be accessed as /media/sf_... after restarting the virtual machine

3. Connect a USB stick memory to MateriApps LIVE!
    * VirtualBox USB settings: https://www.virtualbox.org/manual/ch03.html#settings-usb
