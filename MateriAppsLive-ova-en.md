# MateriApps LIVE! OVA Edition

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova-en.

MateriApps LIVE! OVA Edition is a virtual disk image of [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/) for VirtualBox. It is being developed and distributed as a hands-on environment of materials science application programs and also as a training environment of UNIX (UNIX commands, network, Emacs, Gnuplot), programming language (C, C++, Fortran), etc.

 * What's [MateriApps](http://ma.cms-initiative.jp)?

    A number of high-performance and high-precision application software for computational materials science simulation have been developed in Japan.  The experimentalists and researchers in the private companies, however, don't even know the existence of such applications, and are mainly using open-source software from abroad or commercial software.  <a href="http://ma.cms-initiative.jp">MateriApps</a>, a portal site of materials science simulation, is introducing the features and characteristics of various materials science simulation programs that have not been known widely or that are being developed in years to come.

 * What's [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)?

    In the meantime, when trying to try out open-source software, installation of software itself often becomes a serious obstacle.  MateriApps LIVE! offers an environment where one can try out computational materials science simulation freely, using a notebook PC, etc. All environment required to begin tutorials, such as MateriApps applications, OS (Debian GNU/Linux), editors, and visualization tools, is provided in a USB memory stick.

 * What's [VirtualBox](https://www.virtualbox.org)?

    VirtualBox is open-source software providing a virtual machine environment. VirtualBox can be installed on Linux、Mac OS X、Windows、Solaris. It supports most popular operating systems on x86/x64 architecture, such as FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、Mac OS X、Solaris, etc, as guest OS. VirtualBox is distributed under GNU General Public License (GPL) Version2.

## Contents of USB stick memory

* VirtualBox-\*-OSX.dmg : VirtualBox Installer for Mac OS X
* VirtualBox-\*-Win.exe : VirtualBox Installer for Windows
* MateriAppsLive-\*-x86_64.ova : MateriApps LIVE! Virtual Disk Image (64bit version)
* MateriAppsLive-\*-i386.ova : MateriApps LIVE! Virtual Disk Image (32bit version)
* README-en.html : This file
* vbconfig.\* : Script for disabling noisy popup menus in VirtualBox. Please execute vbconfig.bat (vbconfig.command) by double click on Windows (Mac OS X). To enable popups again, choose "Reset All Warnings" from "Help" menu in VirtualBox.

## How to setup MateriApps LIVE!

1. Open VirtualBox Installer and install VirtualBox software.
2. Starts VirtualBox by double clicking MateriAppsLive-\*-x86_64.ova Virtual Disk Image. Click "Import" button in VirtualBox import window.
3. Once the import of disk image has been completed, click "Start" button.
4. Login to MateriApps LIVE! by the following username and password
    * Login(user name): `user`
    * Password: `live`
* In case that the 64bit version of OVA file cannot be imported or fails to start, please try the 32bit version MateriAppsLive-\*-i386.ova instead.

## How to transfer files from/to and MateriApps LIVE!

1. Transfer files between Host OS (Mac OS X or Windows) and MateriApps LIVE!
    1. Choose MateriAppsLive On Oracle VM VirtualBox Maneger panel and click "Settings"
    2. Open "Shared Folders" tab, and click "+" icon on the right to add a new shared folder definition
    3. Click "v" sign on the right of "Folder Path:" field, and choose "Other". In the file dialog box, select a folder being shared between Host OS and MateriApps LIVE!
    4. Enable "Auto-mount" check box and press "OK" button.
    5. After booting (rebooting) the virtual machine, you can see the folder selected in step 3 under /mnt/sf_... in MateriApps LIVE!

2. Connect a USB stick memory to MateriApps LIVE!
    * VirtualBox USB settings: https://www.virtualbox.org/manual/ch03.html#settings-usb

## References

* MateriApps LIVE!: FAQ Frequently Asked Questions https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: Getting Started https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted-en