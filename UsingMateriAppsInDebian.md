MateriAppsアプリケーションを通常のDebian Wheezy/Jessieにインストールする方法
===================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. apt-transport-https パッケージのインストール

   ```
   sudo apt-get install apt-transport-https
   ```

2. /etc/apt/sources.list.d/ の下に以下のいずれかのファイルを配置する

   * [materiapps-jessie.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie.list): MateriApps LIVE! repository for Debian 8 (jessie)
   * [materiapps-wheezy.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-wheezy.list): MateriApps LIVE! repository for Debian 7 (wheezy)
   * [materiapps-jessie-test.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie-test.list): test repository for Debian 8 (jessie)
   * [materiapps-wheezy-test.list](http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-wheezy-test.list): test repository for Debian 7 (wheezy)

   例: for Debian 8 (jessie)
   ```
   $ wget http://download.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie.list
   $ sudo cp materiapps-jessie.list /etc/apt/sources.list.d
   ```

3. Debian パッケージのリストを更新

   ```sh
   $ sudo apt-get update
   ```

   "GPGの公開鍵がない"という警告が出るがこの時点では気にしなくてよい

4. MateriApps LIVE!のGPG公開鍵をインストール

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