MateriAppsアプリケーションを通常のDebian (Buster/Stretch/Jessie), Ubuntu (Focal/Bionic/Xenial)にインストールする方法
==================================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. セットアップ用スクリプト([setup.sh](https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh))をダウンロードして管理者権限で実行する

   ```
   apt -y install wget
   wget https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh | sh
   ```

1. MateriAppsアプリケーション・ツールのインストール

    * Abinit: `sudo apt -y install abinit`
    * AkaiKKR: `sudo apt -y install akaikkr`
    * ALAMODE: `sudo apt -y install alamode`
    * ALPS: `sudo apt -y install alps-applications alps-tutorials`
    * ALPSCore: `sudo apt -y install libalpscore-dev`
    * BSA: `sudo apt -y install bsa`
    * C-Tools: `sudo apt -y install c-tools`
    * CASINO (setup tool): `sudo apt -y install casino-setup`
    * Conquest: `sudo apt -y install conquest`
    * DCore: `sudo apt -y install triqs triqs-cthyb triqs-dfttools triqs-hubbardi dcore`
    * DDMRG: `sudo apt -y install ddmrg`
    * Feram: `sudo apt -y install feram`
    * FermiSurfer: `sudo apt -y install fermisurfer`
    * HPhi: `sudo apt -y install hphi`
    * GAMESS (setup tool): `sudo apt -y install gamess-setup`
    * Gromacs: `sudo apt -y install gromacs gromacs-data gromacs-openmpi`
    * LAMMPS: `sudo apt -y install lammps lammps-data lammps-doc liblammps`
    * mVMC: `sudo apt -y install mVMC`
    * OCTA: `sudo apt -y install octa octa-data`
    * OpenMX: `sudo apt -y install openmx openmx-data openmx-example`
    * Ovito: `sudo apt -y install ovito`
    * Quantum ESPRESSO: `sudo apt -y install quantum-espresso quantum-espresso-data`
    * RESPACK: `sudo apt -y install respack`
    * Salmon: `sudo apt -y install salmon`
    * SMASH: `sudo apt -y install smash`
    * Tapioca: `sudo apt -y install tapioca`
    * TeNeS: `sudo apt -y install tenes`
    * VESTA: `sudo apt -y install vesta`
    * VMD (setup tool): `sudo apt -y install vmd-setup`
    * Xcrysden: `sudo apt -y install xcrysden`
    * XTAPP: `sudo apt -y install xtapp xtapp-ps xtapp-util`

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
