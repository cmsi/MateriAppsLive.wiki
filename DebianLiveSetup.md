# Debian Live開発・テスト環境の整備

## 更新履歴

### 2017/04/11

- VirtualBox 5.0.36にダウングレード (CentOS) 
  - 参考: https://www.virtualbox.org/ticket/16063
- Vagrant 1.9.3でvagrant box addが上手く動かない問題を解決する手順を追加 (CentOS)

### 2017/04/10

- VirtualBox 5.1.18にアップデート (Mac, CentOS)
- Vagrant 1.9.3にアップデート (Mac, CentOS)
- Packer 1.0.0にアップデート (Mac, CentOS)
- debian8 を8.7.1にアップデート
- スクリプトをboxcutter-debianからMateriAppsLive/vagrant-boxに移動
- vagrant box名をdebian8-amd64-8.7.1等に変更

### 2017/02/28

- VirtualBox 5.1.14にアップデート (Mac, CentOS)
- Vagrant 1.9.1にアップデート (Mac, CentOS)
- Packer 0.12.2にアップデート (Mac, CentOS)
- debian87, debian87-i386 vagrant box を作成

### 2016/08/01

- VirtualBox 5.0.26にアップデート (Mac, CentOS)
- Vagrant 1.8.5にアップデート (Mac, CentOS)
- Packer 0.10.1にアップデート (Mac, CentOS)
- debian711, debian711-i386, debian85, debian85-i386 vagrant box を作成

## ディレクトリ構造

* $HOME/vagrant 以下に仮想マシン、git リポジトリ、共有フォルダ等一式を置く
* $HOME/vagrant/development 以下に、https://github.com/cmsi/MateriAppsLive https://github.com/cmsi/ma-alps 等の git リポジトリ一式を clone して仮想マシンと共有
* $HOME/vagrant/data を生成物の共有に使用

## Debian仮想環境の準備

### VirtualBox, Vagrant, Packerのインストール (Mac OS X)

1. VirtualBox のインストール https://www.virtualbox.org/wiki/Downloads
2. Vagrant のインストール https://www.vagrantup.com/downloads.html
3. Packer のインストール https://www.packer.io/downloads.html

       $ VERSION=1.0.0
       $ open $HOME/Downloads/packer_${VERSION}_darwin_amd64.zip
       $ sudo mkdir -p /opt/packer-${VERSION}
       $ sudo cp $HOME/Downloads/packer /opt/packer-${VERSION}
       $ sudo rm -f /opt/packer
       $ sudo ln -s packer-${VERSION} /opt/packer

   環境変数PATHに /opt/packer を追加

### VirtualBox, Vagrant, Packerのインストール (CentOS)

1. VirtualBox のインストール (参考資料: https://wiki.centos.org/HowTos/Virtualization/VirtualBox)

       $ cd /etc/yum.repos.d
       $ sudo wget http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo
       $ sudo yum -y install dkms
       $ sudo yum -y install VirtualBox-5.0
       $ sudo usermod -a -G vboxusers username

2. Vagrant のインストール

       $ VERSION=1.9.3
       $ sudo yum -y install https://releases.hashicorp.com/vagrant/$VERSION/vagrant_${VERSION}_x86_64.rpm

   vagrant box add時にエラーが出るのを防ぐため、以下を実行

       $ sudo cp -p /usr/bin/curl /opt/vagrant/embedded/bin/curl 

3. Packer のインストール

       $ VERSION=1.0.0
       $ sudo mkdir -p /opt/packer-${VERSION}
       $ cd /opt/packer-${VERSION}
       $ sudo wget https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_linux_amd64.zip
       $ sudo unzip packer_${VERSION}_linux_amd64.zip
       $ sudo rm -f packer_${VERSION}_linux_amd64.zip
       $ sudo rm -f /opt/packer
       $ sudo ln -s packer-${VERSION} /opt/packer

   環境変数PATHに /opt/packer を追加

### Vagrant boxの作成

1. boxの作成

       $ cd $HOME/vagrant/development/MateriAppsLive/vagrant-box
       $ sh build-debian7-amd64.sh
       $ sh build-debian7-i386.sh
       $ sh build-debian8-amd64.sh
       $ sh build-debian8-i386.sh

2. box の SourceForge へのアップロード

       $ cd $HOME/vagrant/development/MateriAppsLive/vagrant-box
       $ rsync -avP -e ssh box/virtualbox/debian*.box frs.sourceforge.net:/home/frs/project/materiappslive/Debian/box/
       $ rm -f box

3. box の vagrant への取り込み

       $ vagrant box add debian7-amd64 https://sourceforge.net/projects/materiappslive/files/Debian/box/debian8-amd64-7.11.0.box
       $ vagrant box add debian7-i386 https://sourceforge.net/projects/materiappslive/files/Debian/box/debian8-i386-7.11.0.box
       $ vagrant box add debian8-amd64 https://sourceforge.net/projects/materiappslive/files/Debian/box/debian8-amd64-8.7.1.box
       $ vagrant box add debian8-i386 https://sourceforge.net/projects/materiappslive/files/Debian/box/debian8-i386-8.7.1.box

## テスト用仮想マシン

1. 仮想マシンの作成・立ち上げ・ログイン (Debian 8 amd64 の例)

       $ cd $HOME/vagrant
       $ mkdir debian8-amd64
       $ cd debian8-amd64
       $ vagrant init debian8-amd64
       $ vagrant up
       $ vagrant ssh

2. 仮想マシンの停止

       $ vagrant halt

3. 仮想マシンの破棄

       $ vagrant destroy

## 開発用仮想マシン

1. 仮想マシンの作成・立ち上げ (Debian 8 amd64 の例)

       $ cd $HOME/vagrant
       $ mkdir madev8-amd64
       $ cd madev8-amd64
       $ cp $HOME/vagrant/development/MateriAppsLive/vagrant/Vagrantfile.madev8 Vagrantfile
       $ vagrant up

2. 仮想マシンの設定 (仮想マシン内で作業)

       $ ln -s /development/MateriAppsLive/vagrant/dot.bash_profile $HOME/.bash_profile
       $ ln -s /development/MateriAppsLive/vagrant/dot.quiltrc $HOME/.quiltrc

## 参考: 開発環境の以下は vagrant up の際に自動的に provision される

1. live-buildと関連ツール

       $ sudo apt-get update
       $ sudo apt-get -y install live-build apt-cacher-ng
       $ sudo apt-get -y install cdbs devscripts quilt reprepro cmake

2. 開発環境

       $ sudo apt-get -y install gfortran mpi-default-dev
       $ sudo apt-get -y install libboost-all-dev libhdf5-serial-dev libsqlite3-dev liblapack-dev libfftw3-dev
       $ sudo apt-get -y install python-matplotlib

3. ドキュメント環境

       $ sudo apt-get -y --no-install-recommends install texlive-lang-cjk nkf

4. markdown関連

       $ sudo apt-get -y install ruby1.9.1-dev
       $ sudo gem install github-markdown

5. タイムゾーンの設定

       $ cp -fp /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
       $ echo 'Asia/Tokyo' > /etc/timezone

## Debian Liveの設定のひな形

    $ git clone http://live.debian.net/git/live-images.git

live-images/images/lxde-desktop 中の auto と config ディレクトリをコピー