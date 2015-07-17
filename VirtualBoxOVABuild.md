# VirtualBox用OVAイメージの作成

## ディレクトリの準備

$HOME/malive にMateriApps LIVE!のISOイメージ(例: MateriAppsLive-1.5-x86_64.hybrid.iso)、Packerテンプレート([malive_64.json](https://github.com/cmsi/MateriAppsLive/blob/develop/packer/malive_64.json))、Debianプレコンフィグレーションファイル([preseed.cfg](https://github.com/cmsi/MateriAppsLive/blob/develop/packer/preseed.cfg))を準備

## VirtualBoxのインストール・アップデート

1. https://www.virtualbox.org から VirtualBox の最新版をダウンロード・インストール

## Packerのインストール・アップデート

1. https://www.packer.io/downloads.html から Packer の最新版をダウンロード
2. /opt/packer の下に展開
3. /opt/packer を環境変数 PATH に追加する
4. 動作確認

```sh
$ packer version
```

## Packerの実行

```sh
$ cd $HOME
$ packer build malive/malive_64.json
```

$HOME/output-virtualbox-iso の下に OVA形式の仮想ディスクイメージが作成される。(作成の様子 YouTube -https://youtu.be/lTRf4k97cms)


## 参考になったページ

* Packer - https://www.packer.io
* Packer: In 10 minutes, from zero to bootable VirtualBox Ubuntu 12.04 - http://kappataumu.com/articles/creating-an-Ubuntu-VM-with-packer.html
* Debianのインストールを自動化 - http://www.nofuture.tv/linux/debianautoinstall
* packerのtemplateを1から作ってみた - http://blog.n-z.jp/blog/2014-02-11-packer-template.html