#VMware PlayerでのMateriApps LIVE!の利用方法

MateriApps LIVE!をVMware Playerで使用する方法に関して説明しています。

1. [VMware PlayerのLive起動](#boot)
2. [VMWare　Playerへのインストール](#install)

## <a name="boot"></a>1. VMware PlayerのLive起動

1. VMware Playerを起動します。

2. 「新規仮想マシンの作成」をクリックします。
![fig1](VMWarePlayer_Img1.png)
  
3. 「インストーラディスクイメージファイル」にチェックを入れ、「参照」ボタンを押下してください。
![fig2](VMWarePlayer_Img2.png)
  
4. MateriAppsLive-xxx.hybrid.isoを選択し、「開く」ボタンを押下します。MateriAppsLive-***.hybrid.isoは、MateriApps LIVE!をダウンロード時に指定されたフォルダにあります（デフォルト設定では「ダウンロード」フォルダにあります）。
![fig3](VMWarePlayer_Img3.png)
  
5. 「次へ」ボタンをクリックし、「ゲストOSの選択」画面へ進んでください。
![fig4](VMWarePlayer_Img4.png)

6. 「Linux」をチェックし、「バージョン」のリストから「Debian 6」を選びます。「次へ」ボタンをクリックし、「ディスク容量の指定」画面へ進んでください。
![fig5](VMWarePlayer_Img5.png)
  
7. 「ディスク最大サイズ」及び仮想ディスクファイルの格納形式を選んでください。特に指定がないようであれば、デフォルト設定の20.0GB, 「仮想ディスクを単一ファイルとして格納」にチェックを入れてください。「次へ」ボタンを押下し、「仮想マシンを作成する準備完了」画面へ進んでください。
![fig6](VMWarePlayer_Img6.png)  

8. 設定を確認した上で問題がなければ「完了」ボタンを押下してください。画面がVMware Playerのホームに戻ります。
![fig7](VMWarePlayer_Img7.png)  

  
9. 「Debian 6」を選択し、「仮想マシンの再生」ボタンを押下すると、MateriApps LIVE!の起動画面が表示されます。「Debian 6」を選択し、「仮想マシンの再生」ボタンを押下すると、MateriApps LIVE!の起動画面が表示されます。
![fig8](VMWarePlayer_Img8.png)  
  
10. メニューから「Live (amd64 LANG=ja KBD=jp)」をキーボードで選び、Enterキーを押下します。黒い背景の上を英語や数字が表示されます。しばらく時間が経過すると、MateriApps LIVE!の起動画面が表示されます。
![fig9](VMWarePlayer_Img9.png)  
  
以上が、VMware Playerを使ったMateriApps LIVE!の起動方法となります。


## <a name="install"></a>2. VMWare Playerへのインストール
1. VMware Player上でMateriApps LIVE!をライブ起動します。
![fig10](MALIVE-install-1.png)

2. メニューから「Advanced options」をキーボードで選びEnterキーを押下します。
![fig11](MALIVE-install-2.png)

3. 「Graphical install」をキーボードで選び、Enterキーを押下します。

4. 「Select a language」で「Japanese」を選択し、「Continue」ボタンを押下します。
![fig12](MALIVE-install-3.png)

5. 「場所の選択」で「日本」を選択し、「続ける」ボタンを押下します。
![fig13](MALIVE-install-4.png)

6. 「キーボードの設定」で「日本語」を選択し、「続ける」ボタンを押下します。
![fig14](MALIVE-install-5.png)

7. 「ユーザーとパスワードのセットアップ」で「rootのパスワード」、「確認のため、再度パスワードを入力してください」の欄に適切なパスワードを設定し、「続ける」ボタンを押下します。
![fig15](MALIVE-install-6.png)

8. 「ディスクのパーティショニング」で「ガイド・ディスク全体を使う」を選択し、「続ける」ボタンを押下します。
![fig16](MALIVE-install-7.png)

9. 「すべてのファイルを1つのパーティションに」を選択し、「続ける」ボタンを押下します。
![fig17](MALIVE-install-8.png)

10.  「パーティショニングの終了とディクスへの変更の書き込み」を選択し、「続ける」ボタンを押下します。
![fig18](MALIVE-install-9.png)

11. 「ディスクに変更を書き込みますか？」という項目で「はい」にチェックを入れ、「続ける」ボタンを押下します。これでインストールが開始されます。
![fig19](MALIVE-install-10.png)

12. 「システムのインストール」ではしばらく時間が経過すると、「ハードディスクへのGRUBブートローダのインストール」が表示されます。
![fig20](MALIVE-install-11.png)

13. 「はい」を選択し、「続ける」ボタンを押下するとインストールの完了です。
![fig21](MALIVE-install-12.png)

14. 「インストールの完了」と表示されますので、「続ける」ボタンを押下するとインストールが終了します。
![fig22](MALIVE-install-13.png)

以上が、MateriApps LIVE!のVMware Playerへのインストール方法となります。