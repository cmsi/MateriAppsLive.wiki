# VirtualBox用OVAイメージの作成




## VirtualBox, Packerのインストール

参照: [Debian Live開発・テスト環境の整備](DebianLiveSetup)

## バージョンの確認

* ```packer2/version.sh``` を確認する

## Debian Installer のダウンロード

* 適当なフォルダに移動し、```packer2/download.sh```を実行

## 必要なファイルの準備

* Debian Installer をダウンロードしたフォルダで、```packer2/setup.sh```を実行

## Packerの実行

```
sh build.sh
```

==== 以下の情報は version 1 用 ====

## MateriApps LIVE! ISOイメージの準備

$HOME/vagrant/dataにMateriApps LIVE!のISOイメージ(例: MateriAppsLive-1.11-amd64.hybrid.iso, MateriAppsLive-1.11-i386.hybrid.iso)を準備

## Packer設定ファイルの準備

```sh
$ cd $HOME/vagrant/data
$ sh ../development/MateriAppsLive/packer/setup.sh 1.11
```

Packerテンプレート(malive-amd64.json, malive-i386.json, malive-ltx-amd64.json, malive-ltx-i386.json)と、Debianプレコンフィグレーションファイル(preseed.cfg)が$HOME/vagrant/dataに作成される

## Packerの実行

64ビット版を作成する場合

```sh
$ cd $HOME/vagrant/data
$ packer build malive-amd64.json
```
32ビット版を作成する場合

```sh
$ cd $HOME/vagrant/data
$ packer build malive-i386.json
```

$HOME/vagrant/data/output-virtualbox-iso の下に OVA形式の仮想ディスクイメージが作成される。(作成の様子 YouTube -https://youtu.be/lTRf4k97cms)

## 参考になったページ

* Packer - https://www.packer.io
* Packer: In 10 minutes, from zero to bootable VirtualBox Ubuntu 12.04 - http://kappataumu.com/articles/creating-an-Ubuntu-VM-with-packer.html
* Debianのインストールを自動化 - http://www.nofuture.tv/linux/debianautoinstall
* packerのtemplateを1から作ってみた - http://blog.n-z.jp/blog/2014-02-11-packer-template.html