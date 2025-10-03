# Environment for MateriApps LIVE! Development

## Versions of Software/ソフトウェアのバージョン

- VirtualBox 7.2.2
- Packer 1.14.2
- Check versions/バージョン確認
  ```sh
  VBoxManage -v; packer --version
  ```

## Debian仮想環境の準備

### VirtualBox, Packerのインストール (macOS)

1. Homebrewを使う場合 (packerはインストールできない)
   ```
   brew install --cask virtualbox
   ```

1. VirtualBox のインストール https://www.virtualbox.org/wiki/Downloads
1. Packer のインストール https://www.packer.io/downloads.html
   ```sh
   VERSION=1.14.2
   ARCH=$(arch | sed 's/i386/amd64/')
   curl -L -o $HOME/Downloads/packer_${VERSION}_darwin_${ARCH}.zip https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_darwin_${ARCH}.zip
   open $HOME/Downloads/packer_${VERSION}_darwin_${ARCH}.zip
   sudo mkdir -p /opt/packer-${VERSION}
   sudo cp $HOME/Downloads/packer_${VERSION}_darwin_${ARCH}/packer /opt/packer-${VERSION}
   sudo rm -f /opt/packer
   sudo ln -s packer-${VERSION} /opt/packer
   /opt/packer/packer plugins install github.com/hashicorp/virtualbox
   ```

   環境変数PATHに /opt/packer を追加

### VirtualBox, Packerのインストール (Debian/Ubuntu)

1. VirtualBox のインストール (参考資料: https://wiki.debian.org/VirtualBox#Debian_10_.22Buster.22)
   ```sh
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/oracle_vbox_2016.asc] http://download.virtualbox.org/virtualbox/debian $(lsb_release -sc) contrib" > virtualbox.list
   wget https://www.virtualbox.org/download/oracle_vbox_2016.asc
   sudo cp virtualbox.list /etc/apt/sources.list.d/
   sudo cp oracle_vbox_2016.asc /etc/apt/keyrings/
   rm -f virtualbox.list oracle_vbox_2016.asc
   sudo apt update
   sudo apt -y install virtualbox-7.2
   ```

1. Packer のインストール
   ```sh
   VERSION=1.14.2
   sudo apt install unzip
   sudo mkdir -p /opt/packer-${VERSION}
   cd /opt/packer-${VERSION}
   sudo curl -L -o packer_${VERSION}_linux_amd64.zip https://releases.hashicorp.com/packer/${VERSION}/packer_${VERSION}_linux_amd64.zip
   sudo unzip packer_${VERSION}_linux_amd64.zip
   ```
   ```sh
   sudo rm -f packer_${VERSION}_linux_amd64.zip
   sudo rm -f /opt/packer
   sudo ln -s packer-${VERSION} /opt/packer
   /opt/packer/packer plugins install github.com/hashicorp/virtualbox
   ```
   環境変数PATHに /opt/packer を追加

## Debian Liveの設定のひな形

```sh
git clone http://live.debian.net/git/live-images.git
```

live-images/images/lxde-desktop 中の auto と config ディレクトリをコピー