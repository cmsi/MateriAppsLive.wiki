# ceenv (Computer Experiment Environment) (Docker版)

\[[English](ceenv-docker-en)/日本語\]

本ドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/ceenv-docker にあります。

[ceenv (Computer Experiment Environment) (Docker版)](https://github.com/cmsi/MateriAppsLive/wiki/ceenv-docker)は、Docker上で動作するceenvイメージです。UNIX全般(UNIXコマンド, ネットワーク, Emacs, Gnuplot)やプログラミング(C, C++, Fortran, Python2/3, MPI, OpenMP, BLAS/LAPACKなど)の実習環境として使うことを想定して製作・配布しています。

VirtualBox版はIntel Mac/Windowsでしか動作しませんが、Docker版はIntel/Apple SiliconのいずれのMacでも動作します。(Windowsでも動作するはずですが、スクリプト未整備です)

* ceenvと[MateriApps LIVE!](https://cmsi.github.io/MateriAppsLive/)との関係

    MateriApps LIVE!は、ceenvを基礎としてその上にさまざまな計算物質科学アプリケーションや可視化ツールがあらかじめインストールされた環境です。第一原理計算、分子動力学計算や有効模型計算など、さまざまな計算物質科学シミュレーションをすぐに始めることができます。MateriApps LIVE!に収録されている計算物質科学アプリケーションは全てDebianパッケージとして公開されており、簡単にceenvにインストールして実行できます。
    
## セットアップ (macOS)

1. Docker Desktop for Macのインストール
    1. https://www.docker.com/products/docker-desktop/ から、Doker Desktop for Macインストーラをダウンロード・インストール

          注: インストーラには、Intel Chip用、Apple Chip用の二種類あるが、使用しているMacに対応したものをダウンロードすること

    2. Docker Desktopを起動する

2. XQuartzのインストール
    1. https://www.xquartz.org からインストーラ(XQuartz-*.dmg)をダウンロード・インストール

    2. XQuartzを起動する (アプリケーション > ユーティリティ > XQuartz)

    3. 「XQuartz」メニューから「環境設定」を選ぶ。「セキュリティ」タブを開き、「接続を認証」と「ネットワーク・クライアントからの接続を許可」にチェックを入れ、環境設定ウインドウを閉じる

    4. いったん、XQuartzを終了する

3. 起動スクリプトのダウンロード

    1. ターミナルを開き、以下を実行する

        ```
        curl -L -O https://sf.net/projects/ceenv/files/docker/ceenv
        chmod +x ceenv
        ```

## ceenvの実行

1. ターミナルを開き、以下を実行する

    ```
    ./ceenv
    ```
    
    注: 初回はDockerイメージのダウンロード・コンテナの作成が行われるため、しばらく時間かかる
    
2. ceenvへのログインが自動的に行われ、プロンプト(`user@ceenv:~$ `)が表示される

3. `exit`でceenvからログアウトする。ceenv上で作成したファイル等は、コンテナを削除しない限り、次回ログイン時にも保持されている

## ceenvとのファイルのやりとり

1. `ceenv`の実行前に、ホストOSで `$HOME/share` ディレクトリを作成しておくと、ceenvと共有される

## ceenvのバージョンアップ

警告: バージョンアップ作業を行うと、追加でインストールしたDebianパッケージなど、`/home/user`以外のファイルは全て消去される

1. 公開されているバージョンと現在インストールされているバージョンの確認

    ```
    ./ceenv list
    ```

2. 最新版へのアップデート(と起動)

    ```
    ./ceenv update
    ```

## ceenvのアンインストール

警告: アンインストール作業を行うと、`/home/user`以外のファイルは全て消去される

1. 現在インストールされているバージョンの確認

    ```
    ./ceenv list
    ```

    以下では、削除するバージョン番号を 4.0 と仮定する

2. ceenvのアンインストール

    ```
    ./ceenv remove 4.0
    ```
    
上記の操作を行っても、`/home/user` 以下は消えない。新しいバージョンのceenvをインストールすると、以前の`/home/user`の内容が保存されている。`/home/user`の内容も完全に削除するには以下を実行する

```
docker volume rm ceenv-vol
```

## 参考資料

* MateriApps LIVE!: FAQ よくある質問 https://github.com/cmsi/MateriAppsLive/wiki/FAQ
