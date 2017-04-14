# AkaiKKR (Machikaneyama2002)

## ライセンス

> This AkaiKKR binary package is built and distributed for trial use on MateriApps LIVE! For extensive use or production run, please register yourself at the AkaiKKR officialweb site and use the recent official source code.

## Webページ

* MateriApps: http://ma.cms-initiative.jp/ja/listapps/akaikkr
* AkaiKKR: http://kkr.phys.sci.osaka-u.ac.jp/jp/

## サンプルファイル

* /usr/share/machkkr/in

## AkaiKKR の実行方法

  1. /usr/share/akaikkr/in をカレントディレクトリにコピー

      ```sh
      cp -rp /usr/share/akaikkr/in .
      ```
  2. out ディレクトリと data ディレクトリを作成

      ```sh
      mkdir out data
      ```

  3. 実行例

      ```sh
      specx < in/co
      ```