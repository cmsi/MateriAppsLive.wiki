## VirutalBox で MateriApps LIVE! を使う方法

### OVA (Open Virtualization Format)イメージを使う方法

1. https://www.virtualbox.org/wiki/Downloads から最新の「VirtualBox」をダウンロード・インストール
2. MateriApps LIVE!のOVAイメージ(*.ova)をハードディスクにダウンロードする
3. ダブルクリックしてOVAイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック
4. インポート完了後、「起動」
5. ユーザ名: user パスワード: live でログインする

### ISOイメージを使う方法

1. https://www.virtualbox.org/wiki/Downloads から最新の「VirtualBox」をダウンロード・インストール
2. MateriApps LIVE!のUSBイメージ(*.hybrid.iso)をハードディスクにダウンロードする
3. VirtualBoxを起動
4. VirutalBoxマネージャーで「新規」をクリック。名前「MateriApps LIVE!」、タイプ「Linux」、バージョン「Debian (64bit)」、メモリ容量1G程度、「仮想ハードディスクを追加しない」を選択し、「作成」。警告は無視する
5. VirtualBoxマネージャーで「MateriApps LIVE!」を選択し「起動」。仮想光学ドライブとしてUSBイメージを選択して起動する

* 64bitマシンなのに、VirtualBoxで64bit OSが選択できない ⇒ BIOSで仮想化機能をONにする (参考: http://acball.hatenablog.com/entry/2013/11/05/205712)