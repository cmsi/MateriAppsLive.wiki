MateriApps LIVE!アプリケーションを通常のDebian Wheezy (amd64)にインストールする方法
===================================================================================

1. /etc/apt/sources.listに以下の3行を追加

   ```
# for MateriApps LIVE!
deb http://exa.phys.s.u-tokyo.ac.jp/archive/MateriApps/apt wheezy main non-free contrib
deb-src http://exa.phys.s.u-tokyo.ac.jp/archive/MateriApps/apt wheezy main non-free contrib
```

2. Debian パッケージのリストを更新

   ```sh
$ sudo aptitude update
```

   "GPGの公開鍵がない"という警告が出るが気にしなくてよい

3. MateriApps LIVE!のGPG公開鍵をインストール

   ```sh
$ sudo aptitude install materiapps-keyring
```

   実行すると"Untrusted packageをインストールしてよいか？"と聞いてくるので、"Yes"と答える

4. 再度、Debian パッケージのリストを更新

   ```sh
$ sudo aptitude update
```

   今回は警告は出ないはず

5. 準備完了

6. 例えば Feram をインストールするには、以下のように実行すればよい
   ```sh
$ sudo aptitude install ferm
```


