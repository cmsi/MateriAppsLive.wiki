# Quantum ESPRESSO のチュートリアル

http://www.stat.phys.titech.ac.jp/SATL_qe_tutorial/index.html に良いチュートリアルがあります。以下 MateriApps LIVE! でこのチュートリアルを実行する場合の諸注意です。

* Sec.1, Sec.2 この節の作業は不要です
* Sec.3
  * 擬ポテンシャルのファイル C.pz-van_ak.UPF は、 http://www.quantum-espresso.org/wp-content/uploads/upf_files/C.pz-van_ak.UPF からダウンロード可能
  * 実行時にパスの指定は不要。例えば「~/espresso-5.0.2/bin/pw.x」のかわりに「pw.x」だけでOK
  * 3.2.band計算の入力ファイル「graphene.nscf.in」内の擬ポテンシャルファイルの拡張子は大文字「UPF」にする必要あり
  * gnuplot の出力(band.eps等)を表示するには「evince」を利用
