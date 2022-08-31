# MateriApps LIVE! (Docker版)

\[[English](MateriAppsLive-ova-en)/日本語\]

本ドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/MateriAppsLive-docker にあります。

注: MateriApps LIVE! Docker版はまだ実験版です。まだ、限られたアプリ(Quantum ESPRESSO, gnuplot)しかインストールされていません。

[MateriApps LIVE! (Docker版)](http://cmsi.github.io/MateriAppsLive/)はDocker上で動作するMateriApps LIVE!イメージです。計算物質科学アプリケーションのハンズオン環境としてだけでなく、UNIX全般(UNIXコマンド, ネットワーク, Emacs, Gnuplot)、プログラミング(C, C++, Fortran)などの実習環境として使うことも想定して製作・配布しています。

VirtualBox版はIntel Mac/Windowsでしか動作しませんが、Docker版はIntel/Apple M1のいずれのMacでも動作します。(Windowsでも動作するはずですが、スクリプト未整備です)

 * [MateriApps](http://ma.cms-initiative.jp)とは?

    日本国内において、計算物質科学シミュレーションのための、高性能・高精度な手法・ソフトウェアが数多く開発されています。しかしながら、実験家・企業研究者にその存在が伝わっておらず、主として海外製の公開ソフトウェア・商用ソフトウェアが使われているのが現状です。物質科学シミュレーションのポータルサイトMateriAppsでは、これまでにあまり知られていなかった国内外で開発された物質科学アプリケーション、あるいは今後開発されるアプリケーションを紹介しています。

 * [MateriApps LIVE!](http://cmsi.github.io/MateriAppsLive/)とは?

    公開ソフトウェアを試そうとしたとき、ソフトウェアのインストールそのものが大きな障害となっているのも事実です。MateriApps LIVE!は、手持ちのノートPCなどを用いて、気軽に計算物質科学アプリケーションを試せる環境を提供します。MateriAppsアプリケーション、OS (Debian GNU/Linux)、エディタ、可視化ツールなど、チュートリアルを始めるのに必要な環境が全て一つのイメージファイルに収められており、ブートするだけで簡単に使うことができます。

## セットアップ (macOS)

1. Docker Desktop for Macのインストール
    1. https://www.docker.com/products/docker-desktop/ から、Doker Desktop for Macインストーラをダウンロード・インストール

          注: インストーラには、Intel Chip用、Apple Chip用の二種類あるが、使用しているMacに対応したものをダウンロードすること

    2. Docker Desktopを起動する

2. XQuartzのインストール (optional)
    1. https://www.xquartz.org からインストーラ(XQuartz-2.8.2.dmg)をダウンロード・インストール

    2. XQuartzを起動する (アプリケーション > ユーティリティ > XQuartz)

    3. 「XQuartz」メニューから「環境設定」を選ぶ。「セキュリティ」タブを開き、「接続を認証」と「ネットワーク・クライアントからの接続を許可」にチェックを入れ、環境設定ウインドウを閉じる

    4. いったん、XQuartzを終了する

3. 起動スクリプトのダウンロード。ターミナルを開き、以下を実行する

      ```
      curl -L -O https://sf.net/projects/materiappslive/files/docker/malive
      chmod +x malive
      ```

## MateriApps LIVE!の実行

1. ターミナルを開き、以下を実行する

    ```
    ./malive
    ```
    
    注: 初回はDockerイメージのダウンロード・コンテナの作成が行われるため、しばらく時間かかる
    
2. MateriApps LIVE!へのログインが自動的に行われ、プロンプト(`user@malive:~$ `)が表示される

3. MateriApps LIVE!上でシミュレーション等を実行

4. `exit`でMateriApps LIVE!からログアウトする。MateriApps LIVE!上で作成したファイル等は、コンテナを削除しない限り、次回ログイン時にも保持されている

## <a name="sharing"></a>MateriApps LIVE!とのファイルのやりとり

1. `malive`の実行前に、ホストOSで `$HOME/share` ディレクトリを作成しておくと、MateriApps LIVE!と共有される

## MateriApps LIVE!のアンインストール

警告: コンテナ・イメージを削除すると、 /home/user 以外のファイルは全て消去される

1. アンインストールするMateriApps LIVE!のバージョン(TAG)の確認

    ターミナルで以下を実行する。TAGの欄に表示されている数字(4.0, 4.1b0等がバージョン番号)

    ```
    docker images malive
    ```

    以下では、削除するバージョン番号を 4.0 と仮定する

2. コンテナの削除

    ```
    docker container rm malive-4.0
    ```
    
3. イメージの削除

    ```
    docker rmi malive:4.0
    ```

4. キャッシュファイルの削除

    ```
    docker system prune -f
    ```
    
上記の操作を行っても、`/home/user` 以下は消えず、新しいバージョンのMateriApps LIVE!をインストールすると、以前の`/home/user`の内容が保存されている。`/home/user`の内容も完全に削除するには以下を実行する

```
docker volume rm malive-vol
```


## 参考資料

* MateriApps LIVE!: FAQ よくある質問 https://github.com/cmsi/MateriAppsLive/wiki/FAQ
* MateriApps LIVE!: はじめの一歩 https://github.com/cmsi/MateriAppsLive/wiki/GettingStarted
