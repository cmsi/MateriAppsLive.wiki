# Debian Liveの初期設定

## 必要ツールのインストール

* live-buildと関連ツール

        # apt-get install live-build live-boot live-config

* キャッシュ

        # apt-get install apt-cacher-ng

* 動作確認のためのツール

        # apt-get install qemu wodim

* 開発環境

        # apt-get install build-essential cmake-curses-gui gfortran git libatlas-base-dev libboost-all-dev libfftw3-dev libhdf5-serial-dev libqt4-dev ltrace hdf5-tools openmpi-bin ruby subversion

* ドキュメント環境

        # apt-get install texlive-lang-cjk nkf

* markdown関連

        # apt-get install ruby1.9.1-dev
        # gem install github-markdown

* Debian Liveの設定のひな形

        $ git clone http://live.debian.net/git/live-images.git

  live-images/images/lxde-desktop 中の auto と config ディレクトリをコピー