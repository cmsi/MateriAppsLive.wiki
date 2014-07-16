# 各アプリケーションパッケージのビルド方法

## 下準備

      sudo aptitude update
      sudo aptitude full-upgrade

## 必要パッケージのインストール

      sudo aptitude install cdbs debhelper
      sudo aptitude install build-essential cmake-curses-gui libhdf5-serial-dev libboost-all-dev libfftw3-dev python-h5py python-numpy python-matplotlib python-scipy gfortran openmpi-bin libsqlite3-dev liblapack-dev

## AkaiKKR (20140704-1)

    cd development/MateriAppsLive
    git checkout akaikkr
    cd $HOME
  
## ALPS (20140623-r7482)

1. source file package を作成し、$HOMEに配置・展開 (alps-20140623-r7482.tar.gz等)

    cd $HOME
    tar zxvf alps-20140623-r7482.tar.gz
    cp alps-20140623-r7482.tar.gz alps_20140623~r7482.orig.tar.gz

2. repository の config/debian/sid/changelog を修正 ($HOME/development/alps/config/debian/sid/changelog)
3. config/debian/sid を source file package の下の debian にコピー

    cd alps-20140623-r7482
    cp -rp $HOME/development/alps/config/debian/sid debian

4. dpkg-buildpackage -j4