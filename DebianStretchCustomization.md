# Debian Stretch のカスタマイズ内容

## スタートアップ

* Grubのバックグラウンドの変更
  * デフォルトは/usr/share/images/desktop-base/desktop-grub.png
  * /etc/default/grubに以下の行を追加
    ```
    GRUB_BACKGROUND="/etc/malive/grub.tga"
    ```
