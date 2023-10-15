1. Virtual Machine: `停止`
2. `ディスク` -> OSディスクを選択 -> `サイズおよびパフォーマンス` -> `128GiB` などを選択、`保存`
3. Virtual Machine に戻り、`開始`
4. VMにssh接続し、ルートディスクが増えていることを確認
```
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       124G   19G  106G  16% /
tmpfs           7.8G  168K  7.8G   1% /dev/shm
tmpfs           3.2G  988K  3.2G   1% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/sda15      105M  6.1M   99M   6% /boot/efi
/dev/sdb1       147G   32K  140G   1% /mnt
tmpfs           1.6G   12K  1.6G   1% /run/user/1000
```