# How to start MateriApps LIVE! VirtualBox Edition

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA)\]

In the followings, we explain the way to start MateriApps LIVE! VirtualBox Edition. Please refer to "[How to start MateriApps LIVE! from USB memory stick](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedUSB-en)" for the usage of MateriApps LIVE! bootable USB memory stick.

## Contents of USB stick memory

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBox Installer for Mac OS X (version 5)
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBox Installer for Windows (version 5)
* [MateriAppsLive-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE! virtual disk image (64bit version)
* [README-en.html](https://github.com/cmsi/MateriAppsLive/blob/master/ova/README-en.html) : About MateriApps LIVE! VirtualBox Edition
* [setup-en.pdf](https://github.com/cmsi/malive-tutorial/blob/master/setup/setup-en.pdf) : How to setup MateriApps LIVE!
* [vbconfig.bat](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.bat), [vbconfig.command](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.command) : Scripts for disabling noisy popup menus in VirtualBox
* MD5SUM : Checksum

## How to setup MateriApps LIVE!

1. Copy contents of USB memory stick to hard drive

   Copy all the files to your PC (e.g., Desktop).

2. Starts VirtualBox Installer and install VirtualBox software.
3. Starts VirtualBox by double clicking MateriAppsLive-\*-amd64.ova Virtual Disk Image. Click "Import" button in VirtualBox import window.
4. Disable noisy popup menus in VirtualBox
   * Windows: double click vbconfig.bat
   * maxOS: double click vbconfig.command or execute the following in the Terminal.
     ```
     sh vbconfig.command
     ```
   * To enable popups again, choose "Reset All Warnings" from "Help" menu in VirtualBox.
4. Setup file transfer between host OS and MateriApps LIVE!

   Please refer to "[How to transfer files from/to MateriApps LIVE!](#sharing)" below.

5. Choose "MateriAppsLive" on Oracle VM VirtualBox Manager panel and click "Start" button.
6. Login to MateriApps LIVE! by using the following username and password
    * Login(user name): `user`
    * Password: `live`

## <a name="sharing"></a>How to transfer files from/to MateriApps LIVE!

1. Transfer files between Host OS (macOS X or Windows) and MateriApps LIVE!
    1. Choose "MateriAppsLive" on Oracle VM VirtualBox Manager panel and click "Settings"
    2. Open "Shared Folders" tab, and click "+" icon on the right to add a new shared folder definition
    3. Click "v" sign on the right of "Folder Path:" field, and choose "Other". In the file dialog box, select a folder being shared between Host OS and MateriApps LIVE!
    4. Enable "Auto-mount" check box and press "OK" button.
    5. After booting (rebooting) the virtual machine, you can see the folder selected in step 3 under /media/sf_... in MateriApps LIVE!

2. Connect a USB stick memory to MateriApps LIVE!
    * VirtualBox USB settings: https://www.virtualbox.org/manual/ch03.html#settings-usb
