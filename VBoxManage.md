# VBoxManageコマンド

* 仮想マシン一覧: ```VBoxManage list vms```
* 設定一覧: ```VBoxManage showvminfo vmname```

## 設定

* Graphics controllerをVMSVGAへ: ```VBoxManage modifyvm vmname --graphicscontroller vmsvga```
* ディスプレイのスケールを2.0へ: ```VBoxManage setextradata vmname GUI/ScaleFactor 2.0```
* ディスプレイの解像度を1152x764へ: ```VBoxManage controlvm vmname setvideomodehint 1152 764 32```
