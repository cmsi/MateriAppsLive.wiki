# DSQSS

## 実行方法

* 公式wiki: https://github.com/qmc/dsqss/wiki/%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95
    * `hamgen_H`, `dla_alg`, `lattgene`, `lattgene-P`, `dla`, `dla_P`, `inp_gene` はすべて、デフォルトでパスの通ったところ(`/usr/bin/`)においてある。
* 入力ファイル(`*.inp`)の雛形として、 `/usr/share/dsqss/samples/manual_run/qmc.inp.org` をコピーしてくると良い。

## チュートリアル

* 公式wiki : https://github.com/qmc/dsqss/wiki/%E8%A8%88%E7%AE%97%E4%BE%8B

ここでは単純なサンプルとして、S=1/2 反強磁性ハイゼンベルグダイマーの計算をおこなう。

    # （局所）ハミルトニアンを設定
    # S=1/2, J=-0.5 (反強磁性), H=0 （ゼロ磁場）
    $ hamgen_H 1 -0.5 0.0
    $ dla_alg
    
    # 格子+逆温度を設定
    # D=1次元, L=2 （ダイマー）, 逆温度beta=10.0
    $ lattgene 1 2 10.0
    
    # モンテカルロサンプル数などが書かれた入力ファイルの雛形をコピーしてくる
    # 必要ならば適宜修正
    $ cp /usr/share/dsqss/samples/manual_run/qmc.inp.org qmc.inp
    
    # 計算を実行
    $ dla qmc.inp
    
    # 計算結果（エネルギー）を出力
    # 平均値と統計誤差（エラーバー）の組が得られる
    $ grep ene sample.log.000

自動生成される格子が周期境界条件なので、L=2 では二重カウントされるために J=-0.5 としていることと、出力されるエネルギーがサイトあたりのものであることに注意。

## 参考URL

* DSQSS: https://github.com/qmc/dsqss/wiki/
* MateriApps - DSQSS: http://ma.cms-initiative.jp/ja/listapps/dsqss/