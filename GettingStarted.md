# MateriApps LIVE! / はじめの一歩

\[[English](GettingStarted-en)/日本語\]

このドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted にて公開されています

## 困った時は…

[MateriApps LIVE!ユーザーフォーラム](https://github.com/cmsi/MateriAppsLive-forum/wiki)で質問しましょう!

## MateriApps LVIE!にインストールされているアプリ

「[MateriApps LIVE! に含まれるアプリケーションとツール](ApplicationsAndTools)」をご覧ください

## MateriApps LIVE!の起動方法

   MateriApps LIVE!は、VirtualBox仮想化アプリにMateriApps LIVE!仮想ハードディスクイメージ(OVA)をインポートし, 仮想マシン上で起動することで利用可能となります[[起動方法](https://github.com/cmsi/MateriAppsLive/wiki/GettingStartedOVA)]

## MateriApps LIVE!上でのアプリの使用方法

ここでは, [AkaiKKR](#akaikkr), [ALPS](#alps), [BSA](#bsa), [CONQUEST](#conquest), [DCore](#dcore), [DDMRG](#ddmrg), [DSQSS](#dsqss), [feram](#feram), [HPhi](#hphi), [LAMMPS](#lammps), [mVMC](#mvmc), [OCTA](#octa), [OpenMX](#openmx), [Quantum ESPRESSO](#espresso), [RESPACK](#respack), [SALMON](#salmon), [SMASH](#smash), [TeNeS](#tenes), [xTAPP & TAPIOCA](#xtapp)について簡単に説明します.

### <a name="akaikkr"></a>AkaiKKR

1. 実行例(Coの例)
    1. /usr/share/akaikkr/in をコピー

            cp -rp /usr/share/akaikkr/in .
    2. out ディレクトリと data ディレクトリを作成

            mkdir out data
    3. AkaiKKRを実行

            specx < in/co

より詳しい情報は MateriApp LIVE! wiki の「[AkaiKKRの情報](https://github.com/cmsi/MateriAppsLive/wiki/AkaiKKR)」をご覧ください.

### <a name="alps"></a>ALPS

1. チュートリアル: /usr/share/alps/tutorials にサンプルファイルが格納されています.
2. 実行例 ([チュートリアル MC-02 古典MC、looper QMCコードによる磁化率の計算](http://alps.comp-phys.org/mediawiki/index.php/ALPS_2_Tutorials:MC-02_Susceptibilities/ja))

    1. チュートリアルをコピー
    
            cp -rp /usr/share/alps/tutorials/mc-02-susceptibilities .
            cd mc-02-susceptibilities
    2. Pythonスクリプトを順番に実行

            python tutorial2a.py
            python tutorial2b.py
            python tutorial2c.py
            python tutorial2d.py
            python tutorial2full.py

       Pythonスクリプトを実行する毎に結果がプロットされます. プロットウィンドウの右上の×印をクリックしてウィンドウを閉じると, Pythonスクリプトが終了します. 最後のスクリプトを実行すると, それまでの計算結果がまとめてプロットされます.

       ![boot](GettingStarted-alps.jpg)

より詳しい情報は MateriApp LIVE! wiki の「[ALPSの情報](https://github.com/cmsi/MateriAppsLive/wiki/ALPS)」をご覧ください.

### <a name="bsa"></a>BSA

1. チュートリアル: /usr/share/bsa/Sample にサンプルファイルが格納されています.
2. サンプルの実行

        new_bfss /usr/share/bsa/Sample/Ising-square-Binder.dat 1 0.42 1 0.9 1 0.1 > test.op 2>test.log
        new_bfss -c /usr/share/bsa/Sample/Ising-square-Binder.dat 1 0.42 1 0.9 1 0.1 > test_mc.op 2>test_mc.log

より詳しい情報は、[BSA公式ページ](http://kenjiharada.github.io/BSA/index_cc2.html)をご覧ください.

### <a name="conquest"></a>CONQUEST

1. /usr/share/conquest/check にサンプルファイルが格納されています.
2. サンプルの実行

        cp -rp /usr/share/conquest/check .
        cd check
        Conquest

3. Conquest_outの内容をConquest_out.refと比較

より詳しい情報は、[MateriApps CONQUESTページ](https://ma.issp.u-tokyo.ac.jp/app/392)をご覧ください.

### <a name="dcore"></a>DCore

1. チュートリアル: /usr/share/doc/dcore/doc/tutorial にサンプルファイルが格納されています.
2. サンプルの実行

        cp -rp /usr/share/dcore/tutorial/square .
        cd square
        dcore_pre dmft_square.ini
        dcore dmft_square.ini --np 1
        dcore_check dmft_square.ini
        dcore_post dmft_square.ini --np 1
        cd post
        gnuplot -persistent square_akw.gp 

より詳しい情報は、[MateriApps DCoreページ](https://ma.issp.u-tokyo.ac.jp/app/1003)をご覧ください.

### <a name="ddmrg"></a>DDMRG (Dynamical DMRG)

1. チュートリアル: /usr/share/ddmrg/example にサンプルファイルが格納されています.
2. サンプルの実行

        cp -rp /usr/share/ddmrg/example .
        cd example
        DDMRG

より詳しい情報は、[DDMRG公式ページ](http://www.r-ccs.riken.jp/labs/cms/DMRG/Dynamical_DMRG.html)をご覧ください.

### <a name="dsqss"></a>DSQSS

1. [実行方法](https://github.com/qmc/dsqss/wiki/%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95) および [計算例](https://github.com/qmc/dsqss/wiki/%E8%A8%88%E7%AE%97%E4%BE%8B) が公式のwiki に用意されています。
2. 単純なサンプルとして、S=1/2 反強磁性ハイゼンベルグダイマーの計算をおこないます。

    1. （局所）ハミルトニアンを設定
        * S=1/2, J=-0.5 (反強磁性), H=0 （ゼロ磁場）
        * 格子が周期境界条件になり、ダイマーだとボンドが2本になるので、Jを半分にしていることに注意

                hamgen_H 1 -0.5 0.0
                dla_alg
    
    2. 格子+逆温度を設定
        * D=1次元, L=2, 逆温度beta=10.0

                lattgene 1 2 10.0
    
    3. モンテカルロサンプル数などが書かれた入力ファイルの雛形をコピーしてくる

            cp /usr/share/dsqss/samples/manual_run/qmc.inp.org qmc.inp
    
    4. 計算を実行

            dla qmc.inp
    
    5. 計算結果（エネルギー）を出力
        * 平均値と統計誤差（エラーバー）の組が得られる
        * 出力されるエネルギーがサイトあたりのものであることに注意
    
                grep ene sample.log.000

より詳しい情報は MateriApp LIVE! wiki の「[DSQSSの情報](https://github.com/cmsi/MateriAppsLive/wiki/DSQSS)」をご覧ください.

### <a name="fearm"></a>feram

feramは強誘電体の高速分子動力学シミュレーターです．
http://loto.sourceforge.net/feram/ がホームページです．

1. /usr/share/feram/example/以下に例題が置かれています．
2. `feram`コマンドにはパスが通っています．LXTerminalから`feram foo123.feram`と実行できます．
3. 実行例（数十分のシミュレーションの後，ヒステリシスループを描きます．）

        cp -a /usr/share/feram/example/27example-BaTiO3-new-param-E_wave .
        cd 27example-BaTiO3-new-param-E_wave
        feram 360cos.feram 360sin.feram
        ./hysteresis.gp
        evince hysteresis.eps

### <a name="hphi"></a>HPhi

1. チュートリアル: /usr/share/hphi/samples にサンプルファイルが格納されています.
2. サンプルの実行: 4x4正方格子S=1/2反強磁性Heisenberg模型をLOBCG法で解く

        cp -rp /usr/share/hphi/samples/CG/Heisenberg .
        cd Heisenberg
        HPhi -s stan.in

より詳しい情報は、[MateriApps HPhiページ](https://ma.issp.u-tokyo.ac.jp/app/339)をご覧ください.

### <a name="lammps"></a>LAMMPS

1. チュートリアル: /usr/share/lammps/examples にサンプルファイルが格納されています.
2. サンプルの実行: NaCl using the EIM potential

        mkdir eim
        cp /usr/share/lammps/examples/eim/* eim
        cd eim
        lammps -in in.eim

より詳しい情報は、[MateriApps LAMMPSページ](https://ma.issp.u-tokyo.ac.jp/app/596)をご覧ください.

### <a name="mvmc"></a>mVMC

1. チュートリアル: /usr/share/mvmc/sample にサンプルファイルが格納されています.
2. サンプルの実行: 反強磁性 S=1/2 Heisenberg chain

        cp -rp /usr/share/mvmc/samples/Standard/Spin/HeisenbergChain .
        cd HeisenbergChain
        vmc -s StdFace.def

より詳しい情報は、[MateriApps mVMCページ](https://ma.issp.u-tokyo.ac.jp/app/81)をご覧ください.

### <a name="octa"></a>OCTA

1. チュートリアル: /usr/share/octa/tutorial にサンプルファイルが格納されています.
2. サンプルの実行: Sushiによるポリマーブレンドの界面の計算

   1. インプットのコピーとSushiの実行

           cp /usr/share/octa/tutorial/sushi/Input/interface_uin.udf .
           sushi -Iinterface_uin.udf

   2. Gourmetによるグラフの描画

           gourmet interface_uot.pdf

      一番下のスライドバーを動かし、stepを1に変更する。SUSHIOutputフォルダを右クリックし、「Plot 1D field...」を選択。パラメータパネルが現れるので「OK」をクリックする

より詳しい情報は、[MateriApps OCTAページ](https://ma.issp.u-tokyo.ac.jp/app/436)をご覧ください.

### <a name="openmx"></a>OpenMX

1. チュートリアル: /usr/share/openmx/work にサンプルファイルが格納されています.
2. 実行例

   1. 実行用ディレクトリの作成とインプットのコピー
   
            mkdir openmx
            cp /usr/share/openmx/work/Methane.dat openmx
            cd openmx
   2. OpenMX の実行
   
            openmx Methane.dat
   3. 結果の確認

      http://www.openmx-square.org/openmx_man3.7/node16.html に掲載されている結果と比較

### <a name="espresso"></a>Quantum ESPRESSO

1. チュートリアル: /usr/share/espresso/examples にサンプルファイルが格納されています.
2. サンプルの実行:

        cp -rp /usr/share/espresso/examples .
        cd examples/PW/examples/example01
        ./run_example

より詳しい情報は、[MateriApps Quantum ESPRESSOページ](https://ma.issp.u-tokyo.ac.jp/app/720)をご覧ください.

### <a name="respack"></a>RESPACK

1. チュートリアル: /usr/share/respack/sample にサンプルファイルが格納されています.
2. サンプルの実行:

        cp -rp /usr/share/respack/sample/xtapp/Al.fcc.6x6x6 .
        cd Al.fcc.6x6x6
        sh Al.sh

より詳しい情報は、[MateriApps RESPACKページ](https://ma.issp.u-tokyo.ac.jp/app/767)をご覧ください.

### <a name="salmon"></a>SALMON

1. チュートリアル: /usr/share/salmon/examples にサンプルファイルが格納されています.
2. サンプルの実行:

        cp -rp /usr/share/salmon/examples .
        cd examples/exercise_01_C2H2_gs
        salmon.cpu < C2H2_gs.inp

より詳しい情報は、[MateriApps SALMONページ](https://ma.issp.u-tokyo.ac.jp/app/321)をご覧ください.

### <a name="smash"></a>SMASH

1. チュートリアル: /usr/share/smash/example にサンプルファイルが格納されています.
2. 実行例

   以下の例では, アントラセン(C14H10)の Hatree-Fock 法(6-31G 基底)によるエネルギー計算と, その HOMO 及び LUMO の可視化を実行します. 可視化には, SMASH に付属するsmash-vtk-generator と, オープンソースソフトウェア ParaView を使用します.
   
   1. 実行用ディレクトリの作成とインプットのコピー
   
            mkdir smash
            cd smash
            cp /usr/share/smash/example/anthracene.inp .
   2. SMASHの実行
   
            smash < anthracene.inp > anthracene.out
          
      アウトプットファイル anthracene.out とチェックポイントファイル anthracene.chk が生成されます. 計算結果は, アウトプットはテキストファイルで開く事で確認できます. 内容は, 計算条件, 原子座標, 基底関数, SCF 繰り返し計算過程, 軌道エネルギー, 軌道係数です.
      
   3. 表示したい軌道の vtk ファイル(anthracene-HOMO.vtk と anthracene-LUMO.vtk)を作成
   
            smash-vtk-generator anthracene.chk anthracene-HOMO.vtk MO HOMO
            smash-vtk-generator anthracene.chk anthracene-LUMO.vtk MO LUMO
   4. 左下のメニュー > Education > ParaView Client を起動
   5. File メニューから Load State を選択し, /usr/share/smash/visual/mo-view.pvsm を開く.
   6. 新たに現れたウィンドウで anthracene-HOMO.vtk を開くと, HOMO が表示されます.
   7. LUMO を表示したいときは, /usr/share/smash/visual/mo-view.pvsm を開いた後, anthracene-LUMO.vtk を開く

より詳しい情報は MateriApp LIVE! wiki の「[SMASHの情報](https://github.com/cmsi/MateriAppsLive/wiki/SMASH)」をご覧ください.

### <a name="tenes"></a>TeNeS

1. チュートリアル: /usr/share/tenes/1.1.0/sample にサンプルファイルが格納されています.
2. サンプルの実行:

        cp -rp /usr/share/tenes/1.1.0/sample .
        cd sample/01_transverse_field_ising
        python3 tutorial_example.py
        python3 tutorial_read.py

より詳しい情報は、[MateriApps TeNeSページ](https://ma.issp.u-tokyo.ac.jp/app/2290)をご覧ください.

### <a name="xtapp"></a>xTAPP & TAPIOCA

1. サンプルファイルは, それぞれ下記のディレクトリに格納されています.
    * xTAPPのサンプル: /usr/share/xtapp/sample
    * TAPIOCAのサンプル: /usr/share/tapioca/sample
2. 実行例
    1. サンプル実行用のディレクトリを作成
    
            mkdir xtapp
    2. サンプル用のシェルスクリプトをコピー

            cp /usr/share/xtapp/check/* xtapp
            cd xtapp
    3. 実行例1: シリコンの計算  
        si.shを実行し, シリコンの計算を行います.

            sh si.sh
    5. 実行例2: αクオーツの計算  
        quartz.shを実行し, αクオーツの計算を行います.

            sh quartz.sh
    6. TAPIOCAの起動
         TAPIOCAは, コマンドラインからtapiocaと入力するか, 左下のメニューから起動(MateriApps > Tapioca)します.

         ![boot](GettingStarted-tapioca.jpg)

より詳しい情報は MateriApp LIVE! wiki の「[xTAPP & TAPIOCAの情報](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)」をご覧ください.