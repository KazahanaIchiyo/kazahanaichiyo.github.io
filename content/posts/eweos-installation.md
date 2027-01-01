+++
date = '2027-01-01T15:24:16Z'
draft = false
title = 'eweOS 安装'
+++

## 简要说明

eweOS 的安装其实和 ArchLinux 大差不差，必要时可以查 ArchWiki 进行辅助。

## 准备

从 [os.ewe.moe](http://os.ewe.moe) 选择源下载镜像并写入。  
注意不要使用 Ventoy，目前(2027/01/01)为止兼容性还不是太好

dd 命令参考

```bash
dd if=eweos.iso of=/dev/sdb conv=fsync bs=4M status=progress
```

请提前检查你的设备是否兼容 UEFI，且 CSM 是否为关闭状态。  
eweOS 对 Legacy BIOS 的支持仍然很有问题。  

如果你的电脑内存不够，请考虑 Low Memory Mode 下启动。

## 启动 Live

重启，按你的主板对应的快捷键，选择写好 eweOS 映像的 U 盘，进入

如果你发现你的电脑卡死在某个地方，强制关机重来即可。eweOS 的 GUI Live 映像有竟态条件问题。

打开你的终端。

## 安装

安装 eweOS，默认代表着你已经做好了挨 eweOS 创的准备。如果没做好，关闭这个标签页并回到你的原系统即可。

本次安装假设你的 / 使用 ext4，且你的分区是如下样式：

```text
/dev/sda1     /            ext4
/dev/sda2     /boot        fat32
/dev/sda3     (N/A)        swap
```

### 基础设置

eweOS 的安装过程全程都需要网络。在国内的网络条件下，访问 eweOS 的官方源可能会很慢。  
使用 vi 打开 `/etc/pacman.d/mirrorlist`，把 Worldwide 下面的那行 URL 注释掉，然后在下面找个合适的源取消注释。  
使用 `sudo pacman -Sy` 刷新一下缓存。

### 分区

使用 `cfdisk` 进行分区。

eweOS 的 Live 中并没有安装能处理文件系统的软件，你可能需要以下软件包：

 - `dosfstools`：FAT 分区处理
 - `e2fsprogs`：ext 分区处理
 - `btrfs-progs`：Btrfs 分区处理
 - `xfsprogs`：XFS 分区管理

然后使用工具格式化并挂载分区：

```bash
mkfs.fat /dev/sda2
mkfs.ext4 /dev/sda1
mkswap /dev/sda3
swapon /dev/sda3
mount /dev/sda1 /mnt
mkdir /mnt/boot
mount /dev/sda2 /mnt/boot
```

### 安装

使用 `pacstrap` 进行安装。

```bash
pacstrap /mnt linux base base-baremetal vim
```

然后使用 `arch-chroot` 进入系统：

```bash
arch-chroot /mnt
```

### 系统内设置

#### 主机名

```bash
echo "eweos" > /etc/hostname
```

#### 时区

```bash
pacman -S tzdata
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

#### 网络连接

```bash
pacman -S networkmanager dbus
```

#### initramfs

eweOS 的 initramfs 是由 tinyramfs 生成的，它会在 limine-mkconfig 时根据 `/etc/tinyramfs/config` 生成系统所需要的 initramfs。  
所以，使用 `cp /usr/share/tinyramfs/config.example.conf /etc/tinyramfs/config` 把设置复制过去。  

然后使用你喜欢的编辑器调整以下设置：

```config
# 必须更改，否则会找不到 root
root=

# 指定 / 分区的文件系统
root_type=
```

其他地方通常不需要更改。

#### 用户设置

使用 `adduser username` 添加你的用户。然后它会询问设置密码。

使用 `pacman -S sudo` 安装 sudo。  
然后进入 visudo，把 wheel 组前面的注释去掉。  
使用你喜欢的编辑器打开 `/etc/group`，在 wheel 的后面追加你的用户名。

#### 固件

取决于某些特殊驱动，你的电脑可能会需要一些固件。  
使用 `pacman -S` 安装它们，使用 `pacman -Ss` 来查询软件包。

#### 安装引导加载器

eweOS 的引导加载器有且只有 limine 这一种。

使用以下命令安装 limine 引导加载器：

```bash
limine-install /dev/sda
```

通常，它会自己探测安装 target 和 ESP 的位置。

使用以下命令生成 limine 配置：

```bash
limine-mkconfig -o /boot/limine.conf
```

此时，limine-mkconfig 不止在生成配置。initramfs 也是在这一步生成的。这一步同时还会把内核复制到合适的位置。

### 最后配置

离开容器后，使用 `genfstab -U /mnt` 生成 fstab，检视一下它生成的 fstab。  
如果对它生成的 fstab 没有意见，那么使用以下命令写入：

```bash
genfstab -U /mnt > /mnt/etc/fstab
```

卸载你挂载的目录，然后重启。

## 进入系统后的配置

使用你的用户名和密码登录 tty。  
这个时候，你会发现没有网络。这个时候，如果你之前安装了 networkmanager，使用以下命令拉起服务：  

```bash
# 设置 networkmanager 的前置 dbus 为开机启动，并且启动 dbus
sudo dinitctl enable dbus

# 设置 networkmanager 为开机启动，并且启动 dbus
sudo dinitctl enable networkmanager
```

如果还是没有网络，调整一下 `/etc/resolv.conf` 的 DNS 即可。

## 图形界面

虽然落地了，但是没有图形界面的话可能还是会有些难受。  

### 图形前置

eweOS 不提供 `elogind`。你需要使用 `turnstile` 和 `seatd`。  

```bash
sudo pacman -S turnstile seatd
```

然后打开并编辑 `/etc/group`，在以下列出的组后面追加你的用户名：

```
audio
video
input
seat
```

最后，将 turnstile 设为开机启动：

```
sudo dinitctl enable turnstiled
```

### 安装桌面环境

eweOS 有多种桌面/混成器可选，按需选择你的桌面环境：

```bash
# Sway
sudo pacman -S sway

# Hyprland
sudo pacman -S hyprland

# KDE Plasma
sudo pacman -S plasma konsole

# Xfce
sudo pacman -S xfce4 xfce4-goodies labwc

# LXQt
sudo pacman -S lxqt labwc
```

对于 eweOS 新手，个人推荐 Xfce。

### 配置 greetd

个人采用的方案是 `greetd` + `tuigreet`：

```bash
sudo pacman -S greetd greetd-tui
```

编辑你的 `/etc/greetd/config.toml`，将 `command` 行改成：

```toml
command = "tuigreet"
```

然后把 greetd 设为开机启动：

```bash
sudo dinitctl enable greetd
```

至此，你的安装已经结束。
