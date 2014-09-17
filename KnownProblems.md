* Q: ParaView が起動できない

  A1: 起動時に LANG=ja を選択した場合、エラーで ParaView が起動しない。ターミナルから以下のように起動すれば正常に立ち上がる

         LANG=C paraview

  A2: MateriApps LIVE! 1.4 では修正されています

* Q: 少し古い MacBook、iMac では USB からブートできない

  A: 2012年頃以降の MacBook Air、MacBook Pro ではブート可能。それ以前の Mac では ALT を押しながら起動しても MateriApps Live USB が見えません。(動作可能なMacBookのバージョン(機種名)については調査中 [#13](../issues/13))

* Q: Retina Display の MacBook Pro では表示が乱れる

  A: ブート時に追加パラメータが必要 (参考: http://lists.debian.org/debian-testing/2012/07/msg00009.html)
    1. Boot menu において上下矢印キーで言語・キーボードを選んだ後、TAB を入力
    2. 一番下にブートパラメータが表示されるので、最後に以下を追加した後、ブート

            acpi=none nomodeset nointremap vga=0x34c

    * 上記の対策でもうまく動かない場合
      * Oracle VM VirtualBoxの中でMateriApps LIVE!を起動する
         1. MateriApps LIVE!のUSBイメージをハードディスクにダウンロードしておく
         2. https://www.virtualbox.org/wiki/Downloads から「VirtualBox 4.2.18 for OS X hosts」をダウンロード・インストール
         3. VirtualBoxを起動
         4. VirutalBoxマネージャーで「新規」をクリック。名前「Debian Live」、タイプ「Linux」、バージョン「Debian (64bit)」、メモリ容量1G程度、「仮想ハードディスクを追加しない」を選択し、「作成」。警告は無視する
         5. VirtualBoxマネージャーで「Debian Live」を選択し「起動」。仮想光学ドライブとしてUSBイメージを選択して起動する
