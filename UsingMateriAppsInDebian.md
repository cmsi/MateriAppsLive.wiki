MateriAppsアプリケーションを通常のDebian Wheezy/Jessieにインストールする方法
===================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. /etc/apt/sources.list.d/ の下に以下のいずれかのファイルを配置する

   * [materiapps-2-jessie.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-2-jessie.list): MateriApps LIVE! version 2 for Debian 8 (jessie)
   * [materiapps-2-wheezy.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-2-wheezy.list): MateriApps LIVE! version 2 for Debian 7 (wheezy)
   * [materiapps-1-wheezy.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-1-wheezy.list): MateriApps LIVE! version 1 [only for Debian7 (wheezy)]
   * [materiapps-2-jessie-test.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-2-jessie-test.list): test repository of MateriApps LIVE! version 2 for Debian 8 (jessie)
   * [materiapps-2-wheezy-test.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-2-wheezy-test.list): test repository of MateriApps LIVE! version 2 for Debian 7 (wheezy)

   例: MateriApps LIVE! version 2 for Debian 8 (jessie)
   ```
   $ wget http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-2-jessie-test.list
   $ sudo cp materiapps-2-jessie-test.list /etc/apt/sources.list.d
   ```

2. Debian パッケージのリストを更新

   ```sh
   $ sudo apt-get update
   ```

   "GPGの公開鍵がない"という警告が出るがこの時点では気にしなくてよい

3. MateriApps LIVE!のGPG公開鍵をインストール

   ```sh
   $ sudo apt-get --allow-unauthenticated install materiapps-keyring
   ```

4. 再度、Debian パッケージのリストを更新

   ```sh
   $ sudo apt-get update
   ```

   今回は警告は出ないはず

5. MateriAppsアプリケーションのインストール例
    1. alps

       ```sh
       $ sudo apt-get install task-alps
       ```

    2. feram

       ```sh
       $ sudo apt-get install feram
       ```