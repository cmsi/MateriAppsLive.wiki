How to Install MateriApps Applications on Normal Debian Wheezy/Jessie
=====================================================================

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian)\]

1. Install apt-transport-https package

   ```sh
   sudo apt-get install apt-transport-https
   ```

2. Put one of the following files in /etc/apt/sources.list.d/

   * [materiapps-jessie.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie.list): MateriApps LIVE! repository for Debian 8 (jessie)
   * [materiapps-wheezy.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-wheezy.list): MateriApps LIVE! repository for Debian 7 (wheezy)
   * [materiapps-jessie-test.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie-test.list): test repository for Debian 8 (jessie)
   * [materiapps-wheezy-test.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-wheezy-test.list): test repository for Debian 7 (wheezy)

   ex) for Debian 8 (jessie)
   ```sh
   wget http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie.list
   sudo cp materiapps-jessie.list /etc/apt/sources.list.d
   ```

3. Update Debian package list

   ```sh
   sudo apt-get update
   ```

   For the moment you can safely ignore warning "No GPG Public Key".

3. Install MateriApps LIVE! GPG public key package

   ```sh
   sudo apt-get --allow-unauthenticated install materiapps-keyring
   ```

4. Update Debian package list again

   ```sh
   sudo apt-get update
   ```

   There should appear no warning message this time.

5. Examples of installation of MateriApps applications
   1. ALPS

      ```sh
      sudo apt-get install task-alps
      ```
   2. feram

      ```sh
      sudo apt-get install feram
      ```