1. 4GB以上(8GB以上を推奨)のUSBメモリを準備
2. iso イメージをダウンロード (以下 MateriAppsLive-1.0.hybrid.iso とする)
3. dd を用いて、USB メモリへ書き込む (書き込む前に、デバイス名が正しいか十分確認すること)

         dd if=MateriAppsLive-1.0.hybrid.iso of=/dev/sdb bs=4M
4. persistence 用パーティションを作成するために fdisk を起動

         fdisk /dev/sdb
5. 「p」を押して、現在のパーティションテーブルを確認

         Device    Boot      Start         End      Blocks   Id  System 
         /dev/sdb1   *           1        1014     1573712   17  Hidd HPFS/NTFS
6. sdb1 の後に persistent 領域(/dev/sdb2)を作成 (「n」→「p」→「1015」→リターン)
7. 「w」を押して、パーティションテーブルを書き込み、終了
8. ext4 ファイルシステムを作成

         mkfs.ext4 /dev/sdb2 -L persistence
9. persistence.conf を作成

         mount /dev/sdb2 /mnt
         echo "/home" > /mnt/persistence.conf
         umount /mnt

参考文献: http://live.debian.net/manual/stable/html/live-manual/the-basics.en.html#186