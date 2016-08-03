# VirtualBox用OVAイメージの作成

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
## MateriApps LIVE! ISOイメージの準備

$HOME/vagrant/dataにMateriApps LIVE!のISOイメージ(例: MateriAppsLive-1.10-x86_64.hybrid.iso, MateriAppsLive-1.10-i386.hybrid.iso)を準備

## Packer設定ファイルの準備

```sh
$ sh $HOME/vagrant/development/MateriAppsLive/packer/setup.sh 1.10 $HOME/vagrant/data
```

Packerテンプレート(malive-x86_64.json, malive-i386.json, malive-ltx-x86_64.json, malive-ltx-i386.json)と、Debianプレコンフィグレーションファイル(preseed.cfg)が$HOME/vagrant/dataに作成される

## Packerの実行

x86_64版を作成する場合

```sh
$ cd $HOME/vagrant
$ packer build data/malive-x86_64.json
```
i386版を作成する場合

```sh
$ cd $HOME/vagrant
$ packer build data/malive-i386.json
```

$HOME/vagrant/output-virtualbox-iso の下に OVA形式の仮想ディスクイメージが作成される。(作成の様子 YouTube -https://youtu.be/lTRf4k97cms)

## 参考になったページ

* Packer - https://www.packer.io
* Packer: In 10 minutes, from zero to bootable VirtualBox Ubuntu 12.04 - http://kappataumu.com/articles/creating-an-Ubuntu-VM-with-packer.html
* Debianのインストールを自動化 - http://www.nofuture.tv/linux/debianautoinstall
* packerのtemplateを1から作ってみた - http://blog.n-z.jp/blog/2014-02-11-packer-template.html