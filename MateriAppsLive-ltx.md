# MateriApps LIVE! LTX版

\[[English](MateriAppsLive-ltx-en)/日本語\]

本ドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ltx にあります。

MateriApps LIVE! LTX版は、通常の[MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/) VirtualBox版に日本語LaTeX環境を追加したVirtualBox仮想ディスクイメージです。計算物質科学アプリケーションのハンズオン環境としてだけでなく、UNIX全般(UNIXコマンド, ネットワーク, Emacs, Gnuplot)、LaTeX、プログラミング(C, C++, Fortran)などの実習環境として使うことも想定して製作・配布しています。

 * [MateriApps](http://ma.cms-initiative.jp)とは?

    日本国内において、計算物質科学シミュレーションのための、高性能・高精度な手法・ソフトウェアが数多く開発されています。しかしながら、実験家・企業研究者にその存在が伝わっておらず、主として海外製の公開ソフトウェア・商用ソフトウェアが使われているのが現状です。物質科学シミュレーションのポータルサイトMateriAppsでは、これまでにあまり知られていなかった国内外で開発された物質科学アプリケーション、あるいは今後開発されるアプリケーションを紹介しています。

 * [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)とは?

    公開ソフトウェアを試そうとしたとき、ソフトウェアのインストールそのものが大きな障害となっているのも事実です。MateriApps LIVE!は、手持ちのノートPCなどを用いて、気軽に計算物質科学アプリケーションを試せる環境を提供します。MateriAppsアプリケーション、OS (Debian GNU/Linux)、エディタ、可視化ツールなど、チュートリアルを始めるのに必要な環境が全て一つのイメージファイルに収められており、USBメモリや仮想マシンからブートするだけで簡単に使うことができます。

 * [VirtualBox](https://www.virtualbox.org)とは?

    オープンソースの仮想化ソフトウェア。Mac OS XやWindowsなどの、既存のオペレーティングシステム(ホストOS)の上で、別のOS (ゲストOS)を実行することができます。サポートされるホストOSはLinux、Mac OS X、Windows、Solaris。ゲストOSとしては、FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、Mac OS X、Solarisなど、x86/x64アーキテクチャのOSであれば基本的には動作します。GNU General Public License (GPL) Version2の下で公開・配布されています。

## USBメモリに含まれるファイル

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBoxインストーラ for macOS (バージョン5)
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBoxインストーラ for Windows (バージョン5)
* [MateriAppsLive-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE!仮想ディスクイメージ(64bit版)
* [README.html](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ltx) : MateriApps LIVE! VirtualBox版について
* [setup.pdf](https://github.com/cmsi/malive-tutorial/raw/master/setup/setup.pdf) : MateriApps LIVE!の設定
* [vbconfig.bat](https://sourceforge.net/projects/materiappslive/files/Debian/scripts/vbconfig.bat), [vbconfig.command](https://sourceforge.net/projects/materiappslive/files/Debian/scripts/vbconfig.command) : VirtualBox で不要なポップアップメニューを非表示にするためのスクリプト
* MD5SUM : チェックサム
* その他、講習会などで用いるサンプルファイル(*.tar.gz, *.zip, *.isoなど)が含まれています

## セットアップ

1. USBメモリの内容をハードディスクにコピー

   すべてのファイルをPC(デスクトップ等)にコピーする

1. VirtualBoxインストーラを起動し、VirtualBoxをインストール
2. MateriAppsLive-\*-amd64.ova をダブルクリックして仮想ディスクイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック
3. VirutalBoxの不要なポップアップメッセージを非表示にする
   * Windows: USBメモリからコピーした vbconfig.bat をダブルクリック
   * macOS: vbconfig.command をダブルクリック 。あるいはターミナルで以下を実行
     ```
     sh vbconfig.command
     ```
   * ポップアップを再度表示するには、VirtualBoxの「ヘルプ」メニューから「Reset All Warnings」
4. Oracle VM VirtualBoxマネージャー画面で「MateriAppsLive」を選択し、「起動」
5. ログイン画面で以下の内容を入力してログイン
    * Login(ユーザ名): `user`
    * Password(パスワード): `live`

## <a name="sharing"></a>MateriApps LIVE! とのファイルのやりとり

1. ISOイメージファイル(*.iso)の中身を仮想マシンから参照する
    1. 仮想マシンウインドウの枠の下にあるCD-ROMのアイコンをクリック、「Choose disk image...」を選択し、ISOイメージファイルを開く
    2. ISOイメージファイルの中身が、/media/cdrom0 の下に見える

2. ホストOSと仮想マシン間のファイル共有
    1. VirtualBox マネージャー画面で MateriAppsLive-* を選択し「設定」
    2. 「共有フォルダー」タブを開き、右側の「+」(新規共有フォルダーを追加します)をクリック
    3. 「フォルダーのパス」の右側の「ｖ」マークをクリックし、「その他」を選択。さきほどUSBメモリからコピーしたフォルダーを選択する
    4. 「自動マウント」をチェックし「OK」⇒ さらに「OK」
    5. 仮想マシンを再起動すると、上で選択したフォルダが、/media/sf_... の下に見える

3. USBメモリを仮想マシンに接続する
    * VirtualBoxのUSBセットアップ: https://sites.google.com/site/owlnetvista/virtualpc200725

## 参考資料

* MateriApps LIVE!: FAQ よくある質問 https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: はじめの一歩 https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted
