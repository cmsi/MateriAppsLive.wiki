# 下準備

(次回のバージョンでは不要になる予定)

  1. $HOME/binを作成

        mkdir -p $HOME/bin

  2. cshバッケージをインストール

        sudo aptitude install csh

  3. SSH鍵の生成(パスワードなしでlocalhostにSSHできるように)

        ssh-keygen -q -t rsa -P '' -f $HOME/.ssh/id_rsa
        cp -p $HOME/.ssh/id_rsa.pub $HOME/.ssh/authorized_keys
        echo "Host *" >> $HOME/.ssh/config
        echo "    StrictHostKeyChecking no" >> $HOME/.ssh/config

# GAMESSのセットアップ方法

  1. ユーザ登録をまだ行なっていない場合は http://www.msg.ameslab.gov/gamess/download.html から登録(登録時に"Source Code Distribution"から"GAMESS ... for 64bit (x86_64...)"を選ぶこと)を行い、パスワードを取得する。(パスワードが期限切れになっている場合も再取得する)
  2. MateriApps Liveを起動
  3. 「MateriApps」メニューから「GAMESS Setup」を実行 (ターミナルでgamess-setupを直接実行しても良い)
  4. ユーザ名(source)とパスワードを入力し、「Install」をクリック
  5. インストール完了のダイアログが出るまで5〜10分程度待つ(実行状況がウィンドウに表示されるように改良予定)
  6. スクリプトrungsが$HOME/binの下に、サンプル入力ファイルは$HOME/share/gamess/testsの下にインストールされる

# テストの実行方法

  1. スクラッチディレクトリの作成

        mkdir $HOME/scr

  2. 以前の実行結果の削除

        rm $HOME/scr/exam01.*

  2. 入力ファイルの準備と実行(8並列での実行)

        mkdir $HOME/gamess
        cd $HOME/gamess
        cp $HOME/share/gamess/tests/standard/exam01.inp .
        rungms exam01.inp 00 8

        