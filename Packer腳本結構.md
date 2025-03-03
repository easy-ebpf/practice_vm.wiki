# Packer腳本基本元素(block)
- `packer`: 如果你有用到一些擴充功能，就要在這裡加入新的block。e.g. 你要用`virtualbox-iso`從ISO開始裝VM，就要定義virtualbox在`required_plugins`裡。
- `source(s)`: 可能有一個以上。定義你安裝的ISO檔、開機指令及其它VM參數。
- `build`: 引用前面提到的`source(s)`，並提供附加其它block的可能性。
  - `provisioner`: 可以使用前面`source(s)`中提到的ssh credential登入你安裝完的VM，進行設定。

# Packer腳本架構
```hcl
packer {
    required_plugins {
        qemu = {
            version = "~> 1"
            source  = "github.com/hashicorp/qemu"
        }
    }
}

source "qemu" "practice-vm" {
    iso_url = "https://releases.ubuntu.com/noble/ubuntu-24.04.2-live-server-amd64.iso"
    iso_checksum            = "file:https://releases.ubuntu.com/noble/SHA256SUMS"
    disk_size = "10000M"
    memory = "4096"
    cores = 2
    threads = 2
    output_directory = "build"
    format = "qcow2"
    vm_name = "practice-vm"
    net_device        = "virtio-net"
    disk_interface    = "virtio"
    headless = true
    vnc_bind_address = "0.0.0.0"
    vnc_use_password = true
    accelerator       = "kvm"
    boot_wait         = "10s"
    http_directory = "cloud-init"
    boot_steps = [
        ["<wait>e", "Wait for GRUB menu, and enter command edit mode."],
        ["<wait><down><down><down><end><left><left><left><left> autoinstall ip=dhcp cloud-config-url=http://{{.HTTPIP}}:{{.HTTPPort}}/autoinstall.yaml<wait><f10><wait>", "Enter the command to bootstrap the autoinstall.yaml"]
    ]
    communicator = "ssh"
    ssh_pty = true
    ssh_username = "ubuntu"
    ssh_password = "ubuntu"
    ssh_timeout = "10h"
    shutdown_command  = "echo 'ubuntu' | sudo -S shutdown -P now"
    shutdown_timeout = "10h"
}

build {
    sources = ["sources.qemu.practice-vm"]

    # Setup for development
    provisioner "shell" {
        inline = [
            # Disable auto-dimming the screen
            "gsettings set org.gnome.desktop.session idle-delay 0",

            # Enable dark mode by default
            "gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'",

            # Fix the boot lagging issue (we already have NetworkManager)
            "echo 'ubuntu' | sudo -S systemctl disable systemd-networkd",

            # Patch compiler error
            "echo 'ubuntu' | sudo -S ln -s /usr/include/x86_64-linux-gnu/asm /usr/include/asm",

            # Setup Virtualbox clipboard
            # "echo 'ubuntu' | sudo -S VBoxClient --clipboard",

            # Pull down the required repository
            "git clone https://github.com/easy-ebpf/lab-1 ~/Desktop/lab-1"
        ]
    }

    # Optimize VM size
    provisioner "shell" {
        inline = [
            "echo 'ubuntu' | sudo -S apt-get autoremove",
            "echo 'ubuntu' | sudo -S apt-get clean",
            "echo 'ubuntu' | sudo -S rm -rf /var/log/*",
            "echo 'ubuntu' | sudo -S fstrim /"
        ]
    }
}
```

# Packer腳本撰寫策略
- 因為source中的VM用ISO開起來基本上不一定會有ssh可以連，所以基本上要在`source`block內完成大部份系統安裝的部份(大部份系統也很難單用ssh完成安裝)。
  - 這個Ubuntu的例子中便是使用Canonical cloud-init載入autoinstall.yaml腳本。
  - https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html
- 從這個例子中可以看到，所謂`boot_command`基本上就是按鍵的順序，只是packer幫你按而己。但因為開機流程未必每一家的都相同，所以不同ISO可能需要的`boot_command`都會不同。(所以才會在開機的時候就直接修改開機指令，直接載入autoinstall.yaml)
- 另外，下面的`provisioner`在這個例子中是重開之後有了ssh才有辦法執行的，不然他就會build失敗，還會把你的半成品刪掉。
- 其它的就多看官方文件吧，但官方文件有時也滿坑的，欄位更新也未必會更新文件。
- 這個例子中用到的文件: https://developer.hashicorp.com/packer/integrations/hashicorp/qemu/latest/components/builder/qemu


# VM最佳化策略
- 基本上就是希望他用多少空間，虛擬硬碟就占多少實際大小，不要40G虛擬硬碟只吃了一半，結果虛擬硬碟檔案就用了40G。
- 策略其實就幾種，可以參考上面範例`provisioner`中的策略一起隨機應變，因為不同provider可能未必可以用相同策略。(e.g. Virtualbox可用的Qemu未必會很有效)
  - 清系統。e.g. 清`apt-get`不用的package, cache跟系統的log。
  - 清完就是要把這個縮小的大小反應到實際硬碟檔案大小上。e.g. Virtualbox有一個參數可以在你`fstrim`時，自動縮小硬碟到必要大小的功能(你後續要用他還是可以自動擴大)，所以在範例中才會對root進行`fstrim`。