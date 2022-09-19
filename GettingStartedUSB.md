# MateriApps LIVE!ブート用USBメモリからの起動方法

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedUSB-en)/日本語\]

以下では, ブート用USBメモリを使ってMateriApps LIVE!を起動する方法を説明します. MateriApps LIVE! VirtualBOX版の起動方法については、「[MateriApps LIVE! VirtualBox版の起動方法](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA)」をご覧ください.

1. MateriApps LIVE! ブート用USBメモリはPCの起動中に差し込んでも認識されません. __フォーマットするかどうか聞かれますが、決してフォーマットしないようにしてください.__

2. PCの電源を切った状態でMateriApps LIVE! USBを差し込みます.

   ![boot](GettingStarted-boot1.jpg)

3. ブートデバイスメニューを開きます.
    * ブートデバイスメニューを開く方法は, 各PCの環境に依存します. 多くのPCでは, BIOS起動時に画面にブートデバイスメニューを開くためのキー(F2, F12など)の説明が表示されますので, そのキーを押すことで開くことができます.
    * macOSでは, [option (alt)]キーを押し続けることで開きます.
    * macOSでは画像の乱れ及び, ブートが出来ないバージョンが確認されています. 詳細は, [https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems](https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems), [https://github.com/cmsi/MateriAppsLive/wiki/MacBook](https://github.com/cmsi/MateriAppsLive/wiki/MacBook)をご覧ください. また, 上記バージョン以外で起動・未起動の確認をされた場合は, [MateriApps](https://ma.issp.u-tokyo.ac.jp)の下にある「お問い合わせ」よりバージョン情報をお知らせください.

4. ブートデバイスの一覧からUSBメモリを選択し起動します.

5. MateriApps LIVE!の起動メニューから, 「Live (amd64 LANG=en KBD=jp)」を選択し, [enter]キーを押します. 英語環境, 英語版キーボードをご利用の場合は, amd64 LANG=en, KBD=usを選択してください.
   * __「Advanced options」メニュー内のInstall, Graphical installは決して選択しないでください. HDDの内容が消去され, 既存の環境がDebian LINUX環境で上書きされてしまいます.__

   ![boot](GettingStarted-boot2.jpg)

6. 一分程度でDebian/GNU Linuxが起動し, デスクトップ画面があらわれます.
