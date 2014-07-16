# 各アプリケーションパッケージのビルド方法

## 下準備

    sudo aptitude update
    sudo aptitude full-upgrade

## 必要パッケージのインストール

    sudo aptitude install cdbs debhelper devscripts
    sudo aptitude install build-essential cmake-curses-gui libhdf5-serial-dev libboost-all-dev libfftw3-dev python-h5py python-numpy python-matplotlib python-scipy gfortran openmpi-bin libsqlite3-dev liblapack-dev

## AkaiKKR (20140704-1)

    cd $HOME/development/MateriAppsLive
    git checkout akaikkr
    cp $HOME/debian-sources/akaikkr_20130914.orig.tar.gz .
    tar zxvf ../akaikkr_20130914.orig.tar.gz
    mv akaikkr_20130914.orig/* akaikkr
    cd akaikkr
    quilt push
    dpkg-buildpackage
    cd ..
    reprepro --ask-passphrase -Vb $HOME/apt includedeb wheezy akaikkr_20130914-1_amd64.deb
  
## ALPS (20140623-r7482)

1. source file package を作成し、$HOMEに配置・展開 (alps-20140623-r7482.tar.gz等)

        cd $HOME
        tar zxvf alps-20140623-r7482.tar.gz
        cp alps-20140623-r7482.tar.gz alps_20140623~r7482.orig.tar.gz
2. repository の config/debian/sid/changelog を修正 ($HOME/development/alps/config/debian/sid/changelog)
3. config/debian/sid を source file package の下の debian にコピー

        cd alps-20140623-r7482
        cp -rp $HOME/development/alps/config/debian/sid debian
4. ビルド

        dpkg-buildpackage -j4
        cd ..
        reprepro --ask-passphrase -Vb $HOME/apt include wheezy alps_20140623~r7482-1.dsc