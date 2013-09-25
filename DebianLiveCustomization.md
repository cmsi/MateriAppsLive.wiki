# Debian Liveからのカスタマイズ内容

### メニュー、デスクトップの設定

* デスクトップに"Install Debian ..."ショートカットを作成しないようにする

  auto/configを編集し, ブートパラメータに live-noconfig=debian-installer-launcher を追加 (参考: man 7 live-config)

          lb config noauto --bootappend-live "boot=live live-noconfig=debian-installer-launcher"
