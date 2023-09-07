MateriAppsアプリケーションをDebian (Bullseye/Buster/Stretch), Ubuntu (Jammy/Focal/Bionic)にインストールする方法
==================================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. セットアップ用スクリプト([setup.sh](https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh))をダウンロードして管理者権限で実行する

   ```
   sudo apt -y install wget
   wget https://sf.net/projects/materiappslive/files/Debian/sources/setup.sh
   sudo sh setup.sh
   ```

   基本となる重要なインストールが上記のコマンドで完了する。下記の2.は導入したいアプリをインストールするためのコマンド

2. MateriAppsアプリケーション・ツールのインストール　

   導入したいアプリを選択して:の後のコマンドを入力してインストールする。sudo 以降をコピー&ペーストすればよい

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

   上記でインストールは済んでいるため問題が生じていない場合は下記の"参考"を行う必要はない（WSL2でのUbuntu 22.04.1 LTSで検証済み。別件だがliblammpsは上手くいかないのを確認）

### 参考: 上記のスクリプト（setup.sh）の中では以下を実行している

1. /etc/apt/sources.list.d/ の下に以下のいずれかのファイルを配置する

   * [materiapps-bullseye.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-bullseye.list): MateriApps LIVE! repository for Debian 11 (bullseye)
   * [materiapps-buster.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list): MateriApps LIVE! repository for Debian 10 (buster)
   * [materiapps-stretch.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-stretch.list): MateriApps LIVE! repository for Debian 9 (stretch)
   * [materiapps-jammy.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-jammy.list): MateriApps LIVE! repository for Ubuntu 22 (jammy)
   * [materiapps-focal.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-focal.list): MateriApps LIVE! repository for Ubuntu 20 (focal)
   * [materiapps-bionic.list](https://sourceforge.net/projects/materiappslive/files/Debian/sources/materiapps-bionic.list): MateriApps LIVE! repository for Ubuntu 18 (bionic)

   例) for Debian 10 (buster)
   ```sh
   wget https://sf.net/projects/materiappslive/files/Debian/sources/materiapps-buster.list
   sudo cp materiapps-buster.list /etc/apt/sources.list.d
   ```

1. Debian パッケージのリストを更新

   * Debian 9 (stretch), Ubuntu 18 (Bionic)以降

      ```sh
      sudo apt-get -o Acquire::AllowInsecureRepositories=true update
      ```

   * Debian 8 (jessie)

      ```sh
      sudo apt-get update
      ```

   "GPGの公開鍵がない"という警告が出るがこの時点では気にしなくてよい

1. MateriApps LIVE!のGPG公開鍵パッケージをインストール

   * Debian 9 (stretch), Ubuntu 18 (Bionic)以降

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
