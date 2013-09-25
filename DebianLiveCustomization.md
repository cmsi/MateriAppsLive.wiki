# Debian Liveのカスタマイズ内容

## システム設定

### Debian Packageの設定

* Proxyの設定
  auto/config中のlb configの引数に以下を追加

        --apt-http-proxy "http://localhost:3142"

* Mirro siteの設定
  auto/config中のlb configの引数に以下を追加

        --parent-mirror-bootstrap "http://ftp.jp.debian.org/debian/"
        --parent-mirror-binary "http://ftp.jp.debian.org/debian/"
        --mirror-bootstrap "http://ftp.jp.debian.org/debian/"
        --mirror-binary "http://ftp.jp.debian.org/debian/"
        --mirror-chroot "http://ftp.jp.debian.org/debian/"

* Archive areaの設定
  auto/config中のlb configの引数に以下を追加

        --archive-areas "main contrib non-free"

### バージョン番号の設定

* バージョン番号はmateriapps_versionで設定する. 例)

        1.0

* バージョン番号をSplashスクリーンに表示する. /etc/materiapps_versionに追加する

  auto/configの最後に以下の行を追加

        if test -f materiapps_version; then
          mkdir -p config/includes.chroot/etc
          cp -p materiapps_version config/includes.chroot/etc
          MATERIAPPS_VERSION=`cat materiapps_version`
          mv config/bootloaders/isolinux/splash.svg.in config/bootloaders/isolinux/splash.svg.in.orig
          sed -e "s|@MA_VERSION@|${MATERIAPPS_VERSION}|g" config/bootloaders/isolinux/splash.svg.in.orig > config/bootloaders/isolinux/splash.svg.in
        fi

  config/bootloaders/isolinux/splash.svg.in中の@MA_VERSION@が、materiapps_versionで指定したバージョン番号に置換される

## ユーザ環境設定

### ブラウザ

* ブラウザのホームページをMateriAppsに変更

  config/hooks/1000-iceweasel.chrootスクリプトに、/etc/iceweasel/profile/prefs.jsへのbrowser.startup.homepage属性の指定を追加する

### メニュー、デスクトップの設定

* デスクトップに"Install Debian ..."ショートカットを作成しないようにする

  auto/configを編集し, ブートパラメータに live-noconfig=debian-installer-launcher を追加 (参考: man 7 live-config)

        lb config noauto --bootappend-live "boot=live live-noconfig=debian-installer-launcher"

* (デスクトップにMateriAppsへのショートカットを作成)

  config/includes.chroot/etc/skel/Desktop/materiapps.desktopを作成する
 
