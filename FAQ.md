# FAQ Frequently Asked Questions / よくある質問

* [VirtualBox関連](#virtualbox)
* [Login and Logout / ログイン・ログアウト](#login)
* [Display / ディスプレイ](#display)
* [Keyboard / キーボード](#keyboard)

***

* <a name="virtualbox"></a>VirtualBox関連
  * <a name="virtualbox-1"></a>macOSで、VirtualBoxへのMateriApps LIVE!のインポートは成功するが、その後MateriApps LIVE!を起動しようとすると、「Kernel driver not installed」というエラーが表示されて、起動しない

    macOSのセキュリティー機能により、VirtualBoxが正しくインストールできていないことが原因。「システム環境設定」の「セキュリティーとプライバシー」を開くと、Oracleのソフトウェアがブロックされているので、「許可」した後、VirtualBoxを再インストールする。
    参考: https://apple.stackexchange.com/questions/300510/virtualbox-5-1-8-installation-didnt-install-kernel-extensions-how-do-i-fix-thi

  * <a name="virtualbox-2"></a>WindowsでVirtualBoxにMateriApps LIVE!をインポートして起動しようとすると、「ホストマシンの仮想化支援機能(VT-x/AMD-V)が使用できません。64ビットゲストOSは64ビットCPUを検出できず、起動できません。」というエラーがでる

    BIOSでCPUの仮想化機能がオフになっていることが原因。起動時にBIOSの設定画面を開き、「Intel(R) Virtualization Technology（Intel-VT）」のような項目をオンにする。(BIOS画面の開き方は機種によってことなるので注意)

    * 仮想化機能の設定を確認する方法: Ctrl + Shift + ESCで「タスクマネージャ」を起動 →「パフォーマンス」タブを選択 →「CPU」をクリック →「仮想化：有効」となっていればOK
    * 機種ごとのBIOS設定画面の開き方: http://sos110.jpn.com/pc-trouble/solution/unavailable/not-work-windows/windows10/
    * Lenovo ThinkPadでのBIOSの設定変更
の例: https://support.lenovo.com/se/ja/solutions/ht500006

  * <a name="virtualbox-3"></a>VirtualBox Guest Additionsをアップデートしたら、MateriApps LIVE!とホストOSとの間で、クリップボード共有や共有フォルダの機能が使えなくなった

    VirtualBox 6.1.4/6.1.6に付属のVirtualBox Guest Additionsにはバグがあり、ホストとゲストの間で「クリップボードの共有」や「共有フォルダ」がうまく働かない。6.1.2に戻すには、VirtualBoxマネージャーでMateriApps LIVE!を一旦削除してインポートしなおす(MateriApps LIVE!内で作成したファイルは全て失われることに注意)、あるいは、LXTerminalで以下のコマンドを実行し、Guest Additions 6.1.2をインストールしなおす

    ```
    $ wget http://download.virtualbox.org/virtualbox/6.1.2/VBoxGuestAdditions_6.1.2.iso
    $ sudo mount -o loop /home/user/VBoxGuestAdditions_6.1.2.iso /mnt
    $ sh /mnt/autorun.sh
    ```

    (2行目と3行目の実行時にはパスワードを訊かれるので、```live```と入力する)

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