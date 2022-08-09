<<<<<<< HEAD
# How to build customized MateriApps LIVE! OVA/カスタマイズ版MateriApps LIVE! OVAの作成方法

## build environment/ビルド環境
=======
# How to build customized MateriApps LIVE! OVA / カスタマイズ版MateriApps LIVE! OVAの作成方法

## build environment / ビルド環境
>>>>>>> origin/master

VirtualBox and Packer are required for build customized MateriApps LIVE! OVA.

### for macOS (x86)

```
brew install --cask virtualbox
brew install packer
```

### for Debian Linux

1. VirtualBox (for Debian Bullseye)

   ```sh
   sudo apt install fasttrack-archive-keyring
   echo "deb https://fasttrack.debian.net/debian-fasttrack/ bullseye-fasttrack main contrib" | sudo tee /etc/apt/sources.list.d/fasttrack.list
   echo "deb https://fasttrack.debian.net/debian-fasttrack/ bullseye-backports-staging main contrib" | sudo tee -a /etc/apt/sources.list.d/fasttrack.list
   sudo apt update
   sudo apt -y install virtualbox
   sudo apt -y install virtualbox-ext-pack
   ```
   
1. VirtualBox (for Debian Buster)

   ```sh
   sudo apt install fasttrack-archive-keyring
   echo "deb https://fasttrack.debian.net/debian-fasttrack/ buster-fasttrack main contrib" | sudo tee /etc/apt/sources.list.d/fasttrack.list
   echo "deb https://fasttrack.debian.net/debian-fasttrack/ buster-backports-staging main contrib" | sudo tee -a /etc/apt/sources.list.d/fasttrack.list
   sudo apt update
   sudo apt -y install virtualbox
   sudo apt -y install virtualbox-ext-pack
   ```
   
1. Packer

   ```sh
   sudo apt install packer
   ```
   
<<<<<<< HEAD
### how to check the version of software
=======
### how to check software versions
>>>>>>> origin/master

```sh
VBoxManage -v
packer --version
```

<<<<<<< HEAD
## download script files from GitHub/スクリプトファイルをダウンロード
=======
## download script files from GitHub / スクリプトファイルをダウンロード
>>>>>>> origin/master

```
git clone https://github.com/cmsi/MateriAppsLive.git
```

<<<<<<< HEAD
## customize MateriApps LIVE!/カスタマイズ
=======
## customize MateriApps LIVE! / カスタマイズ
>>>>>>> origin/master

* add new Debian packages or remove packages/Debianパッケージの追加・削除
  * edit `MateriAppsLive/packer/script/materiapps.sh`
* include additional files into MateriAppsLive/ファイルの追加
  * place your file under `MateriAppsLive/packer/files`
  * edit `MateriAppsLive/packer/script/file.sh`
* version number
  * edit `MA3_VERSION` in `MateriAppsLive/packer/version.sh`

<<<<<<< HEAD
## build MateriApps LIVE! OVA/作成
=======
## build MateriApps LIVE! OVA / 作成
>>>>>>> origin/master

```
cd MateriAppsLive/packer
sh download.sh
sh setup.sh
sh build-ma3.sh
```

`MateriAppsLive-**.ova` will be generated in `MateriAppsLive/packer`