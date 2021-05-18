# MateriApps LIVE! に含まれるアプリケーションとツール

\[[English](ApplicationsAndTools-en)/日本語\]

このドキュメントの最新版は https://github.com/cmsi/MateriAppsLive/wiki/ApplicationsAndTools にて公開されています

### 電子状態計算(固体物理分野)
* ABINIT

  擬ポテンシャル法と平面波基底を用いたオープンソースの第一原理計算ライブラリ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/87)]

* AkaiKKR

  グリーン関数法(KKR法)を用いた第一原理計算プログラムパッケージ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/113)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/AkaiKKR)]

  注意事項: MateriApps LIVE! に含まれる AkaiKKR は、試用版という形で著者の許諾を得た上で収録・配布されています. 本格的に利用する場合は、[AkaiKKR 公式ページ](http://kkr.phys.sci.osaka-u.ac.jp/download.cgi)からユーザ登録(無料)の上ご利用ください

* ALAMODE

  格子振動の非調和性を露わに考慮した原子間ポテンシャルを構築するプログラムパッケージ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/151)]
 
* CASINO

  拡散モンテカルロ法に基づくオープンソースの電子状態計算アプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/262)]

  注意事項: MateriApps LIVE! には自動インストールスクリプトのみが含まれています. [CASINOダウンロードページ](https://vallico.net/casinoqmc/download-casino/)からユーザ登録を行い、ダウンロード用一時URL、あるいはユーザ名とパスワードを取得した上で、自動インストールスクリプト(casino-setup)を起動してください

* CIF2Cell

  CIF形式の結晶構造のデータファイルから第一原理計算アプリのインプットファイルの結晶構造部分を生成するツール...  [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/2490)]

* CONQUEST

  密度行列最適化手法に基づくオーダーN法第一原理計算プログラム... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/392)]

* CP2K

  擬ポテンシャル法および全電子計算法に対応したオープンソースの第一原理計算ライブラリ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/413)]

* OpenMX

  原子局在基底と擬ポテンシャルを用いた第一原理計算プログラム... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/594)]

  注意事項: jx, analysis_example, esp, polB 等のツールは/usr/share/openmx/utilにインストールされています

* Quantum ESPRESSO

  擬ポテンシャル法と平面波基底を用いた第一原理計算ライブラリ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/720)]

* RESPACK

  物質の相互作用パラメータを評価する第一原理計算ソフトウェア... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/767)]

  注意事項: XTAPP用のツール strconv, wfn2respack は、それぞれ strconv.respack、wfn2respack.respack という名前でインストールされています

* SALMON

  時間依存密度汎関数理論に基づく実時間・実空間グリッド法を用いた、光励起電子ダイナミクスシミュレータ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/321)]

* xTAPP

  擬ポテンシャル法と平面波基底を用いた第一原理計算ライブラリ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/738)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)]

### 電子状態計算(量子化学分野)
* GAMESS

  非経験的量子化学計算を行うオープンソースアプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/426)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/GAMESS)]
  
  注意事項: MateriApps LIVE! には自動インストールスクリプトのみが含まれています. [GAMESS 公式ページ](http://www.msg.chem.iastate.edu/gamess/download.html)からユーザ登録を行い、ダウンロードパスワードを取得した上で、自動インストールスクリプト(gamess-setup)を起動してください

* SMASH

  オープンソースの大規模並列量子化学計算ソフトウェア... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/344)]
  
### 分子動力学計算
* Gromacs

  生体分子向けにデザインされたオープンソースの分子動力学パッケージ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/663)]

* LAMMPS

  オープンソースの汎用古典分子動力学アプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/596)]

* OCTA

  経済産業省の提案による産学連携プロジェクトで開発されたソフトマテリアルに対する統合的なシミュレータ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/436)]

  注意事項: 利用条件については[「ソフトウェア使用許諾」](https://github.com/cmsi/ma-octa/blob/master/debian/copyright) (/usr/share/doc/octa/License_jp.txt.gz)をご覧ください. また、利用にあたっては、[OCTA BBS](http://49.212.191.63/phpBB/)への登録(無償)が推奨されています.

### 強相関系・有効模型計算
* ALPS

  磁性体や相互作用電子系などの強相関格子模型を取り扱う数値計算ライブラリ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/213)]

  注意事項: 全てのツール、アプリケーション、Pythonモジュールにはパスが通っているので、あらかじめalpsvars.shを読み込む必要はありません。Pythonもalpspythonではなく普通のpythonを使ってください

* DCore

  動的平均場理論による多体量子計算を行うためのツール... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/1003)]

  注意事項: 後処理用のツール(openmx2dcore.py, respack2wan90)は/usr/share/dcore/toolにインストールされています

* DDMRG

  一次元強相関電子系の励起ダイナミクスを総合的に解析する強相関格子模型シミュレータ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/210)]

  注意事項: MateriApps LIVE! に含まれる DDMRG は、試用版という形で著者の許諾を得た上で収録・配布されています。本格的に利用する場合は、著者に連絡を取り最新版のソースコードを入手してください

* DSQSS

  格子上で定義された量子多体系の計算プログラム... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/171)][[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/DSQSS)]

* feram

  強誘電体を対象とした高速分子動力学シミュレーター...  [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/126)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/feram)]

* HPhi

  並列計算機に対応した数値厳密対角化法による有効模型ソルバーパッケージ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/339)]

  注意事項: 後処理用のツール(greenr2k他)は/usr/share/hphi/toolにインストールされています

* mVMC

  多体量子系の有効模型の基底状態を変分モンテカルロ法により求めるパッケージ... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/81)]

  注意事項: 実行バイナリはvmc, vmcdryという名前でインストールされています。前処理・後処理用のツール(greenr2k, respack2wan90.py, UHF, wout2geom.sh)は/usr/share/mvmc/toolにインストールされています

* TeNeS

  テンソルネットワーク法、特にPEPS 波動関数状態と角転送行列くりこみ群法を用いた、二次元量子格子模型の基底状態ソルバー... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/2290)]

* TRIQS/CTHYB

  連続時間量子モンテカルロ法によるオープンソースの不純物問題ソルバー... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/481)]

### 可視化・モデリング・データ解析・補助ツール
* Avogadro

  量子化学計算用の分子モデリング/編集を行うオープンソースアプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/197)]

* BSA

  スケーリング則をデータに適用することで、臨界現象を特徴づける臨界指数等を自動的に決定する... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/167)]

* C-Tools

  密度汎関数理論に基づく第一原理計算アプリケーション(DFTコード)の入力ファイル作成の補助ツール... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/215)]

* CIF2Cell

  CIF形式の結晶構造のデータファイルから第一原理計算アプリのインプットファイルの結晶構造部分を生成するツール... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/2490)]

* OpenDX

  オープンソースの可視化ツール... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/525)]

* OVITO

  分子動力学用に開発された原子・分子の可視化のためのオープンソースアプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/1054)]

* ParaView

  2次元・3次元データの解析・可視化を行うオープンソースアプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/493)]

* Pymol

  生体高分子の可視化を行うアプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/672)]

* Rasmol

  Protein Data Bank (PDB)フォーマット用のシンプルなオープンソースの蛋白質可視化アプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/744)]

* Tapioca

  第一原理計算アプリケーションxTAPPの入力支援・可視化を行うツール... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/411)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/xTAPPTapioca)]

* TRIQS/DFT tools

  密度汎関数法による第一原理計算アプリと動的平均場法の計算アプリTRIQSの間を橋渡しするインターフェイスツール... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/483)]

* VESTA

  Windows, Linux, Mac OS X で動作する結晶構造ならびにグリッドデータの可視化ソフト... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/701)]

  注意事項: VESTA はフリーソフトウェアではありません。使用条件について詳しくは、[VESTA 公式ページ](http://jp-minerals.org/vesta/jp/download.html)をご覧ください。MateriApps LIVE! に含まれる VESTA は、著者の許諾を得た上で収録・配布されています

* VMD

  タンパク質、核酸、脂質二重層などの生体系のモデリング、可視化、解析のためのソフトウェア... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/724)] [[Wiki](https://github.com/cmsi/MateriAppsLive/wiki/VMD)]
  
  注意事項: MateriApps LIVE! には自動インストールスクリプトのみが含まれています。[VMD 公式ページ](http://www.ks.uiuc.edu/Development/Download/download.cgi?PackageName=VMD)からユーザ登録を行い、ユーザ名とパスワードを設定した上で、自動インストールスクリプト(vmd-setup)を起動してください

* Wannier90

  第一原理計算アプリケーションの計算結果から最局在ワニエ関数(MLWF)を求めるプログラム... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/687)]

* XCrySDen

  UNIX系プラットフォームで動作する結晶構造ならびにグリッドデータの可視化のためのオープンソースアプリケーション... [[MateriApps](https://ma.issp.u-tokyo.ac.jp/app/718)]

### OS, 開発ツール, 他

* Debian GNU/Linux基本システム(含LXDEデスクトップ)
* エディタ
    * mousepad, nano, vim, emacs
* 開発ツール
    * gcc, g++, gfortran, python2/3, cmake, git, 他
* ライブラリ
    * blas, boost, eigen3, hdf5, lapack, spglib, 他
