# VirtualBox用OVAイメージの作成

## VirtualBox, Packerのインストール

参照: [Debian Live開発・テスト環境の整備](DebianLiveSetup)

## バージョンの確認

* ```config/version.sh``` を確認する

## Debian Installer のダウンロード

* 適当なフォルダに移動し、```packer/download-10.sh``` と ```packer/download-11.sh``` を実行

## 必要なファイルの準備

* Debian Installer をダウンロードしたフォルダで、```packer/setup.sh```を実行

## Packerの実行

```
sh build-all.sh
```

## 参考になったページ

* Packer - https://www.packer.io
* Packer: In 10 minutes, from zero to bootable VirtualBox Ubuntu 12.04 - http://kappataumu.com/articles/creating-an-Ubuntu-VM-with-packer.html
* Debianのインストールを自動化 - http://www.nofuture.tv/linux/debianautoinstall
* packerのtemplateを1から作ってみた - http://blog.n-z.jp/blog/2014-02-11-packer-template.html