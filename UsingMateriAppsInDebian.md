MateriAppsアプリケーションを通常のDebian Buster/Stretch/Jessie, Ubuntu Xenial/Bionicにインストールする方法
==================================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. /etc/apt/sources.list.d/ の下に以下のいずれかのファイルを配置する

   * [materiapps-buster.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list): MateriApps LIVE! repository for Debian 10 (buster)
   * [materiapps-stretch.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-stretch.list): MateriApps LIVE! repository for Debian 9 (stretch)
   * [materiapps-jessie.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-jessie.list): MateriApps LIVE! repository for Debian 8 (jessie)
   * [materiapps-bionic.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-bionic.list): MateriApps LIVE! repository for Ubuntu 18 (bionic)
   * [materiapps-xenial.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-xenial.list): MateriApps LIVE! repository for Ubuntu 16 (xenial)

   例) for Debian 10 (buster)
   ```sh
   wget https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list
   sudo cp materiapps-buster.list /etc/apt/sources.list.d
   ```

1. Debian パッケージのリストを更新

   * Debian 10 (buster), Debian 9 (stretch), Ubuntu 18 (Bionic), Ubuntu 16 (Xenial)

      ```sh
      sudo apt-get -o Acquire::AllowInsecureRepositories=true update
      ```

   * Debian 8 (jessie)

      ```sh
      sudo apt-get update
      ```

   "GPGの公開鍵がない"という警告が出るがこの時点では気にしなくてよい

1. MateriApps LIVE!のGPG公開鍵パッケージをインストール

   * Debian 10 (buster), Debian 9 (stretch), Ubuntu 18 (Bionic), Ubuntu 16 (Xenial)

      ```sh
      sudo apt-get -y --allow-unauthenticated install materiapps-keyring
      ```

   * Debian 8 (jessie)

      ```sh
      apt-get -y --force-yes install materiapps-keyring
      ```

1. 再度、Debian パッケージのリストを更新

   ```sh
   sudo apt-get update
   ```

   今回は警告は出ないはず

1. MateriAppsアプリケーション・ツールのインストール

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