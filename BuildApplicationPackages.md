# 各アプリケーションパッケージのビルド方法

[AkaiKKR](#akaikkr), [ALPS](#alps), [ERmod](#ermod), [feram](#feram), [materiappslive](#live), [vesta](#vesta)

## 各アプリケーションパッケージの GitHub リポジトリ

* AkaiKKR: https://github.com/cmsi/ma-akaikkr
* ALPS: https://github.com/cmsi/ma-alps
* BSA: https://github.com/cmsi/ma-bsa
* C-Tools: https://github.com/cmsi/ma-c-tools
* ERmod: https://github.com/cmsi/ma-ermod
* DSQSS: https://github.com/cmsi/ma-dsqss
* Feram: https://github.com/cmsi/ma-feram
* GAMESS Setup: https://github.com/cmsi/ma-gamess-setup
* HPhi: https://github.com/cmsi/ma-hphi
* MateriApps Keyring: https://github.com/cmsi/ma-materiapps-keyring
* MateriApps LIVE! Base: https://github.com/cmsi/ma-materiappslive
* OpenMX: https://github.com/cmsi/ma-openmx
* Paraview: https://github.com/cmsi/ma-paraview
* Paraview Wrapper: https://github.com/cmsi/ma-paraview-wrapper
* SMASH: https://github.com/cmsi/ma-smash
* TAPIOCA: https://github.com/cmsi/ma-tapioca
* VESTA: https://github.com/cmsi/ma-vesta
* VMD Setup: https://github.com/cmsi/ma-vmd-setup
* XCrysDen Wrapper: https://github.com/cmsi/ma-xcrysden-wrapper
* XTAPP: https://github.com/cmsi/ma-xtapp

## 下準備

```sh
sudo aptitude update
sudo aptitude full-upgrade
```
## パッケージのビルド方法

1. ソースファイルの準備

   各パッケージの README.md 参照

2. パッケージ名の設定

        PACKAGE=xxx

3. (リリース時のみ)

   1. changelog

             cd /development/ma-${PACKAGE}
             dch --release ""

   2. master ブランチへのマージとタグの作成

             git checkout master
             git merge develop
             git tag -a ...
             git push origin master develop ...
             git checkout develop

4. ビルドディレクトリの準備

        cd $HOME/build
        sh /development/ma-${PACKAGE}/setup.sh

5. パッケージのビルド

        cd $HOME/build
        sh /development/ma-${PACKAGE}/build.sh 2>&1 | tee build.log

6. パッケージへの署名

        cd $HOME/build
        debsign ${PACKAGE}_*.changes 

7. リポジトリへの登録

        cd $HOME/build
        sh /development/MateriAppsLive/repos/add_repo.sh ${PACKAGE}_*.changes

## <a name="akaikkr"></a>AkaiKKR (20140704-1)

```sh
cd $HOME/development/MateriAppsLive
git checkout akaikkr
cp $HOME/Debian/debian-sources/akaikkr_20130914.orig.tar.gz .
tar zxf ../akaikkr_20130914.orig.tar.gz
mv akaikkr_20130914.orig/* akaikkr
cd akaikkr
quilt push
dpkg-buildpackage -b
cd ..
sh $HOME/Debian/reprepro.sh akaikkr_20130914-1_*.changes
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

## <a name="feram"></a>feram (0.22.06へのアップデート)

```sh
cd development/MateriAppsLive
git checkout feram
wget -O - http://sourceforge.net/projects/loto/files/feram/feram-0.22.06/feram-0.22.06.tar.xz/download | xzcat | gzip -c > feram_0.22.06.orig.tar.gz
tar zxf feram_0.22.06.orig.tar.gz
mv feram-0.22.06/* feram
cd feram
dch -v 0.22.06-1 # debian/changelog を適宜修正
dpkg-buildpackage # make check に一時間以上かかる
cd ..
reprepro --ask-passphrase -Vb $HOME/apt include wheezy feram_0.22.06-1.dsc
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

## <a name="vesta"></a>VESTA

```sh
cd development/MateriAppsLive
git checkout vesta
cd vesta/debian
sh setup-amd64.sh (あるいは setup-i386.sh)
cd ..
dpkg-buildpackage
cd ..
sh ~/Debian/includedeb.sh vesta*.deb
```
