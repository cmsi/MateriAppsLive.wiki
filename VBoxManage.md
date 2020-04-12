# VBoxManageコマンド

* 仮想マシン一覧: ```VBoxManage list vms```
* 設定一覧: ```VBoxManage showvminfo vmname```

## 設定

* Graphics controllerをVMSVGAへ: ```VBoxManage modifyvm vmname --graphicscontroller vmsvga```
* ディスプレイの解像度を1280x800へ: ```VBoxManage controlvm vmname setvideomodehint 1280 800 32```
* ディスプレイのスケールを2.0へ: ```VBoxManage setextradata vmname GUI/ScaleFactor 2.0```