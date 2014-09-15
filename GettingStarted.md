# MateriApps LIVE! / はじめの一歩

このドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted にて公開されています。

1. [MateriApps LIVE!の起動方法](#boot)
2. [インストールされているソフト](#software)
3. [MateriApps LIVE!上でのアプリの使用方法](#usage)

初めての方へ
「[1. MateriApps LIVE!の起動方法](#boot)」に従い起動してください。__操作を誤るとご使用中のOSが上書きされる恐れがあります。十分ご注意ください。__ 

## <a name="boot"></a>1. MateriApps LIVE!の起動方法

1. PCの電源を切った状態でMateriApps LIVE! USBを差し込みます。

   ![boot](GettingStarted-boot1.jpg)

2. ブートデバイスメニューを開きます。
    * ブートデバイスメニューを開く方法は、各PCの環境に依存します。多くのPCでは、BIOS起動時に画面にブートデバイスメニューを開くためのキー(F2, F12など)の説明が表示されますので、そのキーを押すことで開くことができます。
    * Mac OS Xでは、[option (alt)]キーを押し続けることで開きます。
    * Mac OS Xでは画像の乱れ及び、ブートが出来ないバージョンが確認されています。詳細は、[https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems](https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems)、[https://github.com/cmsi/MateriAppsLive/wiki/MacBook](https://github.com/cmsi/MateriAppsLive/wiki/MacBook)
をご覧ください。また、上記バージョン以外で起動・未起動の確認をされた場合は、[MateriApps](http://ma.cms-initiative.jp)の下にある「お問い合わせ」よりバージョン情報をお知らせください。

3. ブートデバイスの一覧からUSBメモリを選択し起動します。

4. MateriApps LIVE!の起動メニューから、「Live (amd64 LANG=en KBD=jp)」を選択し、[enter]キーを押します。英語環境、英語版キーボードをご利用の場合は、amd64 LANG=en, KBD=usを選択してください。
   * __メニュー一覧のInstall, Graphical installは、決して選択しないでください 。HDDの内容が消去され、既存の環境がDebian LINUX環境で上書きされてしまいます。__

   ![boot](GettingStarted-boot2.jpg)

5. 一分程度でDebian/GNU Linuxが起動し、デスクトップ画面があらわれます。
6. 画面左下のボタンを選択し、「Accessories」-「LXTerminal」を選択します。

   ![boot](GettingStarted-boot4.jpg)

7. 各アプリを使用するためのターミナルが起動します。

   ![boot](GettingStarted-boot5.jpg)

8. MateriApps LIVE!の終了は、画面左下のボタンを選択し、「Logout」-「Shutdown」を選択します。
ホームディレクトリなどに保存されたファイルはUSBメモリに退避されるので、次回の起動時にも使うことができます。

## <a name="software"></a>2. インストールされているソフト

MateriApps LIVE! では下記のソフトがインストールされています。

* Debian GNU/Linux 基本システム (含 LXDEデスクトップ, 日本語環境)
* アプリケーション（太字のものがCMSIの公開アプリ）
    * ABINIT, __AkaiKKR__ (旧Machikaneyama), __ALPS__, CP2K, __Feram__, __ERmod__, Gromacs, __OpenMX__, Quantum Espresso, __SMASH__, __xTAPP__
* アプリケーション (セットアップツールのみ)
    * __GAMESS__
* 可視化ツール
    * gnuplot, OpenDX, Paraview, Pymol, Tapioca
* エディタ
    * emacs, nano, vim
* 開発ツール
    * gcc, g++, gfortran, python, ruby, python, cmake
* 追加予定アプリケーション（CMSIの公開アプリ）
    * CLUPAN, DSQSS, FU, MDACP, Modylas, phonopy, RS-DFT, RSPACE, 他

## <a name="usage"></a>3. アプリケーション毎の情報

各アプリのMaterApps LIVE!上での使用方法は、[MateriApps LIVE! Wiki](https://github.com/cmsi/MateriAppsLive/wiki)の「アプリケーションごとの情報」に記載されています。アプリのより詳細な情報は、MateriAppsの各アプリの説明をご覧ください 。ここでは、[AkaiKKR](#akaikkr)、[ALPS](#alps)、[SMASH](#smash)、[xTAPP & TAPIOCA](#xtapp)について説明します。

### <a name="akaikkr"></a>AkaiKKR (旧Machikaneyama2002)

1. セットアップ方法
    AkaiKKRに関しては、既にセットアップされているため特に作業は必要ありません。ただし、以下のライセンス事項を遵守ください。

> This AkaiKKR binary package is built and distributed for trial use on MateriApps LIVE! . For extensive use or production run, please register yourself at the AkaiKKR official web site and use the recent official source code.

2. 実行例
    1. /usr/share/akaikkr/in をコピーします。  

            cp -rp /usr/share/akaikkr/in .
    2. out ディレクトリと data ディレクトリを作成します。  

            mkdir out data
    3. AkaiKKRを実行します。(Coの例)  

            specx < in/co

より詳しい情報は MateriApp LIVE! wiki の「[AkaiKKRの情報](https://github.com/cmsi/MateriAppsLive/wiki/AkaiKKR)」をご覧ください。

### <a name="alps"></a>ALPS

1. チュートリアル  
    /usr/share/alps/tutorials にサンプルファイルが格納されています。
2. 実行例
    1. チュートリアルをコピーします。
    
            cp -rp /usr/share/alps/tutorials/mc-02-susceptibilities $HOME
    2. Pythonスクリプトを順番に実行

            cd $HOME/mc-02-susceptibilities
            python tutorial2a.py
            python tutorial2b.py
            python tutorial2c.py
            python tutorial2d.py
            python tutorial2full.py

       Pythonスクリプトを実行する毎に結果がプロットされます。プロットウィンドウの右上の×印をクリックしてウィンドウを閉じると、Pythonスクリプトが終了します。最後のスクリプトを実行すると、それまでの計算結果がまとめてプロットされます。

       ![boot](GettingStarted-alps.jpg)

より詳しい情報は MateriApp LIVE! wiki の「[ALPSの情報](https://github.com/cmsi/MateriAppsLive/wiki/ALPS)」をご覧ください。

### <a name="smash"></a>SMASH

1. チュートリアル
    /usr/share/smash/example にサンプルファイルが格納されています。
2. 実行例

   以下の例では、アントラセン(C14H10)の Hatree-Fock 法(6-31G 基底)によるエネルギー計算と、その HOMO 及び LUMO の可視化を実行する。可視化には、SMASHに付属するsmash-vtk-generator と、オープンソースソフトウェア ParaView を使用する。
   
   1. 実行用ディレクトリの作成とインプットのコピー
   
            mkdir smash
            cd smash
            cp /usr/share/smash/example/anthracene.inp .
   2. SMASHの実行
   
            smash < anthracene.inp > anthracene.out
          
      アウトプットファイル anthracene.out とチェックポイントファイル anthracene.chk が生成される。計算結果は、アウトプットはテキストファイルで開く事で確認できる。内容は、計算条件、原子座標、基底関数、SCF 繰り返し計算過程、軌道エネル ギー、軌道係数である。
      
   3. 表示したい軌道の vtk ファイル(anthracene-HOMO.vtk と anthracene-LIMO.vtk)を作成する
   
            smash-vtk-generator anthracene.chk anthracene-HOMO.vtk MO HOMO
            smash-vtk-generator anthracene.chk anthracene-LUMO.vtk MO LUMO
   4. メニューから ParaView Viewer を起動する。
   5. File ⇒ Load State を選択し、/usr/share/smash/vtk/mo-view.pvsm を開く
   6. 新たに現れたウィンドウで anthracene-HOMO.vtk を開くと、HOMO が表示される
   7. LUMO を表示したいときは、/usr/share/smash/vtk/mo-view.pvsm を開いた後、
anthracene-HOMO.vtk を開く

より詳しい情報は MateriApp LIVE! wiki の「[SMASHの情報](https://github.com/cmsi/MateriAppsLive/wiki/SMASH)」をご覧ください。

### <a name="xtapp"></a>xTAPP & TAPIOCA

1. サンプルファイル
    下記のディレクトリにそれぞれサンプルが格納されています。
    * xTAPPのサンプル: /usr/share/xtapp/sample
    * TAPIOCAのサンプル: /usr/share/tapioca/sample
2. 実行例
    1. サンプル実行用のディレクトリを作成します。
    
            mkdir $HOME/xtapp
    2. サンプル用のシェルスクリプトをコピーします。

            cp /usr/share/xtapp/check/* $HOME/xtapp
            cd $HOME/xtapp
    3. 実行例1: シリコンの計算  
        si.shを実行し、シリコンの計算を行います。

            sh si.sh
    5. 実行例2: αクオーツの計算  
        quartz.shを実行し、αクオーツの計算を行います。

            sh quartz.sh
    6. TAPIOCAの起動  
         TAPIOCAは、コマンドラインからtapiocaと入力するか、左下のメニューから起動(MateriApps > tapioca)します。

         ![boot](GettingStarted-tapioca.jpg)

より詳しい情報は MateriApp LIVE! wiki の「[xTAPP & TAPIOCAの情報](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)」をご覧ください。