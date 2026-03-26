# MateriApps LIVE!の起動方法

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA-en)/日本語\]

## 配布ファイル

* [VirtualBox-\*-OSX.dmg](https://www.virtualbox.org/wiki/Downloads) : VirtualBoxインストーラ for macOS
* [VirtualBox-\*-Win.exe](https://www.virtualbox.org/wiki/Downloads) : VirtualBoxインストーラ for Windows
* [MateriAppsLive-\*-amd64.ova](https://github.com/cmsi/MateriAppsLive/wiki/download#virtualbox-edition) : MateriApps LIVE!仮想ディスクイメージ
* [README.html](https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-ova) : MateriApps LIVE! VirtualBox版について
* [setup.pdf](https://github.com/cmsi/malive-tutorial/raw/master/setup/setup.pdf) : MateriApps LIVE!の設定
* SHA256SUM : チェックサム
* その他、講習会などで用いるサンプルファイル(*.tar.gz, *.zip, *.isoなど)が含まれている場合があります

## セットアップ

1. 配布ファイル一式をダウンロード
2. VirtualBoxインストーラを起動し、VirtualBoxをインストール
3. MateriAppsLive-\*-amd64.ova をダブルクリックして仮想ディスクイメージを開くと、VirtualBoxが立ち上がる。「インポート」をクリック
4. Oracle VM VirtualBoxマネージャー画面で「MateriAppsLive」を選択し、「起動」
5. ログイン画面で以下の内容を入力してログイン
    * Login(ユーザ名): `user`
    * Password(パスワード): `live`

## <a name="sharing"></a>MateriApps LIVE! とのファイルのやりとり

1. ホストOSと仮想マシン間のファイル共有
    1. 仮想マシンが走っている場合には終了する
    2. VirtualBox マネージャー画面で MateriAppsLive-* を選択し「設定」
    3. 「共有フォルダー」タブを開き、右側の「+」(新規共有フォルダーを追加します)をクリック
    4. 「フォルダーのパス」の右側の「ｖ」マークをクリックし、「その他」を選択。さきほどUSBメモリからコピーしたフォルダーを選択する
    5. 「自動マウント」をチェックし「OK」⇒ さらに「OK」
    6. 仮想マシンを起動すると、上で選択したフォルダが、/media/sf_... の下に見える
