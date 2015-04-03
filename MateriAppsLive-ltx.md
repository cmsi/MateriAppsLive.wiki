# MateriApps LIVE! ltx版

本ドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ltx にあります。

MateriApps LIVE! ltx版は、通常の[MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)に日本語LaTeX環境を追加した VirtualBox仮想ディスクイメージです。計算物質科学アプリケーションのハンズオン環境としてだけでなく、UNIX全般(UNIXコマンド, ネットワーク, Emacs, Gnuplot)、LaTeX、プログラミング(C, C++, Fortran)などの実習環境として使うことも想定して製作・配布しています。

 * MateriAppsとは?

    日本国内において、計算物質科学シミュレーションのための、高性能・高精度な手法・ソフトウェアが数多く開発されています。しかしながら、実験家・企業研究者にその存在が伝わっておらず、主として海外製の公開ソフトウェア・商用ソフトウェアが使われているのが現状です。物質科学シミュレーションのポータルサイトMateriAppsでは、これまでにあまり知られていなかった国内外で開発された物質科学アプリケーション、あるいは今後開発されるアプリケーションを紹介しています。特に、公開されているソフトウェアについては、充実したマニュアル・チュートリアルなど、利用者が直接ダウンロードして気軽に試すことのできる環境を提供しています。

 * MateriApps LIVE!とは?

    公開ソフトウェアを試そうとしたとき、ソフトウェアのインストールそのものが大きな障害となっているのも事実です。CMSIでは、国内の代表的なスーパーコンピュータへの代表的なアプリケーションのインストールなども進めていますが、必ずしも全ての人々がそのような環境を利用できるわけではありません。MateriApps LIVE!は、手持ちのノートPCなどを用いて、気軽に計算物質科学アプリケーションを試せる環境を提供します。MateriAppsアプリケーション、OS (Debian GNU/Linux)、エディタ、可視化ツールなど、チュートリアルを始めるのに必要な環境が全て一つのイメージファイルに収められており、USBメモリや仮想マシンからブートするだけで簡単に使うことができます。

 * VirtualBox とは?

    オープンソースの仮想化ソフトウェア。Mac OS XやWindowsなどの、既存のオペレーティングシステム(ホストOS)の上で、別のOS (ゲストOS)を実行することができる。サポートされるホストOSはLinux、Mac OS X、Windows、Solaris。ゲストOSとしては、FreeBSD、Linux、OpenBSD、OS/2 Warp、Windows、Mac OS X、Solarisなど、x86/x64アーキテクチャのOSであれば基本的には動作する。GNU General Public License (GPL) Version2の下で公開・配布されている。

## USBに含まれるファイル

* VirtualBox-\*-OSX.dmg : [VirtualBox](https://www.virtualbox.org)インストーラ for Mac OS X
* VirtualBox-\*-Win.exe : [VirtualBox](https://www.virtualbox.org)インストーラ for Windows
* MateriAppsLive-ltx-\*-x86_64.ova : VirtualBox仮想ディスクイメージ(64bit版)
* MateriAppsLive-ltx-\*-i386.ova : VirtualBox仮想ディスクイメージ(32bit版)
* README.html : このファイル
* github.css : HTMLスタイルファイル

## セットアップ

1. VirtualBoxインストーラを起動し、VirtualBoxをインストール
2. MateriAppsLive-ltx-\*-x86_64.ova をダブルクリックしてOVAイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック。(64bit版仮想ディスクイメージでうまくいかない場合には、32bit版 MateriAppsLive-ltx-\*-i386.ova を試してみてください)
4. インポート完了後、「起動」ボタンを押す
5. ログイン画面で以下の内容を入力してログイン
    * Login(ユーザ名): `user`
    * Password(パスワード): `live`

## 終了の方法

1. 画面右下の赤いボタンをクリックしたのち、「Shutdown」ボタンを押す

## ホストOS (Mac OS X あるいは Windows)と MateriApps LIVE! との間でファイルをやりとりする

1. VirtualBoxマネージャーWindowを開き、MateriAppsLive を選択、「設定」をクリック
2. 「共有フォルダー」タブを開き、右側の「+」(新規共有フォルダーを追加します)をクリック
3. 「フォルダーのパス」の右側の「ｖ」をクリックし、「その他」を選択。共有したいフォルダーを選択する
4. 「自動マウント」「永続化する」をチェックし、「OK」をクリック
5. 仮想マシンを起動(再起動)すると、3で選択したフォルダが、/media/sf_... の下に見える (...の箇所は、ホストOSのフォルダー名)

## 日本語入力の方法

1. 適当なアプリケーションを起動(leafpad等)する
2. 画面右下の CPU Usage Monitor グラフのすぐ右にあるアイコンをクリックして、出現したメニューから Mozc をクリック
3. Shift+space (もしくは、半角/全角キー)で日本語入力/英語入力を切り替えられる

## 参考資料

* MateriApps LIVE!はじめの一歩 https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted
* Tips for using MateriApps LIVE! https://github.com/cmsi/MateriAppsLive/wiki/tips
* MateriApps - 物質科学シミュレーションのポータルサイト http://ma.cms-initiative.jp/ja
* VirtualBox https://www.virtualbox.org