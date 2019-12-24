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
* [MateriAppsLive-ltx-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE!仮想ディスクイメージ(64bit版)
* [README.html](https://github.com/cmsi/MateriAppsLive/blob/master/ova/README.html) : このファイル
* [setup.pdf](https://github.com/cmsi/malive-tutorial/blob/master/setup/setup.pdf) : MateriApps LIVE!の設定
* [vbconfig.bat](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.bat), [vbconfig.command](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.command) : VirtualBox で不要なポップアップメニューを非表示にするためのスクリプト
* MD5SUM : チェックサム

## セットアップ

1. USBメモリの内容をハードディスクにコピー

   すべてのファイルをPC(デスクトップ等)にコピーする

1. VirtualBoxインストーラを起動し、VirtualBoxをインストール
2. MateriAppsLive-ltx-\*-amd64.ova をダブルクリックして仮想ディスクイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック
3. VirutalBoxの不要なポップアップメッセージを非表示にする
   * Windows: USBメモリからコピーした vbconfig.bat をダブルクリック
   * macOS: vbconfig.command をダブルクリック 。あるいはターミナルで以下を実行
     ```
     sh vbconfig.command
     ```
   * ポップアップを再度表示するには、VirtualBoxの「ヘルプ」メニューから「Reset All Warnings」
4. ホストOSとMateriApps LIVE!との間でファイルをやりとりするための設定を行う

   下記「[MateriApps LIVE! とのファイルのやりとり](#sharing)」を参照

5. Oracle VM VirtualBoxマネージャー画面で「MateriAppsLive」を選択し、「起動」
6. ログイン画面で以下の内容を入力してログイン
    * Login(ユーザ名): `user`
    * Password(パスワード): `live`

## <a name="sharing"></a>MateriApps LIVE! とのファイルのやりとり

1. ホストOSとの間でファイルをやりとりする
    1. Oracle VM VirtualBoxマネージャー画面で「MateriAppsLive」を選択し、「設定」
    2. 「共有フォルダー」タブを開き、右側の「+」(新規共有フォルダーを追加します)をクリック
    3. 「フォルダーのパス」の右側の「ｖ」をクリックし、「その他」を選択。共有したいフォルダーを選択する
    4. 「自動マウント」をチェックし、「OK」。
    5. 仮想マシンを起動(再起動)すると、3で選択したフォルダが、/media/sf_... の下に見える

2. USBフラッシュメモリを仮想マシンに接続する
    * VirtualBoxのUSBセットアップ: https://sites.google.com/site/owlnetvista/virtualpc200725

## 参考資料

* MateriApps LIVE!: FAQ よくある質問 https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: はじめの一歩 https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted
