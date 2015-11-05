# MateriApps LIVE! OVA Version

\[English/[日本語](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova)\]

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova-en.

MateriApps LIVE! OVA version is a virtual disk image of [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/) for VirtualBox. It is being developed and distributed as a hands-on environment of materials science application programs and also as a training environment of UNIX (UNIX commands, network, Emacs, Gnuplot), programming language (C, C++, Fortran), etc.

 * What's [MateriApps](http://ma.cms-initiative.jp)?

    A number of high-performance and high-precision application software for computational materials science simulation have been developed in Japan.  The experimentalists and researchers in the private companies, however, don't even know the existence of such applications, and are mainly using open-source software from abroad or commercial software.  <a href="http://ma.cms-initiative.jp">MateriApps</a>, a portal site of materials science simulation, is introducing the features and characteristics of various materials science simulation programs that have not been known widely or that are being developed in years to come.

 * What's [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)?

    In the meantime, when trying to try out open-source software, installation of software itself often becomes a serious obstacle.  MateriApps LIVE! offers an environment where one can try out computational materials science simulation freely, using a notebook PC, etc. All environment required to begin tutorials, such as MateriApps applications, OS (Debian GNU/Linux), editors, and visualization tools, is provided in a USB memory stick.

 * What's [VirtualBox](https://www.virtualbox.org)?

    VirtualBox is an open-source virtualizer. 。Mac OS XやWindowsなどの、既存のオペレーティングシステム(ホストOS)の上で、別のOS (ゲストOS)を実行することができます。サポートされるホストOSはLinux、Mac OS X、Windows、Solaris。ゲストOSとしては、FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、Mac OS X、Solarisなど、x86/x64アーキテクチャのOSであれば基本的には動作します。GNU General Public License (GPL) Version2の下で公開・配布されています。

## USBに含まれるファイル

* VirtualBox-\*-OSX.dmg : VirtualBoxインストーラ for Mac OS X
* VirtualBox-\*-Win.exe : VirtualBoxインストーラ for Windows
* MateriAppsLive-\*-x86_64.ova : VirtualBox仮想ディスクイメージ(64bit版)
* MateriAppsLive-\*-i386.ova : VirtualBox仮想ディスクイメージ(32bit版)
* README.html : このファイル
* vbconfig.\* : VirtualBox で不要なポップアップメニューを非表示にするためのスクリプト。Windows では vbconfig.bat、Mac OS X では vbconfig.command をダブルクリック。ポップアップを再度表示するには、VirtualBox の「ヘルプ」メニュー ⇒「Reset All Warnings」

## セットアップ

1. VirtualBoxインストーラを起動し、VirtualBoxをインストール
2. MateriAppsLive-\*-x86_64.ova をダブルクリックしてOVAイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック。(64bit版仮想ディスクイメージでうまくいかない場合には、32bit版 MateriAppsLive-\*-i386.ova を試してみてください)
4. インポート完了後、「起動」ボタンを押す
5. ログイン画面で以下の内容を入力してログイン
    * Login(ユーザ名): `user`
    * Password(パスワード): `live`

## ホストOS (Mac OS X あるいは Windows)と MateriApps LIVE! との間でファイルをやりとりする

1. ホストOSとの間でファイルをやりとりする
    1. Oracle VM VirtualBoxマネージャーで MateriAppsLive を選択し、「設定」
    2. 「共有フォルダー」タブを開き、右側の「+」(新規共有フォルダーを追加します)をクリック
    3. 「フォルダーのパス」の右側の「ｖ」をクリックし、「その他」を選択。共有したいフォルダーを選択する
    4. 「自動マウント」をチェックし、「OK」。
    5. 仮想マシンを起動(再起動)すると、3で選択したフォルダが、/mnt/sf_... の下に見える

2. USBフラッシュメモリを仮想マシンに接続する
    * VirtualBoxのUSBセットアップ: https://sites.google.com/site/owlnetvista/virtualpc200725

## 参考資料

* MateriApps LIVE!: FAQ よくある質問 https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: はじめの一歩 https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted