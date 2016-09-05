# Debian Live開発環境の整備

## 更新履歴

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

        $ VERSION=0.10.1
        $ open ~/Downloads/packer_${VERSION}_darwin_amd64.zip
        $ sudo mkdir -p /opt/packer-${VERSION}
        $ sudo cp ~/Downloads/packer /opt/packer-${VERSION}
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

        $ VERSION=1.8.5
        $ sudo yum -y install https://releases.hashicorp.com/vagrant/$VERSION/vagrant_${VERSION}_x86_64.rpm

3. Packer のインストール

        $ VERSION=0.10.1
        $ sudo mkdir -p /opt/packer-${VERSION}
        $ cd /opt/packer-${VERSION}
        $ sudo wget https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_linux_amd64.zip
        $ sudo unzip packer_${VERSION}_linux_amd64.zip
        $ sudo rm -f packer_${VERSION}_linux_amd64.zip
        $ sudo rm -f /opt/packer
        $ sudo ln -s packer-${VERSION} /opt/packer

   環境変数PATHに /opt/packer を追加

### Vagrant boxの作成

1. (初回のみ) https://github.com/boxcutter/debian を https://github.com/cmsi/boxcutter-debian に fork
2. (初回のみ) ローカル環境に clone

        $ cd $HOME/vagrant/development
        $ git clone git@github.com:cmsi/boxcutter-debian.git
        $ cd boxcutter-debian
        $ git remote add upstream git@github.com:boxcutter/debian.git

3. upstream のマージ

        $ cd $HOME/vagrant/development/boxcutter-debian
        $ git fetch upstream
        $ git checkout master
        $ git merge upstream/master
        $ git checkout malive
        $ git merge master

4. boxの作成

        $ cd $HOME/vagrant/development/boxcutter-debian
        $ git checkout malive
        $ git fetch
        $ git merge origin/malive
        $ packer build -only=virtualbox-iso -var-file=debian711.json debian.json
        $ packer build -only=virtualbox-iso -var-file=debian711-i386.json debian.json
        $ packer build -only=virtualbox-iso -var-file=debian85.json debian.json
        $ packer build -only=virtualbox-iso -var-file=debian85-i386.json debian.json

5. box の配置と取り込み

        $ cd $HOME/vagrant
        $ ln -s development/boxcutter-debian/box .
        $ vagrant box add debian711 box/virtualbox/debian711-nocm-0.1.0.box
        $ vagrant box add debian711 box/virtualbox/debian711-i386-nocm-0.1.0.box
        $ vagrant box add debian711 box/virtualbox/debian85-nocm-0.1.0.box
        $ vagrant box add debian711 box/virtualbox/debian85-i386-nocm-0.1.0.box

### 仮想マシンの操作

1. 仮想マシンの作成・立ち上げ・ログイン (Debian 7.11 amd64 の例)

        $ cd $HOME/vagrant
        $ mkdir madev711
        $ cd madev711
        $ cp $HOME/vagrant/development/MateriAppsLive/vagrant/Vagrantfile.madev711 Vagrantfile
        $ vagrant up
        $ vagrant ssh

2. 仮想マシンの停止

        $ vagrant halt

3. 仮想マシンの破棄

        $ vagrant destroy

## 仮想マシンの設定 (仮想マシン内で作業)

### 環境変数

    $ ln -s /development/MateriAppsLive/vagrant/dot.bash_profile $HOME/.bash_profile
    $ ln -s /development/MateriAppsLive/vagrant/dot.quiltrc $HOME/.quiltrc

## 以下は vagrant up の際に自動的に provision される

### live-buildと関連ツール

    $ sudo apt-get update
    $ sudo apt-get -y install live-build
    $ sudo apt-get -y install apt-cacher-ng
    $ sudo apt-get -y install cdbs debhelper devscripts quilt reprepro

### 開発環境

    $ sudo apt-get -y install build-essential cmake-curses-gui gfortran git libatlas-base-dev libboost-all-dev libfftw3-dev libhdf5-serial-dev -y libqt4-dev ltrace hdf5-tools openmpi-bin ruby subversion libsqlite3-dev liblapack-dev
    $ sudo apt-get -y install python-h5py python-numpy python-matplotlib python-scipy

### ドキュメント環境

    $ sudo apt-get -y install texlive-lang-cjk nkf

### markdown関連

    $ sudo apt-get -y install ruby1.9.1-dev
    $ sudo gem install github-markdown

### Debian Liveの設定のひな形

    $ git clone http://live.debian.net/git/live-images.git

  live-images/images/lxde-desktop 中の auto と config ディレクトリをコピー