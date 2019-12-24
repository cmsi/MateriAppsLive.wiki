# MateriApps LIVE! VirtualBox版の起動方法

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA-en)/日本語\]

以下では, MateriApps LIVE! VirtualBox版の起動方法について説明します。ブート用USBメモリを使ってMateriApps LIVE!を起動する方法については、「[MateriApps LIVE!ブート用USBメモリからの起動方法](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedUSB)」をご覧ください.

## USBメモリに含まれるファイル

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBoxインストーラ for macOS (バージョン5)
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Download_Old_Builds_5_2) : VirtualBoxインストーラ for Windows (バージョン5)
* [MateriAppsLive-\*-amd64.ova](https://sourceforge.net/projects/materiappslive/files) : MateriApps LIVE!仮想ディスクイメージ(64bit版)
* [README.html](https://github.com/cmsi/MateriAppsLive/blob/master/ova/README.html) : MateriApps LIVE! VirtualBox版について
* [setup.pdf](https://github.com/cmsi/malive-tutorial/blob/master/setup/setup.pdf) : MateriApps LIVE!の設定
* [vbconfig.bat](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.bat), [vbconfig.command](https://github.com/cmsi/MateriAppsLive/blob/master/ova/vbconfig.command) : VirtualBox で不要なポップアップメニューを非表示にするためのスクリプト
* MD5SUM : チェックサム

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
