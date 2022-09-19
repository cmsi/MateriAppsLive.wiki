# MateriApps LIVE! (Docker version)

\[English/[日本語](MateriAppsLive-docker)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-docker-en

[MateriApps LIVE! (Docker version)](http://cmsi.github.io/MateriAppsLive/) is a Docker image of MateriApps LIVE!. It is being developed and distributed as a hands-on environment of materials science application programs and also as a training environment of UNIX (UNIX commands, network, Emacs, Gnuplot), programming language (C, C++, Fortran), etc.

The VirtualBox version only works on Intel Mac/Windows, but the Docker version works on both of Intel/Apple M1 Macs. (It should also work on Windows, but the script is not yet ready.)

 * What's [MateriApps](https://ma.issp.u-tokyo.ac.jp)?

    A number of high-performance and high-precision application software for computational materials science simulation have been developed in Japan.  The experimentalists and researchers in the private companies, however, don't even know the existence of such applications, and are mainly using open-source software from abroad or commercial software.  <a href="https://ma.issp.u-tokyo.ac.jp">MateriApps</a>, a portal site of materials science simulation, is introducing the features and characteristics of various materials science simulation programs that have not been known widely or that are being developed in years to come.

 * What's [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)?

    In the meantime, when trying to try out open-source software, installation of software itself often becomes a serious obstacle.  MateriApps LIVE! offers an environment where one can try out computational materials science simulation freely, using a notebook PC, etc. All environment required to begin tutorials, such as MateriApps applications, OS (Debian GNU/Linux), editors, and visualization tools, is provided in a signgle image.

## How to setup MateriApps LIVE! (macOS)

1. Docker Desktop for Mac
    1. Download the Doker Desktop for Mac installer from https://www.docker.com/products/docker-desktop/ and install Doker Desktop for Mac

          Note: There are two types of installers, one for Intel Chips and one for Apple Chips

    2. Launch Docker Desktop

2. XQuartz
    1. Download the installer (XQuartz-*.dmg) from https://www.xquartz.org and install XQuartz

    2. Launch XQuartz (Applications > Utilities > XQuartz)

    3. Open "Preferences..." from "XQuartz" menu,  choose "Security" tab, and check "Authenticate connections" and "Allow connections from network clients"

    4. Exit XQuartz

3. MateriApps LIVE! script
    1. Open the Terminal application and execute the following lines

      ```
      curl -L -O https://sf.net/projects/materiappslive/files/docker/malive
      chmod +x malive
      ```

## How to start MateriApps LIVE!

1. Open the Terminal application and execute the following line

    ```
    ./malive
    ```
    
    N.B.: The first time will take a while as the Docker image is downloaded and the container is created.
    
2. Login to MateriApps LIVE! is automatically performed and the prompt (`user@malive:~$ `) will be displayed.

3. Run simulations, etc. on MateriApps LIVE!

4. Log out of MateriApps LIVE! with `exit`. All the files created on MateriApps LIVE! will be kept at the next login unless the container is removed

## How to transfer files files from/to MateriApps LIVE!

1. Create `$HOME/share` directory on the host OS before executing `malive`. It will be shared with MateriApps LIVE!

## How to update the version of MateriApps LIVE!

Warning: Upgrading will erase all files except `/home/user`, including additionally installed Debian packages

1. Check the published version and the currently installed version

    ```
    ./malive list
    ```

2. Update to the latest version (and launch it)

    ```
    ./malive update
    ```

## How to uninstall MateriApps LIVE!

Warning: Uninstallation process will erase all files except for `/home/user

1. Check the currently installed version

    ```
    ./malive list
    ```

    In the following, we assume the version number to be deleted is 4.0

2. Uninstall MateriApps LIVE!

    ```
    ./malive remove 4.0
    ```
    
The above operation does not erase the contents under `/home/user`. When a new version of MateriApps LIVE! is installed, the previous contents of `/home/user` are preserved. To completely delete the contents of `/home/user`, execute the following

```
docker volume rm malive-vol
```

## References

* MateriApps LIVE!: FAQ Frequently Asked Questions https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: Getting Started https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted-en
