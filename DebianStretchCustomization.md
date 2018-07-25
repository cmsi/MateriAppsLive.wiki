# Debian Stretch のカスタマイズ内容

## スタートアップ

* Grubのバックグラウンドの変更
  * デフォルトは```/usr/share/images/desktop-base/desktop-grub.png```
  * tga形式、640x480のファイルを作成、```/etc/malive/grub.tga```に配置
  * /etc/default/grubに以下の行を追加
    ```
    GRUB_BACKGROUND="/etc/malive/grub.tga"
    ```

## ログイン画面

* バックグラウンド
  


  * ファイルがうまく読み込めない場合には、
```/var/log/lightdm/seat0-greeter.log```にエラーメッセージが出力される


