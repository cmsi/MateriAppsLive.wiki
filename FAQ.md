# FAQ Frequently Asked Questions / よくある質問

* [VirtualBox関連](#virtualbox)
* [Software update / ソフトウェアアップデート](#update)
* [Login and Logout / ログイン・ログアウト](#login)
* [Keyboard / キーボード](#keyboard)
* [Japanese Input / 日本語入力](#japanese)
* [Teminal / ターミナル](#terminal)

***

* <a name="virtualbox"></a>VirtualBox関連
  * macOS Mojave/High Sierraで、VirtualBoxへのMateriApps LIVE!のインポートは成功するが、その後MateriApps LIVE!を起動しようとすると、「Kernel driver not installed」というエラーが表示されて、起動しない

    macOSのセキュリティー機能により、VirtualBoxが正しくインストールできていないことが原因。「システム環境設定」の「セキュリティーとプライバシー」を開くと、Oracleのソフトウェアがブロックされているので、「許可」した後、VirtualBoxを再インストールする。
    参考: https://apple.stackexchange.com/questions/300510/virtualbox-5-1-8-installation-didnt-install-kernel-extensions-how-do-i-fix-thi

  * Windows Home上のVirtualBoxにMateriApps LIVE!をインポートして起動しようとすると、

    > ホストマシンの仮想化支援機能(VT-x/AMD-V)が使用できません。
    > 64ビットゲストOSは64ビットCPUを検出できず、起動できません。

    というエラーがでる

    BIOSでCPUの仮想化機能がオフになっていることが原因。起動時にBIOSの設定画面を開き、「Intel(R) Virtualization Technology（Intel-VT）」のような項目をオンにする。
    参考: http://syrup-factory.com/memo/archives/31

* <a name="update"></a>Software update / ソフトウェアアップデート
  * MateriApps LIVE! 1.11 (あるいはそれ以前)で
    ```sh
    $ sudo apt-get update
    ```
    を実行すると以下のようなエラーが出力される
    ```
    Err http://download.sourceforge.net wheezy/main Sources      
      404  Not Found
    ...
    E: Some index files failed to download. They have been ignored, or old ones used instead.
    ```

    Sourceforgeのダウンロードの仕組みが変更になったことが原因。以下の手順にしたがって、ダウンロード用のURLを修正すればよい
    ```sh
    $ sudo rm /etc/apt/sources.list.d/materiapps.list 
    $ sudo apt-get update
    $ sudo apt-get -y install apt-transport-https
    $ wget http://sf.net/projects/materiappslive/files/Debian/sources/materiapps-wheezy.list
    $ sudo cp materiapps-wheezy.list /etc/apt/sources.list.d/
    $ sudo apt-get update
    ```

***

* <a name="login"></a>Login and Logout / ログイン・ログアウト
  * ログインやスクリーンセーバーからの復帰に必要なユーザ名とパスワードが分からない
    * Login (ユーザ名): ```user```
    * Password (パスワード): ```live```

  * MateriApps LIVE!の終了方法が分からない

    画面左下のスタートメニュー→「Logout」→「Shutdown」

***

* <a name="display"></a>Display / ディスプレイ
  * 文字を大きく(小さく)したい

    * ホストOSの「ビュー」メニュー ⇒「仮想スクリーン 1」⇒ Scaleを変更

***

* <a name="keyboard"></a>Keyboard / キーボード
  * 起動後にキーボードのレイアウトを日本語に変更したい

    * 「スタートメニュー」⇒「System Tools」⇒「Switch to Japanese Keyboard Layout」 (あるいはターミナルで「setxkbmap -layout jp」を実行)

  * 起動後にキーボードのレイアウトを英語に変更したい

    * 「スタートメニュー」⇒「System Tools」⇒「Switch to English Keyboard Layout」 (あるいはターミナルで「setxkbmap -layout us」を実行)

  * キーボードの CapsLock と Control を入れ替えたい

    * 「スタートメニュー」⇒「System Tools」⇒「Swap CapsLock and Control」 (あるいはターミナルで「setxkbmap -option ctrl:swapcaps」を実行)

***

* <a name="terminal"></a>Terminal / ターミナル
  * メニューには、Xterm, UXTerminal, LXTerminal, Terminal などたくさんの種類のターミナルがあるが、どれを使えばよいか？
    
    Accessories の中にある LXTerminal がフォントなどがきれいでおすすめ