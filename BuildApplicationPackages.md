# 各アプリケーションパッケージのビルド方法

[AkaiKKR](#akaikkr), [ALPS](#alps), [ERmod](#ermod), [feram](#feram), [materiappslive](#live)

## 下準備

```sh
sudo aptitude update
sudo aptitude full-upgrade
```

## 必要パッケージのインストール

```sh
sudo aptitude install cdbs debhelper devscripts
sudo aptitude install build-essential cmake-curses-gui libhdf5-serial-dev libboost-all-dev libfftw3-dev python-h5py python-numpy python-matplotlib python-scipy gfortran openmpi-bin libsqlite3-dev liblapack-dev
```

## <a name="akaikkr"></a>AkaiKKR (20140704-1)

```sh
cd $HOME/development/MateriAppsLive
git checkout akaikkr
cp $HOME/debian-sources/akaikkr_20130914.orig.tar.gz .
tar zxf ../akaikkr_20130914.orig.tar.gz
mv akaikkr_20130914.orig/* akaikkr
cd akaikkr
quilt push
dpkg-buildpackage
cd ..
reprepro --ask-passphrase -Vb $HOME/apt includedeb wheezy akaikkr_20130914-1_amd64.deb
```
 
## <a name="alps"></a>ALPS (20140623-r7482)

1. source file package を作成し、$HOMEに配置・展開 (alps-20140623-r7482.tar.gz等)

    ```sh
cd $HOME
tar zxf alps-20140623-r7482.tar.gz
cp alps-20140623-r7482.tar.gz alps_20140623~r7482.orig.tar.gz
```
2. repository の config/debian/sid/changelog を修正 ($HOME/development/alps/config/debian/sid/changelog)
3. config/debian/sid を source file package の下の debian にコピー

    ```sh
cd alps-20140623-r7482
cp -rp $HOME/development/alps/config/debian/sid debian
```
4. ビルド

    ```sh
dpkg-buildpackage -j4
cd ..
reprepro --ask-passphrase -Vb $HOME/apt include wheezy alps_20140623~r7482-1.dsc
```

## <a name="ermod"></a>ermod (0.2.4のビルド)

```sh
cd development/MateriAppsLive
git checkout ermod
cd $HOME
wget http://exa.phys.s.u-tokyo.ac.jp/archive/MateriApps/apt/pool/main/e/ermod/ermod_0.2.4.orig.tar.gz
tar zxf ermod_0.2.4.orig.tar.gz
cp -rp development/MateriAppsLive/ermod/debian ermod-0.2.4
cd ermod-0.2.4
dpkg-buildpackage
cd ..
reprepro --ask-passphrase -Vb $HOME/apt include wheezy ermod-0.2.4-1.dsc
```

## <a name="feram"></a>feram (0.22.04へのアップデート)

```sh
cd development/MateriAppsLive
git checkout feram
wget -O - http://sourceforge.net/projects/loto/files/feram/feram-0.22.04/feram-0.22.04.tar.xz/download | xzcat | gzip -c > feram_0.22.04.orig.tar.gz
tar zxf feram_0.22.04.orig.tar.gz
mv feram-0.22.04/* feram
cd feram
dch -v 0.22.04-1 # debian/changelog を適宜修正
dpkg-buildpackage # make check に一時間以上かかる
cd ..
reprepro --ask-passphrase -Vb $HOME/apt include wheezy feram_0.22.04-1.dsc
```

## <a name="xtapp"></a>xtapp

```sh
cd development/MateriAppsLive
git checkout xtapp
cd $HOME
wget http://exa.phys.s.u-tokyo.ac.jp/archive/MateriApps/apt/pool/main/x/xtapp/xtapp_140916.orig.tar.gz
rm -rf xtapp
tar zxf xtapp_140916.orig.tar.gz
cp -rp development/MateriAppsLive/xtapp/debian xtapp
cd xtapp
dpkg-buildpackage
cd ..
reprepro --ask-passphrase -Vb $HOME/apt include wheezy xtapp_140916-3_amd64.changes
```

## <a name="live"></a>materiappslive

```sh
cd development/MateriAppsLive.wiki
git fetch
git merge origin/master
cd development/MateriAppsLive
git checkout materiappslive
sh update.sh
dch -v YYYYMMDD-1 # debian/changelog を適宜修正
dpkg-buildpackage
cd ..
reprepro --ask-passphrase -Vb $HOME/apt include wheezy materiappslive_20140718-1_amd64.changes
```