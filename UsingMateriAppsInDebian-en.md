How to Install MateriApps Applications on Normal Debian Buster/Stretch/Jessie
=============================================================================

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian)\]

1. Put one of the following files in /etc/apt/sources.list.d/

   * [materiapps-buster.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list): MateriApps LIVE! repository for Debian 10 (buster)
   * [materiapps-stretch.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-stretch.list): MateriApps LIVE! repository for Debian 9 (stretch)
   * [materiapps-jessie.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-jessie.list): MateriApps LIVE! repository for Debian 8 (jessie)

   e.g.) for Debian 10 (buster)
   ```sh
   wget https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list
   sudo cp materiapps-buster.list /etc/apt/sources.list.d
   ```

1. Update Debian package list

   ```sh
   sudo apt-get -o Acquire::AllowInsecureRepositories=true update
   ```

   For the moment you can safely ignore warning "No GPG Public Key".

1. Install MateriApps LIVE! GPG public key package

   ```sh
   sudo apt-get -o Acquire::AllowInsecureRepositories=true install materiapps-keyring
   ```

1. Update Debian package list again

   ```sh
   sudo apt-get update
   ```

   There should appear no warning message this time.

1. Installation of MateriApps applications/tools
    1. AkaiKKR

       ```sh
       sudo apt-get install akaikkr
       ```

       BSA (bsa), DSQSS (dsqss), ERmod (ermod), Feram (feram), FermiSurfer (fermisurfer), HPhi (hphi), LAMMPS (lammps), mVMC (mvmc), ParaView (paraview), RESPACK (respack), VESTA (vesta), XCrysDen (xcrysden)についても、同様に ```sudo apt-get install (パッケージ名)```でインストール可能

    1. ALPS

       ```sh
       sudo apt-get install alps-applications alps-tutorials
       ```

    1. DCore, DRIQS/CTHYB, TRIQS/DFT tools, TRIQS/HubbardI

       ```
       sudo apt-get install dcore triqs triqs-cthyb triqs-dfttools triqs-hubbardi
       ```

    1. GAMESS Setup Tool

       ```sh
       sudo apt-get install gamess-setup
       ```

    1. OpenMX

       ```sh
       sudo apt-get install openmx openmx-data openmx-example
       ```

    1. xTAPP, C-Tools, Tapioca

       ```sh
       sudo apt-get install xtapp xtapp-ps xtapp-util c-tools tapioca
       ```

    1. VMD Setup Tool

       ```sh
       sudo apt-get install vmd-setup
       ```