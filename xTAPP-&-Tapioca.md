## ディレクトリ構造

 * xTAPPのサンプル: /usr/share/xtapp/sample
 * 擬ポテンシャル: /usr/share/xtapp/pseudo-potential
 * Tapioca のサンプル: /usr/share/tapioca/sample

## 実行方法

 * xTAPPのプログラム・ユーティリティーは全て、xtappというラッパーを通して起動するようになっている。(他のプログラムと名前がぶつかるのを避けるため)  例)

        xtapp inipot …

・Tapiocaは、コマンドラインからtapiocaと打つか、右下のメニューから起動(MateriApps > tapioca)

### 実行例1

       mkdir $HOME/xtapp
       cp /usr/share/xtapp/check/* $HOME/xtapp
       cd $HOME/xtapp
       sh si.sh
       gnuplot -p bandfig.gp

### 実行例2

       cd $HOME/xtapp
       sh quartz.sh