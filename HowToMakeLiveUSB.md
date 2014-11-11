# ライブUSBの作成方法

1. 4GB以上(8GB以上を推奨)のUSBメモリを準備
2. ISOイメージをダウンロード. (以下、MateriAppsLive-1.4.hybrid.isoとする)
3. ddを用いて、USBメモリへ書き込む. (書き込む前に、デバイス名が正しいか十分確認すること! **dd時にデバイス名を間違えるとHDDの内容が全て消えます!**)
    * Linuxの場合

            df (もしくは fdisk -l)

      で、デバイス名を確認する(ここでは /dev/sdb とする)。次に dd を用いて、ISOディスクイメージをUSBメモリに書き込む

          dd if=MateriAppsLive-1.4.hybrid.iso of=/dev/sdb bs=4M

    * Mac OS Xの場合

            diskutil list

      で、デバイス名を確認する(ここでは /dev/disk1 とする)。書き込む前に /dev/disk1s1 を unmount する

          diskutil umount /dev/disk1s1

      次に dd を用いて、ISOディスクイメージをUSBメモリに書き込む (bs=4m の m が小文字であることに注意)

          dd if=MateriAppsLive-1.4.hybrid.iso of=/dev/disk1 bs=4m

4. persistence用パーティションを作成するためにfdiskを起動

         fdisk /dev/sdb

5. 「p」を押して、現在のパーティションテーブルを確認

         Device    Boot      Start         End      Blocks   Id  System 
         /dev/sdb1   *           1        1014     1573712   17  Hidd HPFS/NTFS

6. sdb1の後にpersistent領域(/dev/sdb2)を作成 (「n」→「p」→「1015」→リターン)
7. 「w」を押して、パーティションテーブルを書き込み、終了
8. ext4ファイルシステムを作成

         mkfs.ext4 /dev/sdb2 -L persistence

9. persistence.confを作成

         mount /dev/sdb2 /mnt
         echo "/ union" > /mnt/persistence.conf
         umount /mnt

新たに作成したファイル、修正したファイルなどは/dev/sdb2に記録され、再起動後も保存される

参考文献: http://live.debian.net/manual/stable/html/live-manual/the-basics.en.html#186