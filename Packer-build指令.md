- 安裝需要的extension:
```shell
packer init <你的腳本檔案>
```

- 驗證你的packer腳本是否有語法錯誤。
```shell
packer validate <你的腳本檔案>
```

- Build你的腳本中的特定source(不指定就會全都編譯)
```shell
packer build -only=<你使用的provider>.<你的vm名稱，見source block中的第二個參數> <你的腳本檔案>
```
e.g.
source block長這樣:
```hcl
source "qemu" "practice-vm" {
    ...
}
```
指令就會變成
```shell
packer build -only=qemu.practice-vm <你的腳本檔案>
```