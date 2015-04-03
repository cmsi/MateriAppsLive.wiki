# MateriApps LIVE! ltx版

本ドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ltx にあります。

MateriApps LIVE! ltx版は、通常の[MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)に日本語LaTeX環境を追加した VirtualBox仮想ディスクイメージです。計算物質科学アプリケーションのハンズオン環境としてだけでなく、UNIX (UNIXコマンド, ネットワーク, Emacs, Gnuplot)、LaTeX、プログラミング(C, C++, Fortran)などの実習環境として使うことも想定して製作・配布しています。

## USBに含まれるファイル

* VirtualBox-4.3.26-98988-OSX.dmg : Oracle VM VirtualBox インストーラ for Mac OS X
* VirtualBox-4.3.26-98988-Win.exe : Oracle VM VirtualBox インストーラ for Windows
* MateriAppsLive-ltx-1.6-x86_64.ova : VirtualBox仮想ディスクイメージ(64bit版)
* MateriAppsLive-ltx-1.6-i386.ova : VirtualBox仮想ディスクイメージ(32bit版)
* README.html : このファイル
* github.css : HTMLスタイルファイル

## セットアップ

1. Oracle VM VirtualBoxインストーラを起動し、インストール
2. MateriAppsLive-ltx-1.6-x86_64.ova をダブルクリックしてOVAイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック。(64bit版仮想ディスクイメージでうまくいかない場合には、32bit版 MateriAppsLive-ltx-1.6-i386.ova を試してみてください)
4. インポート完了後、「起動」
5. ユーザ名: user パスワード: live でログインする

## ホストOS (Mac OS X あるいは Windows)と MateriApps LIVE! との間でファイルをやりとりする

1. Oracle VM VirtualBoxマネージャーで MateriAppsLive を選択し、「設定」
2. 「共有フォルダー」タブを開き、右側の「+」(新規共有フォルダーを追加します)をクリック
3. 「フォルダーのパス」の右側の「ｖ」をクリックし、「その他」を選択。共有したいフォルダーを選択する
4. 「自動マウント」「永続化する」をチェックし、「OK」。
5. 仮想マシンを起動(再起動)すると、3で選択したフォルダが、/mnt/sf_... の下に見える (...の箇所は、ホストOSのフォルダー名)

## 参考資料

* MateriApps LIVE!はじめの一歩 https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted
* Tips for using MateriApps LIVE! https://github.com/cmsi/MateriAppsLive/wiki/tips
* MateriApps - 物質科学シミュレーションのポータルサイト http://ma.cms-initiative.jp/ja