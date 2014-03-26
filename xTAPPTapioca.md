# xTAPP & TAPIOCA

## Webページ

 * MateriApps (xTAPP): http://ma.cms-initiative.jp/ja/listapps/xtapp
 * MateriApps (TAPIOCA): http://ma.cms-initiative.jp/ja/listapps/tapioca

## ディレクトリ構造

 * xTAPPのサンプル: /usr/share/xtapp/sample
 * 擬ポテンシャル: /usr/share/xtapp/pseudo-potential
 * Tapioca のサンプル: /usr/share/tapioca/sample

## 実行方法

 * xTAPPのプログラム・ユーティリティーは全てデフォルトでパスが通っている。

        inipot …

 * Tapiocaは、コマンドラインからtapiocaと入力するか、右下のメニューから起動(MateriApps > tapioca)

### 実行例1

       mkdir $HOME/xtapp
       cp /usr/share/xtapp/check/* $HOME/xtapp
       cd $HOME/xtapp
       sh si.sh

### 実行例2

       cd $HOME/xtapp
       sh quartz.sh

## 実装上の注意点

 * gfortranでは、環境変数による実ファイルとUNITの割り当ては自動的には行われない。しかし、MateriApps LIVE!版のxTAPPでは、giounitライブラリ (https://github.com/wistaria/giounit) を利用して、Intelコンパイラなどの場合と同様に使えるようになっている。
 * gfortranでは、ネームリストの右辺値が文字列の場合、二重引用符で囲まないとエラーとなる。xTAPPのマニュアル・チュートリアルの中には、入力ファイルが二重引用符なしで書かれているものがまだまだのこっているので注意が必要。