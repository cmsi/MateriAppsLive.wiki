\[[English](GAMESS-en)/日本語\]

# GAMESS SetupによるGAMESSのインストール

  1. https://www.msg.chem.iastate.edu/gamess/License_Agreement.html からメールアドレスを登録(登録時に"Source Code Distribution"から"GAMESS ... for 64bit x86_64..."を選ぶこと)し、パスワードを取得する。パスワードは毎週変更される。パスワードが期限切れになっている場合は再取得する必要がある
  1. MateriApps LIVE!を起動
  1. 「MateriApps」メニューから「GAMESS Setup」を実行 (ターミナルでgamess-setupを直接実行しても良い)
  1. ユーザ名(```source```)とパスワードを入力し、「Install」をクリック
  1. インストール完了のダイアログが出るまで5〜10分程度待つ(実行状況はウィンドウに表示される)
  1. スクリプトrungsが$HOME/binの下に、サンプル入力ファイルは$HOME/share/gamess/testsの下にインストールされる

# GAMESSの実行例

  1. スクラッチディレクトリの作成

     ```sh
     mkdir $HOME/scr
     ```

  1. 以前の実行結果の削除

     ```sh
     rm $HOME/scr/exam01.*
     ```

  1. 入力ファイルの準備と実行(1プロセスでの実行)

     ```sh
     mkdir gamess
     cd gamess
     cp $HOME/share/gamess/tests/standard/exam01.inp .
     rungms exam01.inp 00 1
     ```