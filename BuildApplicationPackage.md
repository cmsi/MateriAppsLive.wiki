# 各アプリケーションパッケージのビルド方法

## 下準備

sudo aptitude update
sudo aptitude full-upgrade

## 必要パッケージのインストール

sudo aptitude install cdbs debhelper
sudo aptitude install build-essential cmake-curses-gui libhdf5-serial-dev libboost-all-dev libfftw3-dev python-h5py python-numpy python-matplotlib python-scipy gfortran openmpi-bin libsqlite3-dev liblapack-dev

## ALPS

1. source file package を作成 (alps-20140301-r7368等)
2. repository の config/debian/sid/changelog を修正
3. config/debian/sid を source file package の下の debian にコピー
4. dpkg-buildpackage -j4
