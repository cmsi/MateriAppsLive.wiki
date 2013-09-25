# Debian Liveの初期設定

## 必要ツールのインストール

* live-buildと関連ツール

        # apt-get install live-build live-boot live-config

* キャッシュ

        # apt-get install apt-cacher-ng

* 動作確認のためのツール

        # apt-get install qemu wodim

* Debian Liveの設定のひな形

        $ git clone http://live.debian.net/git/live-images.git

  live-images/images/lxde-desktop 中の auto と config ディレクトリをコピー
