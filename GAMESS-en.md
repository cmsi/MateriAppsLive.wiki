\[English/[日本語](GAMESS)\]

# How to install GAMESS using GAMESS Setup

  1. ユーザ登録をまだ行っていない場合は http://www.msg.ameslab.gov/gamess/download.html から登録(登録時に"Source Code Distribution"から"GAMESS ... for 64bit (x86_64...)"を選ぶこと)を行い、パスワードを取得する。(パスワードが期限切れになっている場合も再取得する)
  1. MateriApps Liveを起動
  1. 「MateriApps」メニューから「GAMESS Setup」を実行 (ターミナルでgamess-setupを直接実行しても良い)
  1. ユーザ名(```source```)とパスワードを入力し、「Install」をクリック
  1. インストール完了のダイアログが出るまで5〜10分程度待つ(実行状況はウィンドウに表示される)
  1. スクリプトrungsが$HOME/binの下に、サンプル入力ファイルは$HOME/share/gamess/testsの下にインストールされる

# A simple example of running GAMESS

  1. Make scratch directory

     ```sh
     mkdir $HOME/scr
     ```

  1. Remove outputs from previous run

     ```sh
     rm $HOME/scr/exam01.*
     ```

  1. Prepare input files and execute GAMESS (using single process)

     ```sh
     mkdir gamess
     cd gamess
     cp $HOME/share/gamess/tests/standard/exam01.inp .
     rungms exam01.inp 00 1
     ```
