* Q: 少し古い MacBook、iMac では USB からブートできない

  A: 2012年頃以降の MacBook Air、MacBook Pro ではブート可能。それ以前の Mac では ALT を押しながら起動しても MateriApps Live USB が見えません。(動作可能なMacBookのバージョン(機種名)については調査中 [Issue #13](../issues/13))

* Q: Retina Display の MacBook Pro では表示が乱れる

  A: ブート時に追加パラメータが必要 (参考: http://lists.debian.org/debian-testing/2012/07/msg00009.html)
    1. Boot menu において上下矢印キーで言語・キーボードを選んだ後、TAB を入力
    2. 一番下にブートパラメータが表示されるので、最後に以下を追加した後、ブート

     `acpi=none nomodeset nointremap vga=0x34c`
