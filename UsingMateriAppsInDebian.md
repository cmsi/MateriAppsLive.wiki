MateriAppsアプリケーションを通常のDebian Stretch/Jessie/Wheezyにインストールする方法
===================================================================================

\[[English](https://github.com/cmsi/MateriAppsLive/wiki/UsingMateriAppsInDebian-en)/日本語\]

1. apt-transport-https パッケージのインストール
   ```sh
   sudo apt-get update
   sudo apt-get -y install apt-transport-https
   ```

1. /etc/apt/sources.list.d/ の下に以下のいずれかのファイルを配置する

   * [materiapps-stretch.list](http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-stretch.list): MateriApps LIVE! repository for Debian 9 (stretch)
   * [materiapps-jessie.list](http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie.list): MateriApps LIVE! repository for Debian 8 (jessie)
   * [materiapps-wheezy.list](http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-wheezy.list): MateriApps LIVE! repository for Debian 7 (wheezy)
   * [materiapps-stretch-test.list](http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-stretch-test.list): test repository for Debian 9 (stretch) (開発者専用)
   * [materiapps-jessie-test.list](http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-jessie-test.list): test repository for Debian 8 (jessie) (開発者専用)
   * [materiapps-wheezy-test.list](http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-wheezy-test.list): test repository for Debian 7 (wheezy) (開発者専用)

   例) for Debian 9 (stretch)
   ```sh
   wget http://jaist.dl.sourceforge.net/project/materiappslive/Debian/sources/materiapps-stretch.list
   sudo cp materiapps-stretch.list /etc/apt/sources.list.d
   ```

1. Debian パッケージのリストを更新

   ```sh
   sudo apt-get update
   ```

   "GPGの公開鍵がない"という警告が出るがこの時点では気にしなくてよい

1. MateriApps LIVE!のGPG公開鍵パッケージをインストール

   ```sh
   sudo apt-get --allow-unauthenticated install materiapps-keyring
   ```

1. 再度、Debian パッケージのリストを更新

   ```sh
   sudo apt-get update
   ```

   今回は警告は出ないはず

1. MateriAppsアプリケーションのインストール例
    1. alps

       ```sh
       sudo apt-get install task-alps
       ```

    1. feram

       ```sh
       sudo apt-get install feram
       ```
