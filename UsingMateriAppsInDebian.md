MateriAppsアプリケーションを通常のDebian (Buster/Stretch/Jessie), Ubuntu (Focal/Bionic/Xenial)にインストールする方法
==================================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. セットアップ用スクリプト([setup.sh](https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh))をダウンロードして管理者権限で実行する

   ```
   wget https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh
   sudo sh setup.sh
   ```

1. MateriAppsアプリケーション・ツールのインストール

    1. AkaiKKRの例

    ```sh
    sudo apt-get install akaikkr
    ```

    ALPS (task-alps), BSA (bsa), DSQSS (dsqss), ERmod (ermod), Feram (feram), FermiSurfer (fermisurfer), GAMESS Setup Tool (gamess-setup), HPhi (hphi), LAMMPS (lammps), mVMC (mvmc), OPenMX (openmx), ParaView (paraview), Quantum ESPRESSO （quantum−espresso), RESPACK (respack), VESTA (vesta), VMD Setup Tool (vmd-setup), XCrysDen (xcrysden)などについても、同様に ```sudo apt-get install (パッケージ名)```でインストール可能

### 参考: スクリプトの中では以下を実行している

1. /etc/apt/sources.list.d/ の下に以下のいずれかのファイルを配置する

   * [materiapps-buster.list](https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list): MateriApps LIVE! repository for Debian 10 (buster)
   * [materiapps-stretch.list](https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-stretch.list): MateriApps LIVE! repository for Debian 9 (stretch)
   * [materiapps-jessie.list](https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-jessie.list): MateriApps LIVE! repository for Debian 8 (jessie)
   * [materiapps-focal.list](https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-focal.list): MateriApps LIVE! repository for Ubuntu 20 (focal)
   * [materiapps-bionic.list](https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-bionic.list): MateriApps LIVE! repository for Ubuntu 18 (bionic)
   * [materiapps-xenial.list](https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-xenial.list): MateriApps LIVE! repository for Ubuntu 16 (xenial)

   例) for Debian 10 (buster)
   ```sh
   wget https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list
   sudo cp materiapps-buster.list /etc/apt/sources.list.d
   ```

1. Debian パッケージのリストを更新

   * Debian 10 (buster), Debian 9 (stretch), Ubuntu 20 (Focal), Ubuntu 18 (Bionic), Ubuntu 16 (Xenial)

      ```sh
      sudo apt-get -o Acquire::AllowInsecureRepositories=true update
      ```

   * Debian 8 (jessie)

      ```sh
      sudo apt-get update
      ```

   "GPGの公開鍵がない"という警告が出るがこの時点では気にしなくてよい

1. MateriApps LIVE!のGPG公開鍵パッケージをインストール

   * Debian 10 (buster), Debian 9 (stretch), Ubuntu20 (Focal), Ubuntu 18 (Bionic), Ubuntu 16 (Xenial)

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
