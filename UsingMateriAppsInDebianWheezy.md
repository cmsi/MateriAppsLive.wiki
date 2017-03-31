MateriAppsアプリケーションを通常のDebian Wheezyにインストールする方法
===================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebianWheezy-en)/日本語\]

1. /etc/apt/sources.listに以下の3行を追加

```
# for MateriApps LIVE!
deb http://download.sourceforge.net/project/materiappslive/Debian/apt wheezy main non-free contrib
deb-src http://download.sourceforge.net/project/materiappslive/Debian/apt wheezy main non-free contrib
```

2. Debian パッケージのリストを更新

```sh
$ sudo aptitude update
```

   "GPGの公開鍵がない"という警告が出るが気にしなくてよい

3. MateriApps LIVE!のGPG公開鍵をインストール

```sh
$ wget http://download.sourceforge.net/project/materiappslive/Debian/apt/pool/main/m/materiapps-keyring/materiapps-keyring_20150214-1_all.deb
$ sudo dpkg -i materiapps-keyring_20150214-1_all.deb
```

4. 再度、Debian パッケージのリストを更新

```sh
$ sudo aptitude update
```

   今回は警告は出ないはず

5. MateriAppsアプリケーションのインストール例
    1. alps

    ```sh
    $ sudo aptitude install task-alps
    ```

    2. feram

    ```sh
    $ sudo aptitude install feram
    ```