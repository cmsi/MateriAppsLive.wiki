## VirutalBox で MateriApps LIVE! を使う方法

1. MateriApps LIVE!のUSBイメージをハードディスクにダウンロードしておく
2. https://www.virtualbox.org/wiki/Downloads から最新の「VirtualBox」をダウンロード・インストール
3. VirtualBoxを起動
4. VirutalBoxマネージャーで「新規」をクリック。名前「Debian Live」、タイプ「Linux」、バージョン「Debian (64bit)」、メモリ容量1G程度、「仮想ハードディスクを追加しない」を選択し、「作成」。警告は無視する
5. VirtualBoxマネージャーで「Debian Live」を選択し「起動」。仮想光学ドライブとしてUSBイメージを選択して起動する

* 64bitマシンなのに、VirtualBoxで64bit OSが選択できない ⇒ BIOSで仮想化機能をONにする (参考: http://acball.hatenablog.com/entry/2013/11/05/205712)