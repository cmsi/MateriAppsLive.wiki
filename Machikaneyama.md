# Machikaneyama のセットアップ方法

  1. ユーザ登録をまだ行なっていない場合は http://kkr.phys.sci.osaka-u.ac.jp/jp/subscription.cgi で登録を行う。(講習会用のユーザ名とパスワードが配布されいる場合は新規登録不要)
  2. MateriApps Live を起動
  3. 「MateriApps」メニューから「Machikaneyama Setup」を実行 (ターミナルで machikaneyama-setup-gui を直接実行しても良い)
  4. ユーザ名とパスワードを入力し、「Install」をクリック
  5. インストール完了のダイアログが出るまで30秒〜1分程度待つ
  6. プログラム specx とユーティリティー fmg は $HOME/bin の下に、サンプル入力ファイルは $HOME/share/machikaneyama の下にインストールされる

# Machikaneyama の実行方法

  1. $HOME/share/machikaneyama/in をカレントディレクトリにコピー

         cp -rp $HOME/share/machikaneyama/in

  2. out ディレクトリと data ディレクトリを作成

         mkdir out data

  3. 実行 (例)

         specx < in/co