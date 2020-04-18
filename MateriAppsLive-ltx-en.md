# MateriApps LIVE! LTX Edition

\[English/[日本語](MateriAppsLive-ltx)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ltx-en.

MateriApps LIVE! LTX Edition is a virtual disk image for VirtualBox, in which the Japanese LaTeX environment is included in addition to the standard VirtualBox edition of [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/). It is being developed and distributed as a hands-on environment of materials science application programs and also as a training environment of UNIX (UNIX commands, network, Emacs, Gnuplot), LaTeX, programming language (C, C++, Fortran), etc.

 * What's [MateriApps](http://ma.cms-initiative.jp)?

    A number of high-performance and high-precision application software for computational materials science simulation have been developed in Japan.  The experimentalists and researchers in the private companies, however, don't even know the existence of such applications, and are mainly using open-source software from abroad or commercial software.  <a href="http://ma.cms-initiative.jp">MateriApps</a>, a portal site of materials science simulation, is introducing the features and characteristics of various materials science simulation programs that have not been known widely or that are being developed in years to come.

 * What's [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)?

    In the meantime, when trying to try out open-source software, installation of software itself often becomes a serious obstacle.  MateriApps LIVE! offers an environment where one can try out computational materials science simulation freely, using a notebook PC, etc. All environment required to begin tutorials, such as MateriApps applications, OS (Debian GNU/Linux), editors, and visualization tools, is provided in a USB memory stick.

 * What's [VirtualBox](https://www.virtualbox.org)?

    VirtualBox is open-source software providing a virtual machine environment. VirtualBox can be installed on Linux、Mac OS X、Windows、Solaris. It supports most popular operating systems on x86/x64 architecture, such as FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、Mac OS X、Solaris, etc, as guest OS. VirtualBox is distributed under GNU General Public License (GPL) Version2.

## Contents of USB stick memory

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBox Installer for Mac OS X (version 5)
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBox Installer for Windows (version 5)
* [MateriAppsLive-ltx-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE! virtual disk image (64bit version)
* [README-en.html](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ltx-en) : This file
* [setup-en.pdf](https://github.com/cmsi/malive-tutorial/raw/master/setup/setup-en.pdf) : How to setup MateriApps LIVE!
* [vbconfig.bat](https://sourceforge.net/projects/materiappslive/files/Debian/scripts/vbconfig.bat), [vbconfig.command](https://sourceforge.net/projects/materiappslive/files/Debian/scripts/vbconfig.command) : Scripts for disabling noisy popup menus in VirtualBox
* MD5SUM : Checksum
* In addition, sample files (* .tar.gz, * .zip, * .iso, etc.) used for hands-on sessions are included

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
5. Choose "MateriAppsLive" on Oracle VM VirtualBox Manager panel and click "Start" button.
6. Login to MateriApps LIVE! by using the following username and password
    * Login(user name): `user`
    * Password: `live`

## <a name="sharing"></a>How to transfer files from/to MateriApps LIVE!

1. Settings: browsing contents of ISO image file (* .iso) from the virtual machine
    1. click CD-ROM icon at the bottom of the virtual machine window frame, select "Choose disk image ...", and select the ISO image file
    2. contents of ISO image file are accessible via /media/cdrom0

2. Setting: file sharing between host OS and virtual machine
    1. choose MateriAppsLive-* in VirtualBox Manager window, and press “Settings”
    2. open “Shared Folders” tab and click “+” on the right
    3. click “v” on the right of “Folder Path”, choose “Other…”, and select the folder to which the files have been copied from the USB stick memory
    4. check “Auto-mount” box and press “OK”.  Then press “OK” again
    5. the folder specified above can be accessed as /media/sf_... after rebooting  the virtual machine

3. Connect a USB stick memory to MateriApps LIVE!
    * VirtualBox USB settings: https://www.virtualbox.org/manual/ch03.html#settings-usb

## References

* MateriApps LIVE!: FAQ Frequently Asked Questions https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: Getting Started https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted-en
