How to Install MateriApps Applications on Normal Debian Wheezy/Jessie
=====================================================================

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian)\]

1. Add the following three lines into /etc/apt/sources.list

   ```
   # for MateriApps LIVE!
   deb http://download.sourceforge.net/project/materiappslive/Debian/apt wheezy main non-free contrib
   deb-src http://download.sourceforge.net/project/materiappslive/Debian/apt wheezy main non-free contrib
   ```

2. Update Debian package list

   ```sh
   $ sudo aptitude update
   ```

   You can safely ignore warning "No GPG Public Key".

3. Install MateriApps LIVE! GPG public key package

   ```sh
   $ wget http://download.sourceforge.net/project/materiappslive/Debian/apt/pool/main/m/materiapps-keyring/materiapps-keyring_20150214-1_all.deb
   $ sudo dpkg -i materiapps-keyring_20150214-1_all.deb
   ```

4. Update Debian package list again

   ```sh
   $ sudo aptitude update
   ```

   There should appear no warning message this time.

5. Example of installation of MateriApps applications
   1. ALPS

      ```sh
      $ sudo aptitude install task-alps
      ```
   2. feram

      ```sh
      $ sudo aptitude install feram
      ```