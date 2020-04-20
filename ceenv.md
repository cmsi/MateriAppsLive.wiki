# ceenv (Computer Experiment Environment)

\[[English](ceenv-en)/日本語\]

本ドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/ceenv にあります。

* ceenvとは?

    [ceenv (Computer Experiment Environment)](https://github.com/cmsi/MateriAppsLive/wiki/ceenv)は、VirtualBox上で動作するコンピュータ実習のための仮想マシンです。UNIX全般(UNIXコマンド, ネットワーク, Emacs, Gnuplot)やプログラミング(C, C++, Fortran, Python2/3, MPI, OpenMP, BLAS/LAPACKなど)の実習に必要な環境一式が一つのVirtualBox仮想ディスクイメージに収められており、VirtualBoxにインポートするだけですぐに使い始めることができます。

* [VirtualBox](https://www.virtualbox.org)とは?

    オープンソースの仮想化ソフトウェア。macOSやWindowsなどの、既存のオペレーティングシステム(ホストOS)の上で、別のOS (ゲストOS)を実行することができます。サポートされるホストOSはLinux、macOS、Windows、Solaris。ゲストOSとしては、FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、macOS、Solarisなど、x86/x64アーキテクチャのOSであれば基本的には動作します。GNU General Public License (GPL) Version2の下で公開・配布されています。

* ceenvと[MateriApps LIVE!](https://cmsi.github.io/MateriAppsLive/)との関係

    MateriApps LIVE!は、ceenvを基礎としてその上にさまざまな計算物質科学アプリケーションや可視化ツールがあらかじめインストールされたVirtualBox仮想マシン環境です。VirtualBoxにインポートするだけで、第一原理計算、分子動力学計算や有効模型計算など、さまざまな計算物質科学シミュレーションをすぐに始めることができます。MateriApps LIVE!に収録されている計算物質科学アプリケーションは全てDebianパッケージとして公開されており、簡単にceenvにインストールして実行できます。

## 必要なファイル

* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Downloads) (Windows用) あるいは [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Downloads) (macOS用): VirtualBoxインストーラ (110-130MB)
* [ceenv-\*-amd64.ova](https://sourceforge.net/projects/ceenv/files) : ceenv仮想ディスクイメージ (1.5GB)
* [vbconfig.bat](https://sourceforge.net/projects/materiappslive/files/Debian/scripts/vbconfig.bat) (Windows用) あるいは [vbconfig.command](https://sourceforge.net/projects/materiappslive/files/Debian/scripts/vbconfig.command) (macOS用): VirtualBox で不要なポップアップメニューを非表示にするためのスクリプト (100B)
* 32bit版 Windowsの場合には、[VirtualBox-5.2.\*-\*-Win.exe](https://www.virtualbox.org/wiki/Downloads)と[ceenv-\*-i386.ova](https://sourceforge.net/projects/ceenv/files)をダウンロードしてください

## セットアップ

1. 上記のファイルをダウンロード
1. VirtualBoxインストーラを起動し、VirtualBoxをインストール
1. ceenv-\*-amd64.ova をダブルクリックして仮想ディスクイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック
1. VirutalBoxの不要なポップアップメッセージを非表示にする
   * Windows: vbconfig.bat をダブルクリック
   * macOS: vbconfig.command をダブルクリック 。あるいはターミナルで ```sh vbconfig.command``` を実行
   * ポップアップを再度表示するには、VirtualBoxの「ヘルプ」メニューから「Reset All Warnings」

## スタート

1. VirtualBoxを起動
1. VirtualBoxマネージャー画面で「ceenv」を選択し、「起動」
1. ログイン画面で以下の内容を入力してログイン
    * Login(ユーザ名): `user`
    * Password(パスワード): `live`
1. ターミナルウィンドウを開く
    * 左下の「スタートメニュー」⇒「System Tools」⇒「LXTerminal」

## Tips

* コピー & ペースト: ホストOSでPDFファイルからコピーした文字列を、仮想マシンの端末でペーストする方法
  * 端末上で右クリック ⇒「Paste」(あるいは「shift + control + V」)
  * 文字列のコピーは、右クリック ⇒「Copy」(あるいは「shift + control + C」)
* 日本語キーボードの使用: 日本語キーボード(「@」が「P」の右にあるタイプ)で正しく記号を入力する方法
  * 「スタートメニュー」⇒「System Tools」⇒「Switch to Japanese KeyboardLayout」 (あるいはターミナルで「setxkbmap -layout jp」を実行)
  * 「@」が正しく入力できることを確認
* ウインドウの文字を大きく(小さく)したい
  * ホストOSの「ビュー」メニュー ⇒「仮想スクリーン 1」⇒ Scaleを変更
* ISOイメージファイル(*.iso)の中身を仮想マシンから参照する
  * 仮想マシンウインドウの枠の下にあるCD-ROMのアイコンをクリック、
  * 「Choose disk image...」を選択し、ISOイメージファイルを開く • ISOイメージファイルの中身が、/media/cdrom0 の下に見える
* ホストOSと仮想マシン間のファイル共有
  * VirtualBox マネージャー画面で ceenv-* を選択し「設定」
  * 「共有フォルダー」タブを開き、右側の「+」をクリック
  * 「フォルダーのパス」の右側の「v」マークをクリックし、「その他」を選択。さきほどUSBメモリからコピーしたフォルダーを選択する
  * 「自動マウント」をチェックし「OK」⇒ さらに「OK」
  * 仮想マシンを再起動。上で選択したフォルダが、/media/sf_... の下に見える
* USBメモリを仮想マシンに接続する
  * VirtualBoxのUSBセットアップ: https://sites.google.com/site/owlnetvista/virtualpc200725

## 参考資料

* MateriApps LIVE!: FAQ よくある質問 https://github.com/cmsi/MateriAppsLive/wiki/FAQ