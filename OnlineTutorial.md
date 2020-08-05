# Web講習会(オンラインチュートリアル)のための準備

通常の講習会では、VirtualBoxやMateriApps LIVE!一式の入ったUSBメモリを当日配布していますが、Web講習会(オンラインチュートリアル)では、講習会参加者の皆さんにあらかじめダウンロード・インストールの作業をお願いしています。下記の説明に従い、前日までに準備をお願いします

## 講習会前日までの準備

* PCの確認
  * Windows, macOS, Linuxなど, VirtualBoxが動作するx86 PCが必要
  * Windowsの場合、あらかじめCPUの仮想化機能(VT-x)がオンになっているかどうかを確認する
     * Ctrl + Shift + ESCで「タスクマネージャ」を起動
     * 「パフォーマンス」タブを選択 →「CPU」をクリック
     * 「仮想化：有効」となっていればOK
     * 仮想化機能がOFFになっている場合、https://github.com/cmsi/MateriAppsLive/wiki/FAQ#virtualbox-2 を参考にBIOSの設定を変更するか、あるいは、VirtualBox 5.2 と MateriApps LIVE! 3.1 (32bit版)の組み合わせを利用

* 必要なファイルのダウンロード
  * macOS、Windows (仮想化機能ON)の場合
      * MateriApps LIVE! 3.1 1式 2.70GB (VirtualBox 6.1, MateriApps LVIE! 3.1 (64bit), setup.pdf 他)
          * DropBox: https://www.dropbox.com/s/rdvsu5qp8ed09oi/MateriAppsLive-3.1-amd64.zip?dl=0 あるいは
          * SourceForge: https://sourceforge.net/projects/materiappslive/files/Release-3.1/MateriAppsLive-3.1-amd64-dist.zip
  * Windows (仮想化機能OFF)の場合
      * MateriApps LIVE! 3.1 1式 2.54GB (VirtualBox 5.2, MateriApps LVIE! 3.1 (32bit), setup.pdf 他) (BIOSの設定のため64bit版が動かない人用)
          * DropBox: https://www.dropbox.com/s/e7n1jom4jgiq0yh/MateriAppsLive-3.1-i386.zip?dl=0 あるいは
          * SourceForge: https://sourceforge.net/projects/materiappslive/files/Release-3.1/MateriAppsLive-3.1-i386-dist.zip

* VirtualBoxのインストール
  * ダウンロードしたzipファイルを展開すると、VirtualBoxインストーラが含まれている。Windowsではexeファイル、macOSではdmgをダブルクリックしてインストールを実行する
  * macOSではOSのセキュリティー機能により、VirtualBoxが正しくインストールできない場合がある。インストール後、「システム環境設定」の「セキュリティーとプライバシー」を開いて、Oracleのソフトウェアがブロックされている場合には、「許可」した後、VirtualBoxを再インストールする (参考: https://github.com/cmsi/MateriAppsLive/wiki/FAQ#virtualbox-1)

* MateriApps LIVE!のインポート
  * 配布ファイルに含まれているMateriAppsLive-3.1-amd64.ova (32bit版を使う場合はMateriAppsLive-3.1-i386.ova)をダブルクリック
  * VirtualBoxが起動してインポート画面が開くので「インポート」ボタンを押す
  * 2〜3分でインポートが完了する。VirtualBoxマネージャーの仮想マシン一覧にMateriAppsLive-3.1が表示されていることを確認する

* MateriApps LIVE!の起動
  * VirtualBoxマネージャーの仮想マシン一覧からMateriAppsLive-3.1を選択し「起動」
  * 新しいウィンドウが開き、MateriApps LIVE!が起動
  * ユーザ名: user パスワード: live でログインする
  * スタートメニュー → System Tools → LXTerminalでターミナルが立ち上がる
  * キーボードの設定、ファイル共有等についてはsetup.pdfを参照

* Web会議システム: Webex Meetings/Zoomの動作確認
  * 講習会受講者あてに届いているメールを参照して、講習会前日までにWebex Meetings (あるいはZoom)の動作確認を行う

* Slackの設定
  * 講習会受講者あてに届いているメールを参照して、講習会前日までにSlackの設定を行う

## 講習会資料

* 「MateriApps LIVE!の設定/How to setup MateriApps LIVE!」 ([setup.pdf](https://github.com/cmsi/malive-tutorial/raw/master/setup/setup.pdf)/[setup-en.pdf](https://github.com/cmsi/malive-tutorial/raw/master/setup/setup-en.pdf)): ダウンロードしたzipファイル(MateriApps LIVE! 一式)に含まれている
* その他、当日使用する講習会資料はSlack等で配布