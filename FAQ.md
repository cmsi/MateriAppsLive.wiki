# FAQ Frequently Asked Questions / よくある質問

* [Login and Logout / ログイン・ログアウト](#login)
* [Keyboard / キーボード](#keyboard)
* [Japanese Input / 日本語入力](#japanese)
* [Teminal / ターミナル](#terminal)

***

* <a name="login"></a>Login and Logout / ログイン・ログアウト
  * ログインやスクリーンセーバーからの復帰に必要なユーザ名とパスワードが分からない
    * Login (ユーザ名): ```user```
    * Password (パスワード): ```live```

  * MateriApps LIVE!の終了方法が分からない

    画面右下の赤いボタンをクリックしたのち、「Shutdown」ボタンを押す

***

* <a name="keyboard"></a>Keyboard / キーボード
  * 起動後にキーボードのレイアウトを日本語に変更したい

         setxkbmap -layout jp

  * 起動後にキーボードのレイアウトを英語に変更したい

         setxkbmap -layout us

  * キーボードの CapsLock と Control を入れ替えたい

         setxkbmap -option ctrl:swapcaps

***

* <a name="japanese"></a>Japanese Input/ 日本語入力
  * viで日本語入力したい
    1. 画面右下の CPU Usage Monitor グラフのすぐ右にあるアイコンをクリックして、出現したメニューから Mozc を選択
    2. Shift+space (もしくは、半角/全角キー)で日本語入力/英語入力を切り替えられる
    
    vi内で日本語を入力するには、あらかじめ英語入力で "I" (Insert Mode)に切り替えておく必要があることに注意

  * emacsで日本語入力したい
    1. emacsを立ち上げる
    2. Ctrl + \\ (バックスラッシュ) を入力
    3. "Input method: " ときかれるので、"japanese" と入力 ("j" と打ったのち TAB で補完できる)
    4. Ctrl + \\ (バックスラッシュ) で日本語入力/英語入力を切り替えられる

***

* <a name="terminal"></a>Terminal / ターミナル
  * メニューには、Xterm, UXTerminal, LXTerminal, Terminal などたくさんの種類のターミナルがあるが、どれを使えばよいか？
    * Accessories の中にある LXTerminal がフォントなどがきれいでおすすめ
