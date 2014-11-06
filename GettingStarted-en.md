# MateriApps LIVE! / Getting Started

The latest version of this document is available at https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted-en

1. [How to boot MateriApps LIVE!](#boot)
2. [Installed Applications](#software)
3. [How to use MateriApps LIVE! Applications](#usage)

初めての方へ
「[1. MateriApps LIVE!の起動方法](#boot)」に従い起動してください. __操作を誤るとご使用中のOSが上書きされる恐れがあります. 十分ご注意ください.__ 

## <a name="boot"></a>1. MateriApps LIVE!の起動方法

1. PCの電源を切った状態でMateriApps LIVE! USBを差し込みます.

   ![boot](GettingStarted-boot1.jpg)

2. ブートデバイスメニューを開きます.
    * ブートデバイスメニューを開く方法は, 各PCの環境に依存します. 多くのPCでは, BIOS起動時に画面にブートデバイスメニューを開くためのキー(F2, F12など)の説明が表示されますので, そのキーを押すことで開くことができます.
    * Mac OS Xでは, [option (alt)]キーを押し続けることで開きます.
    * Mac OS Xでは画像の乱れ及び, ブートが出来ないバージョンが確認されています. 詳細は, [https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems](https://github.com/cmsi/MateriAppsLive/wiki/KnownProblems), [https://github.com/cmsi/MateriAppsLive/wiki/MacBook](https://github.com/cmsi/MateriAppsLive/wiki/MacBook)をご覧ください. また, 上記バージョン以外で起動・未起動の確認をされた場合は, [MateriApps](http://ma.cms-initiative.jp)の下にある「お問い合わせ」よりバージョン情報をお知らせください.

3. ブートデバイスの一覧からUSBメモリを選択し起動します.
4. MateriApps LIVE!の起動メニューから, 「Live (amd64 LANG=en KBD=jp)」を選択し, [enter]キーを押します. 英語環境, 英語版キーボードをご利用の場合は, amd64 LANG=en, KBD=usを選択してください.
   * __「Advanced options」メニュー内のInstall, Graphical installは, 決して選択しないでください . HDDの内容が消去され, 既存の環境がDebian LINUX環境で上書きされてしまいます.__

   ![boot](GettingStarted-boot2.jpg)

5. 一分程度でDebian/GNU Linuxが起動し, デスクトップ画面があらわれます.
6. 画面左下のメニューから, 「Accessories」-「LXTerminal」を選択します.

   ![boot](GettingStarted-boot4.jpg)

7. 各アプリを使用するためのターミナルが起動します.

   ![boot](GettingStarted-boot5.jpg)

8. MateriApps LIVE!の終了は, 画面右下の赤いボタンをクリックし, 「Shutdown」を選択します. ホームディレクトリなどに保存されたファイルはUSBメモリに退避されるので, 次回の起動時にも使うことができます.

## <a name="software"></a>2. インストールされているソフト

MateriApps LIVE! には下記のソフトがインストールされています.

* Debian GNU/Linux基本システム(含LXDEデスクトップ, 日本語環境)
* アプリケーション(太字のものがCMSIの公開アプリ)
    * ABINIT, __AkaiKKR__ (旧Machikaneyama), __ALPS__, CP2K, __Feram__, __ERmod__, Gromacs, __OpenMX__, Quantum Espresso, __SMASH__, __xTAPP__
* アプリケーション(セットアップツールのみ)
    * __GAMESS__
* 可視化ツール
    * gnuplot, OpenDX, Paraview, Pymol, Tapioca
* エディタ
    * emacs, nano, vim
* 開発ツール
    * gcc, g++, gfortran, python, ruby, python, cmake
* 追加予定アプリケーション(CMSIの公開アプリ)
    * CLUPAN, DSQSS, FU, MDACP, Modylas, phonopy, RS-DFT, RSPACE, 他

## <a name="usage"></a>3. アプリケーション毎の情報

各アプリのMaterApps LIVE!上での使用方法は, [MateriApps LIVE! Wiki](https://github.com/cmsi/MateriAppsLive/wiki)の「アプリケーションごとの情報」に記載されています. アプリのより詳細な情報は, MateriAppsの各アプリの説明をご覧ください . ここでは, [AkaiKKR](#akaikkr), [ALPS](#alps), [ERmod](#ermod), [feram](#feram), [Gromacs](#gromacs), [OpenMX](#openmx), [SMASH](#smash), [xTAPP & TAPIOCA](#xtapp)について説明します.

### <a name="akaikkr"></a>AkaiKKR (旧Machikaneyama2002)

1. セットアップ方法

    AkaiKKRに関しては, 既にセットアップされているため特に作業は必要ありません. ただし, 以下のライセンス事項を遵守ください.

> This AkaiKKR binary package is built and distributed for trial use on MateriApps LIVE! . For extensive use or production run, please register yourself at the AkaiKKR official web site and use the recent official source code.

2. 実行例(Coの例)
    1. /usr/share/akaikkr/in をコピー

            cp -rp /usr/share/akaikkr/in .
    2. out ディレクトリと data ディレクトリを作成

            mkdir out data
    3. AkaiKKRを実行

            specx < in/co

より詳しい情報は MateriApp LIVE! wiki の「[AkaiKKRの情報](https://github.com/cmsi/MateriAppsLive/wiki/AkaiKKR)」をご覧ください.

### <a name="alps"></a>ALPS

1. チュートリアル: /usr/share/alps/tutorials にサンプルファイルが格納されています.
2. 実行例
    1. チュートリアルをコピー
    
            cp -rp /usr/share/alps/tutorials/mc-02-susceptibilities $HOME
            cd $HOME/mc-02-susceptibilities
    2. Pythonスクリプトを順番に実行

            python tutorial2a.py
            python tutorial2b.py
            python tutorial2c.py
            python tutorial2d.py
            python tutorial2full.py

       Pythonスクリプトを実行する毎に結果がプロットされます. プロットウィンドウの右上の×印をクリックしてウィンドウを閉じると, Pythonスクリプトが終了します. 最後のスクリプトを実行すると, それまでの計算結果がまとめてプロットされます.

       ![boot](GettingStarted-alps.jpg)

より詳しい情報は MateriApp LIVE! wiki の「[ALPSの情報](https://github.com/cmsi/MateriAppsLive/wiki/ALPS)」をご覧ください.

### <a name="ERmod"></a>ERmod

1. Tutorial: Sample files are available in /usr/share/ermod/example/gromacs.

2. In the following example, the solvation free energy of ethanol in water is calculated from sample configuration files of GROMACS.
   1. Create a working directory and copy a set of input files into the directory
   
            mkdir ermod
            cp -r /usr/share/ermod/example/gromacs/* ermod
            cd ermod
   2. Execute a command "gen_structure".

             /usr/share/ermod/tools/gromacs/gen_structure --top etohsolution.top

       User is asked which molecule is the solute. In the example case, ethanol is the solute, so you should type "ethanol". You can find new directories named "soln" and "refs".
   3. Calculate an energy distribution function between solute and solvent from the MD trajectory in solution system (including ethanol and water).
   
            cd soln
            /usr/share/ermod/tools/gromacs/gen_input --traj ../solution_run.xtc --log ../solution_run.log
            ermod

   4. A set of structures derived from the MD trajectory in solute system (only ethanol in vacuum) inserts into the snapshots (coordinates) of MD trajectory in solvent system (only water).

            cd ../refs
            /usr/share/ermod/tools/gromacs/gen_input --traj ../solvent_run.xtc --log ../solvent_run.log --flexible ../solute_run.xtc
            ermod

       User obtains an energy distribution function from the insertion operation. Please note that the calculation on this step needs a little time to finish. If user wants to accelerate the calculation, add an option of "maxins=100" (the number is set arbitrarily) in "parameters_er". This option represents the number of solute insertions per one snapshot of solvent trajectory (the default number is 1000). If user reduces this number, the calculaton finishes faster, but the result is less accuracy.
   5. Calculate the solvation free energy. (The last line of output is the final estimate of the solvation free energy.)

            cd ..
            slvfe

For more detailed information, tutorial, and theory, please refer to http://sourceforge.net/p/ermod/wiki/Home/.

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

### <a name="gromacs"></a>Gromacs

1. Tutorial: Sample files are available in /usr/share/gromacs/tutor.
2. Example

   In the following example, we will execute molecular dynamics simulation on a peptide molecule in water solvent by turns; 1) making a structure file, 2) introducing water solvent, 3) energy minimization calculations, 4) molecular dynamics simulation on water molecules with fixing the peptide molecule, 5) molecular dynamics simulation of the peptide molecule in water solvent, 6) visualization of simulation result using ngmx, the visualization software containing in GROMACS. 
   
   1. Make an executing directory and copy the input files.
   
            mkdir gromacs
            cp -r /usr/share/gromacs/tutor/* gromacs
            cd gromacs/gmxdemo
            chmod +x demo
   2. Execute the demo script.
   
            ./demo
          
      The structure data of peptide is in cpeptide.pdb that is placed on the same directory. Information about commands used in each step of calculation is available by opening the demo script by a text editor. After starting up the demo script, push the Enter key following the examination on the terminal. Finally, the visualization software ngmx will display. 

   3. Operate the visualization software ngmx.

      After ngmx starts up, check the “Protein” on the popping dialog box and click the OK button. The boundary of the system and the calculated peptide molecule will display. Choose “Animate” inside “Display” menu on the upper menu bar. A dialog box will display on the bottom of the window. Click ▶▶ button and you will watch the move of the peptide molecule.

### <a name="openmx"></a>OpenMX

1. チュートリアル: /usr/share/openmx/work にサンプルファイルが格納されています。
2. 実行例

   1. 実行用ディレクトリの作成とインプットのコピー
   
            mkdir openmx
            cp /usr/share/openmx/work/Methane.dat openmx
            cd openmx
   2. OpenMX の実行
   
            openmx Methane.dat
          
   3. 結果の確認

      http://www.openmx-square.org/openmx_man3.7/node16.html に掲載されている結果と比較

### <a name="smash"></a>SMASH

1. Tutorial: Sample files are available in /usr/share/smash/example.

2. Example

   In the following example, the Hartree-Fock energy calculation of Anthracene (C14H10) with the 6-31G basis set and the visualization of its HOMO and LUMO are performed. The smash-vtk-generator file attached in SMASH and open source software ParaView are required for visualization.

   1. Generate a directory for execution and copy the input file.

            mkdir smash
            cd smash
            cp /usr/share/smash/example/anthracene.inp .
   2. Exectute SMASH.

            smash < anthracene.inp > anthracene.out
      After the execution, two files are generated, the output file "anthracene.out" and the checkpoint file "anthracene.chk". The output file can be seen as a text file, which shows the computational conditions, atomic coordinates, basis functions, SCF processes, MO energies, and MO coefficients.

  3. Generate vtk files for HOMO and LUMO (anthracene-HOMO.vtk and anthracene-LUMO.vtk).

            smash-vtk-generator anthracene.chk anthracene-HOMO.vtk MO HOMO
            smash-vtk-generator anthracene.chk anthracene-LUMO.vtk MO LUMO
  4. Start Parview Viewer from the bottom right menu.
  5. Select Load State from File menu and open the /usr/share/smash/vtk/mo-view.pvsm file.
  6. Open the anthracene-HOMO.vtk file, and you can see the contour map of HOMO.
  7. To display LUMO, open the anthracene-LUMO.vtk file after opening the /usr/share/smash/vtk/mo-view.pvsm file.

For more detailed information, please look at "[SMASH Information](https://github.com/cmsi/MateriAppsLive/wiki/SMASH)" in MateriApps LIVE! Wiki.

### <a name="xtapp"></a>xTAPP & TAPIOCA

1. サンプルファイルは, それぞれ下記のディレクトリに格納されています.
    * xTAPPのサンプル: /usr/share/xtapp/sample
    * TAPIOCAのサンプル: /usr/share/tapioca/sample
2. 実行例
    1. サンプル実行用のディレクトリを作成
    
            mkdir $HOME/xtapp
    2. サンプル用のシェルスクリプトをコピー

            cp /usr/share/xtapp/check/* $HOME/xtapp
            cd $HOME/xtapp
    3. 実行例1: シリコンの計算  
        si.shを実行し, シリコンの計算を行います.

            sh si.sh
    5. 実行例2: αクオーツの計算  
        quartz.shを実行し, αクオーツの計算を行います.

            sh quartz.sh
    6. TAPIOCAの起動
         TAPIOCAは, コマンドラインからtapiocaと入力するか, 左下のメニューから起動(MateriApps > tapioca)します.

         ![boot](GettingStarted-tapioca.jpg)

より詳しい情報は MateriApp LIVE! wiki の「[xTAPP & TAPIOCAの情報](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)」をご覧ください.
