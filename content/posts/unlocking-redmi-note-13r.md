+++
date = '2026-12-30T15:17:42Z'
draft = false
title = '解锁 Redmi Note 13R 的 BL 锁'
+++

## 前言

感谢来自 [suddenBook](https://github.com/suddenBook) 的解锁方案。

## 开始前的准备

你需要准备以下内容：

 - 1. 来自 [suddenBook 的解锁工具包](https://github.com/suddenBook/android_device_xiaomi_breeze/releases/tag/00000000)
 - 2. 一个 Redmi Note 13R，**任意系统版本均可，只要能满足条件 3**
 - 3. 来自解锁工具包的临时 Root 方案，或自备一个可用的临时 Root 方案
 - 4. 一个原厂的全量线刷包
 - 5. 一个 Linux 环境。理论来说 WSL 也可以，但本人并未测试
 - 6. Linux 基础能力
 - 7. 良好的搜索引擎或 LLM 使用能力（本人不对 LLM 的输出担保）
 - 8. 良好的判断能力
 - 9. **请备份你手机上所有的数据到其他设备，解锁 BL 将导致全部数据被清除**

请注意，此强解方案存在一定风险，我不作担保。

## 第一步：获得工具包，临时 Root，和备份敏感数据

从上文下载工具包后，新建一个目录，然后把工具包解压缩出来待用。

本人在这里使用的方案是 DirtyFrag-vr 和 KernelSU，并没有使用 suddenBook 的临时 Root 方案，且系统版本是 OS2.0.204。
如果要和我一样使用其他 Root 方案，请保证你的 KernelSU 设置里 ADB Root 是开着的，并且 `adb shell` 可以拿到 Root

suddenBook 的临时 Root 方案使用的系统版本是 OS3.0.304。
如果你要使用 suddenBook 的临时 root 方案，请先确保操作系统版本一致，并且开机至少 10 分钟。

```bash
# 进入第一步的目录
cd 01_temp_root/wacom_cve_2026_99491_breeze

# 设置环境变量 BREEZE_SERIAL
export BREEZE_SERIAL=$(adb devices | awk 'NR>1 && $2=="device"{print $1; exit}')

# 检查 BREEZE_SERIAL
echo "$BREEZE_SERIAL"

# suddenBook 临时 root 方案：检查
bash "./run_breeze.sh" check

# suddenBook 临时 root 方案：执行
bash "./run_breeze.sh" root

# 备份敏感信息
bash "./backup_breeze_sensitive.sh"
```

此后，目录 `01_temp_root/backup` 下应该有你的设备的敏感分区的备份了。请妥善保管好这些文件。

## 第二步：工程包

### 刷入工程 abl

```bash
adb push "./abl_engineering_BREEZE.elf" "/data/local/tmp/abl_engineering_BREEZE.elf"
adb shell "su -c 'dd if=/data/local/tmp/abl_engineering_BREEZE.elf of=/dev/block/by-name/abl_a bs=4096 conv=fsync'"
adb shell "su -c 'dd if=/data/local/tmp/abl_engineering_BREEZE.elf of=/dev/block/by-name/abl_b bs=4096 conv=fsync'"
adb shell "su -c 'sync'"
```

特殊情况：

1. 在 dd 刷入工程 abl 时提示 Operation not permitted 报错
解决：使用 `blockdev --getro` 查看目标块设备是否返回了 1，如果是，那么说明该设备是只读状态，使用 `blockdev --setrw` 改过去即可

### 进入 fastboot：

```bash
adb reboot bootloader
fastboot devices
```

### 刷入工程包

```bash
cd "./ENG/"
bash "./flash_all.sh"
```

请注意：这一步会清空你的所有数据，请再次确认你是否备份了数据！
等待设备启动之后：

```bash
adb devices
adb shell uname -r
adb shell id
```

预期的 `id`：`uid=0(root)`

### 清除 FRP 和数据

```bash
adb devices
adb reboot bootloader
fastboot devices
fastboot erase frp
fastboot erase userdata
fastboot erase metadata
fastboot reboot
```

### 其他步骤：降级

如果你不需要解锁 bootloader，那么你此时可以刷入任何你喜欢的版本的系统。
如果你打算解锁 bootloader，那么请继续往下走吧

## 第三步：解锁

这一步使用了 Redmi 14R 解锁 BL 使用的文件。详情可以[点此](https://github.com/atlas4381/qualcomm_avb_exploit_poc)

### 生成 GPT

不同设备版本的 GPT 内容可能不同，所以建议根据本机生成。

```bash
bash "./tools/generate_breeze_gpt.sh"
```

#### 注意

截止笔者解锁的时候，这一步有一个小问题：

```text
python3: can't open file '/home/ichiyo/breeze/03_unlock/tools/tools/make_breeze_gpt.py': [Errno 2] No such file or directory
```

如果你遇到了这个问题，请打开 `tools/generate_breeze_gpt.sh` 查看第五行，将其中的 `"$HERE/tools/tools/make_breeze_gpt.py"` 改成 `"$HERE/tools/make_breeze_gpt.py"`

### 刷入 GPT / TWRP / ABL

这里刷入的 GPT 是强解 BL 的一块拼图，利用了该设备平台检测到 `vbmeta` 分区不存在时会跳过 `KEYMASTER_MILESTONE_CALL`，导致 Keymaster TA 的 `READ/WRITE_KM_DEVICE_STATE` 失去限制的问题。

```bash
adb reboot bootloader
fastboot devices
fastboot getvar current-slot
fastboot flash partition:4 "./gpt/gpt_breeze_novb.bin"
fastboot flash recovery_a "./images/twrp_flame.img"
fastboot flash abl_a "./images/abl_stock_flame.elf"
fastboot reboot recovery
```

### 进入 TWRP

此时你的触摸大概率会失效，甚至有可能会黑屏（但是笔者的设备上触摸和屏幕是正常工作的，不知道为什么），但这是正常的。
使用下面的命令检查设备状态：

```bash
adb devices -l
```

预期内容如：

```bash
<serial> recovery usb:... product:... model:... device:...
```

### 开始利用漏洞

开一个新终端：

```bash
adb shell
find / -name qseecomd 2>/dev/null
find / -name libQSEEComAPI.so 2>/dev/null
cd /system/bin
export LD_LIBRARY_PATH=/vendor/lib64:/system/lib64:$LD_LIBRARY_PATH
./qseecomd
```

运行之后把这个终端放着不动即可
如果这里提示 `qseecomd` 已经存在进程，那就忽略

```bash
adb push "./images/poc14r" "/sbin/poc"
adb shell chmod +x "/sbin/poc"
adb shell chmod 0666 "/dev/qseecom"
adb shell "/sbin/poc"
```

这一次是做检查，预期输出类似：

```text
Keymaster 4.1
Current state:
    Unlocked:          0
    Critical unlocked: 0
    Verity mode:       1
```

只有看到上述状态后，才执行：

```bash
adb shell "printf 'YES\n' | /sbin/poc -w"
adb shell /sbin/poc
```

预期输出：

```text
Keymaster 4.1
Current state:
    Unlocked:          1
    Critical unlocked: 1
    Verity mode:       1
```

至此，漏洞利用已经完成
不过别急，还没完。

## 收尾工作

```bash
adb devices -l
adb reboot bootloader
fastboot devices
fastboot getvar unlocked
fastboot getvar current-slot
fastboot flash abl_a "./images/abl_ENG_breeze.elf"
fastboot flash recovery_a "./images/recovery_ENG_breeze.img"
fastboot flash partition:4 "./gpt/gpt_breeze_original.bin"
fastboot erase userdata
fastboot erase metadata
fastboot reboot
```

重启之后，你就拿到了一部解锁的 Redmi Note 13R。
此时，你的系统应该还停在工程系统，请刷入任意你喜欢的版本的原厂固件
小提醒：刷入原厂包请使用 `flash_all.sh`（Windows 是 `flash_all.bat`）；否则你就又锁回去了。
