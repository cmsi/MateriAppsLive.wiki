# Environment for MateriApps LIVE! Development

## Versions of Software/ソフトウェアのバージョン

- VirtualBox 7.1.4
- Vagrant 2.4.3
- Packer 1.12.0
- Check versions/バージョン確認
  ```sh
  VBoxManage -v; vagrant --version; packer --version
  ```

## Debian仮想環境の準備

### VirtualBox, Vagrant, Packerのインストール (macOS)

1. Homebrewを使う場合 (packerはインストールできない)
   ```
   brew install --cask virtualbox
   brew install --cask vagrant
   vagrant plugin install vagrant-vbguest
   ```

1. VirtualBox のインストール https://www.virtualbox.org/wiki/Downloads
1. Vagrant のインストール https://www.vagrantup.com/downloads.html
   ```sh
   VERSION=2.4.3
   ARCH=arm64 (あるいは amd64)
   curl -L -o $HOME/Downloads/vagrant_${VERSION}_${ARCH}.dmg https://releases.hashicorp.com/vagrant/${VERSION}/vagrant_${VERSION}_${ARCH}.dmg
   open $HOME/Downloads/vagrant_${VERSION}_${ARCH}.dmg
   vagrant plugin install vagrant-vbguest
   ```
1. Packer のインストール https://www.packer.io/downloads.html
   ```sh
   VERSION=1.12.0
   ARCH=arm64 (あるいは amd64)
   curl -L -o $HOME/Downloads/packer_${VERSION}_darwin_${ARCH}.zip https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_darwin_${ARCH}.zip
   open $HOME/Downloads/packer_${VERSION}_darwin_${ARCH}.zip
   sudo mkdir -p /opt/packer-${VERSION}
   sudo cp $HOME/Downloads/packer_${VERSION}_darwin_${ARCH}/packer /opt/packer-${VERSION}
   sudo rm -f /opt/packer
   sudo ln -s packer-${VERSION} /opt/packer
   /opt/packer/packer plugins install github.com/hashicorp/vagrant
   /opt/packer/packer plugins install github.com/hashicorp/virtualbox
   ```

   環境変数PATHに /opt/packer を追加

### VirtualBox, Vagrant, Packerのインストール (Debian Buster)

1. VirtualBox のインストール (参考資料: https://wiki.debian.org/VirtualBox#Debian_10_.22Buster.22)
   ```sh
   echo "deb http://download.virtualbox.org/virtualbox/debian buster contrib" > virtualbox.list
   sudo cp virtualbox.list /etc/apt/sources.list.d/
   wget https://www.virtualbox.org/download/oracle_vbox_2016.asc
   sudo apt-key add oracle_vbox_2016.asc
   rm -f virtualbox.list oracle_vbox_2016.asc
   sudo apt update
   sudo apt -y install virtualbox-6.1
   ```

1. Vagrant のインストール
   ```sh
   VERSION=2.2.19
   wget https://releases.hashicorp.com/vagrant/${VERSION}/vagrant_${VERSION}_x86_64.deb
   sudo dpkg -i vagrant_${VERSION}_x86_64.deb
   vagrant plugin install vagrant-vbguest
   ```

1. Packer のインストール
   ```sh
   VERSION=1.7.9
   sudo mkdir -p /opt/packer-${VERSION}
   cd /opt/packer-${VERSION}
   sudo curl -L -o packer_${VERSION}_linux_amd64.zip https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_linux_amd64.zip
   sudo unzip packer_${VERSION}_linux_amd64.zip
   sudo rm -f packer_${VERSION}_linux_amd64.zip
   sudo rm -f /opt/packer
   sudo ln -s packer-${VERSION} /opt/packer
   ```
   環境変数PATHに /opt/packer を追加

### VirtualBox, Vagrant, Packerのインストール (CentOS)

1. VirtualBox のインストール (参考資料: https://wiki.centos.org/HowTos/Virtualization/VirtualBox)
   ```sh
   sudo curl -L -o /etc/yum.repos.d/virtualbox.repo http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo
   sudo yum -y install dkms
   sudo yum -y install VirtualBox-5.2
   sudo usermod -a -G vboxusers username
   ```

1. Vagrant のインストール
   ```sh
   VERSION=2.2.18
   sudo yum -y install https://releases.hashicorp.com/vagrant/$VERSION/vagrant_${VERSION}_x86_64.rpm
   vagrant plugin install vagrant-vbguest
   ```

1. Packer のインストール
   ```sh
   VERSION=1.7.4
   sudo mkdir -p /opt/packer-${VERSION}
   cd /opt/packer-${VERSION}
   sudo curl -L -o packer_${VERSION}_linux_amd64.zip https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_linux_amd64.zip
   sudo unzip packer_${VERSION}_linux_amd64.zip
   sudo rm -f packer_${VERSION}_linux_amd64.zip
   sudo rm -f /opt/packer
   sudo ln -s packer-${VERSION} /opt/packer
   ```
   環境変数PATHに /opt/packer を追加

### Vagrant boxの作成

1. boxの作成
   ```sh
   cd $HOME/vagrant/development/MateriAppsLive/box
   sh build-debian.sh
   ```

1. SourceForge https://sourceforge.net/projects/materiappslive/files/Debian/box/ へのアップロード
   ```sh
   cd $HOME/vagrant/development/MateriAppsLive/box
   sh upload.sh
   ```

1. box の vagrant への取り込み
   ```sh
   cd $HOME/vagrant
   for j in debian9-amd64.json debian10-amd64.json debian11-amd64.json; do
     curl -L -o $j https://sourceforge.net/projects/materiappslive/files/Debian/box/$j
     vagrant box add $j
   done
   ```

## テスト用仮想マシン

1. 仮想マシンの作成・立ち上げ・ログイン (Debian 10 (Buster) amd64 の例)
   ```sh
   cd $HOME/vagrant
   mkdir debian10-amd64
   cd debian10-amd64
   vagrant init generic/debian10
   vagrant up
   vagrant ssh
   ```

   * Vagrant Boxの検索: https://app.vagrantup.com/boxes/search
     * generic/debian10
     * ubuntu/trustycen64
     * centos/7

1. 仮想マシンの停止
   ```sh
   vagrant halt
   ```

1. 仮想マシンの破棄
   ```sh 
   vagrant destroy
   ```

## 開発用仮想マシン

1. 仮想マシンの作成
   ```sh
   cd $HOME/vagrant
   for m in madev9-amd64 madev10-amd64 ubuntu16-amd64 ubuntu18-amd64 ubuntu20-amd64; do 
     mkdir -p $m
     rm -f $m/Vagrantfile
     ln -s $HOME/malive/development/MateriAppsLive/vagrant/Vagrantfile.$m $m/Vagrantfile
   done
   ```

1. 仮想マシンの立ち上げとセットアップ
   ```sh
   cd $HOME/vagrant
   for m in madev9-amd64 madev10-amd64 ubuntu16-amd64 ubuntu18-amd64 ubuntu20-amd64; do 
     (cd $m && vagrant up)
   done
   ```

1. 仮想マシンの停止
   ```sh
   cd $HOME/vagrant
   for m in madev9-amd64 madev10-amd64 ubuntu16-amd64 ubuntu18-amd64 ubuntu20-amd64; do 
     (cd $m && vagrant halt)
   done
   ```

1. 仮想マシンの破棄
   ```sh
   cd $HOME/vagrant
   for m in madev9-amd64 madev10-amd64 ubuntu16-amd64 ubuntu18-amd64 ubuntu20-amd64; do 
     (cd $m && vagrant destroy -f)
   done

## Debian Liveの設定のひな形

```sh
git clone http://live.debian.net/git/live-images.git
```

live-images/images/lxde-desktop 中の auto と config ディレクトリをコピー