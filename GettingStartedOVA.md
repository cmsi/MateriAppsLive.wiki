# MateriApps LIVE! VirtualBox版の起動方法

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA-en)/日本語\]

以下では, MateriApps LIVE! VirtualBox版の起動方法について説明します

## USBメモリに含まれるファイル

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBoxインストーラ for macOS (バージョン5)
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBoxインストーラ for Windows (バージョン5)
* [MateriAppsLive-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE!仮想ディスクイメージ(64bit版)
* [README.html](https://github.com/cmsi/MateriAppsLive/blob/master/ova/README.html) : MateriApps LIVE! VirtualBox版について
* [setup.pdf](https://github.com/cmsi/malive-tutorial/blob/master/setup/setup.pdf) : MateriApps LIVE!の設定
* [vbconfig.bat](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.bat), [vbconfig.command](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.command) : VirtualBox で不要なポップアップメニューを非表示にするためのスクリプト
* MD5SUM : チェックサム
* その他、講習会などで用いるサンプルファイル(*.tar.gz, *.zip, *.isoなど)が含まれている場合があります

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

2. USBメモリを仮想マシンに接続する
    * VirtualBoxのUSBセットアップ: https://sites.google.com/site/owlnetvista/virtualpc200725
