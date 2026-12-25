# mt6771-ci

**中文** | [English](README.en.md)

OPPO A3 2018（PADT00，MediaTek MT6771 / Helio P60，4×Cortex-A73 + 4×Cortex-A53，
64 位 SoC，4 GB RAM + 128 GB eMMC，1080×2280 NT36672A，Micro-USB）的移植主仓库：
负责**文档、脚本、工作流和 CI/CD**，不存放内核与 EDK2 源码。

- 内核树：<https://github.com/kesry/mt6771-kernel> —— 分支 `padt00-v<版本号>`（当前 `padt00-v6.18.58`）；
  该仓库只提供内核树，不提供补丁文件
- UEFI：<https://github.com/kesry/edk2> —— EDK2 平台代码、BootShim、上游子模块与固件打包工具

> 当前状态（2026-12-25）：`Tools/`、`fnnas/kmod/`、`tools/`、`configs/`、`docs/` 和
> `.github/workflows/` 已从旧单仓 [kesry/edk2-mt6771](https://github.com/kesry/edk2-mt6771) 迁入，
> 并已按三仓布局改写 CI（`build.yml` 与 `build-trim-acl-shim.yml`）。首次运行
> `51773690341` 全部 job 通过：`build`、`esp`、`wifi-userspace`、`kernel`、
> `rootfs`（fnnas / debian / alpine）、`disk`（alpine / debian / fnnas）。
> 旧文档里的路径映射见下方“旧文档路径映射”。

## 目录

```
Tools/            内核 / rootfs / WiFi 用户态 / 调试工具脚本（build-kernel.sh、
                  build-rootfs-*.sh、mk-wifi-userspace.sh、mkdisk.js 等）
Tools/a3-pinctrl-msdc1/   microSD 引脚复用 out-of-tree 模块
Tools/a3wcn/               WiFi 用户态（Go，替代 wmt_loader / wmt_launcher）
Tools/wifi-userspace/      WiFi 用户态安装器与 systemd/OpenRC 单元
fnnas/kmod/                fnOS trim_acl_shim 内核模块
tools/a3-peek/             物理内存查看模块
configs/                   config-mainline-6.18.58（与实机内核一致的完整配置）
docs/                      移植文档（从旧单仓迁入，路径映射见下）
.github/workflows/         CI：build.yml、build-trim-acl-shim.yml
```

## CI 工作流

`.github/workflows/build.yml` 把三个仓库按下面方式检出：

| 仓库 | 检出位置 | 用途 |
| --- | --- | --- |
| `mt6771-ci` | 工作区根目录 | 本仓库的脚本、文档与工作流 |
| `mt6771-kernel` | `kernel/` | 内核树（`padt00-v6.18.58`） |
| `edk2` | `edk2/` | UEFI 平台代码与 edk2 工具（含子模块） |

Job 与产物：

| Job | 产物（artifact） | 内容 |
| --- | --- | --- |
| `build` | `mt6771-uefi-<run>`、`boot-uefi-<run>`、`a3-tools-<run>` | UEFI 固件、可刷 boot 镜像、调试工具 |
| `esp` | `esp-<run>` | rEFInd ESP（`esp.img` / `esp.simg`） |
| `wifi-userspace` | `a3-wifi-userspace-<run>` | WiFi 用户态安装包 |
| `kernel` | `kernel-boot-<run>` | `a3-kernel-boot.tar.gz`（Image、DTB、模块、固件、`install.sh`） |
| `rootfs` | `a3-rootfs-{uefi,debian,alpine}-simg-<run>`、`a3-rootfs-{uefi,debian,alpine}-img-<run>` | fnOS / Debian / Alpine rootfs 镜像 |
| `disk` | `a3-disk-<flavor>-<run>` | 可写卡镜像（GPT + rootfs，`.img.gz`） |

`build.yml` 在 mt6771-ci 的 `main` 推送、每天定时调度（UTC `23 17 * * *`，即北京时间 01:23）或手动
`workflow_dispatch` 时运行。手动 dispatch 可指定 `kernel_ref`（默认 `padt00-v6.18.58`，也可填
`padt00-v6.12.115`）和 `edk2_ref`（默认 `main`）。mt6771-kernel / edk2 仓库单独 push 不会即时触发它，
但会在每天定时调度时被拉取构建，也可随时手动 dispatch 立即构建。

另一个工作流 `build-trim-acl-shim.yml` 单独编译 `fnnas/kmod/trim_acl_shim.c` 并上传 `trim-acl-shim` zip
artifact，与 `build.yml` 相互独立。

rootfs 的 flavor 与文件名：

| flavor | rootfs 文件名 | 说明 |
| --- | --- | --- |
| `fnnas` | `a3-rootfs-uefi.img` / `.simg` | fnOS，systemd |
| `debian` | `a3-rootfs-debian.img` / `.simg` | Debian，systemd |
| `alpine` | `a3-rootfs-alpine.img` / `.simg` | Alpine，OpenRC |

## 手动把需要的文件解包进 rootfs

CI 出的 `a3-rootfs-*.img` 镜像**已经把内核、模块和 `/lib/firmware` 下的 WiFi 文件装好了**：
rootfs 构建脚本（`Tools/rootfs-lib.sh` 的 `rfs_install_kernel` 与 `build-rootfs-uefi.sh`）
直接解包内核 bundle 并把 `firmware/` 拷进 rootfs 的 `/lib/firmware/`，并在打包前检查这些文件存在。

`a3-kernel-boot.tar.gz` 里的 `install.sh` 主要是给**后续在已安装的系统里更新内核包**用的。
如果你想自己把需要的文件解包进 rootfs（不跑 `install.sh`），按下面步骤手动拷贝即可。
整个过程需要 root 权限（要保留文件属主、setuid 位和 systemd 单元）。

### 1. 准备文件

从 GitHub Actions 的 run 页面下载：

| 文件 | 来自 artifact | 用途 |
| --- | --- | --- |
| `a3-kernel-boot.tar.gz` | `kernel-boot-<run>` | 内核、DTB、模块、固件、`install.sh` |
| `a3-wifi-userspace-<ver>.tar.gz` | `a3-wifi-userspace-<run>` | 可选：只更新 `a3wcn` 与 WiFi 服务 |
| `a3-rootfs-<flavor>.img` 或 `.simg` | `a3-rootfs-<flavor>-img-<run>` / `-simg-<run>` | 要修改的 rootfs（CI 镜像已装好内核与 `/lib/firmware`） |
| `a3-disk-<flavor>.img.gz` | `a3-disk-<flavor>-<run>` | 直接写 microSD 的卡镜像 |
| `APRDEB_WIFI` | 可选：**从你自己的手机提取** | 覆盖 CI 自带的 WiFi 校准（MAC / 国家码 / 功率表 / 5G 能力位），见下一节 |

> WiFi 用户态包不包含固件；`/lib/firmware` 下的固件随内核 bundle 一起分发。

### 2. 解包 rootfs 镜像

`a3-rootfs-*.img` 是**文件系统镜像**（直接 `mke2fs` 在普通文件上，没有分区表），
`.simg` 是 Android sparse 格式。按文件类型选一种方式：

```sh
# 1) 普通 ext4 文件系统镜像：直接 loop 挂载
sudo mkdir -p /mnt/rootfs
sudo mount -o loop a3-rootfs-debian.img /mnt/rootfs

# 2) Android sparse 镜像：先转成 raw，再挂载
simg2img a3-rootfs-debian.simg a3-rootfs-debian.img
sudo mount -o loop a3-rootfs-debian.img /mnt/rootfs

# 3) 卡镜像（带 GPT 分区表）：挂到 loop 设备后挂分区
sudo losetup -Pf --show a3-disk-debian.img
# 例如输出 /dev/loop0，则：
sudo mount /dev/loop0p1 /mnt/rootfs
```

`a3-rootfs-*.img` 没有分区表，不要用 `losetup -Pf` 去找 `p1`；直接 `mount -o loop` 即可。
`a3-disk-*.img.gz` 需要先 `gzip -d` 再按第 3 种方式挂载。

没有 root / 不方便 loop 挂载时，可以用 `debugfs` 读 ext4 镜像（只适合查看或小文件拷贝；
修改属主和 setuid 仍建议 root 挂载）：

```sh
debugfs -R "ls -l /boot" a3-rootfs-debian.img
debugfs -R "dump /boot/Image /tmp/Image" a3-rootfs-debian.img
```

### 3. 手动解包内核包到 rootfs（不跑 `install.sh`）

解包 `a3-kernel-boot.tar.gz` 后，直接按目录对应关系拷进已挂载的 rootfs：

```sh
mkdir -p kernel-bundle
tar -xzf a3-kernel-boot.tar.gz -C kernel-bundle

# 1) /lib/firmware：把固件（含 WiFi 校准文件）拷进 rootfs 的 /lib/firmware
sudo mkdir -p /mnt/rootfs/lib/firmware
sudo cp -a kernel-bundle/firmware/. /mnt/rootfs/lib/firmware/

# 2) /boot 与 /lib/modules
VER=$(ls kernel-bundle/lib/modules | head -1)
sudo cp -a kernel-bundle/boot/. /mnt/rootfs/boot/
sudo mkdir -p /mnt/rootfs/lib/modules
sudo cp -a "kernel-bundle/lib/modules/$VER" /mnt/rootfs/lib/modules/
sudo depmod -b /mnt/rootfs "$VER"

# 3) WiFi 用户态与开机服务
sudo install -D -m 0755 kernel-bundle/a3wcn /mnt/rootfs/usr/sbin/a3wcn
# systemd（Debian / fnOS）：
sudo install -D -m 0644 kernel-bundle/services/a3-wifi.service /mnt/rootfs/etc/systemd/system/a3-wifi.service
sudo mkdir -p /mnt/rootfs/etc/systemd/system/sysinit.target.wants
sudo ln -sf ../a3-wifi.service /mnt/rootfs/etc/systemd/system/sysinit.target.wants/a3-wifi.service
# OpenRC（Alpine）改用：
# sudo install -D -m 0755 kernel-bundle/services/a3-wifi.openrc /mnt/rootfs/etc/init.d/a3-wifi
# sudo mkdir -p /mnt/rootfs/etc/runlevels/default
# sudo ln -sf /etc/init.d/a3-wifi /mnt/rootfs/etc/runlevels/default/a3-wifi
```

检查固件是否到位：

```sh
ls -l /mnt/rootfs/lib/firmware/APRDEB_WIFI /mnt/rootfs/lib/firmware/WIFI_RAM_CODE_6759
```

### 4. 后续在系统里更新内核包（用 `install.sh`）

如果 rootfs 已经在设备上跑起来，后续只是升级内核包，才用包内的 `install.sh`：

```sh
sudo ./install.sh --init=systemd /mnt/rootfs     # 对挂载的 rootfs 更新（Debian / fnOS）
# sudo ./install.sh --init=openrc /mnt/rootfs    # Alpine
# 在设备本机直接更新当前系统：sudo ./install.sh
```

`install.sh` 会：

- 把已有的 `/boot/Image`、`/boot/a3.dtb` 备份为 `*.prev`（只在 `.prev` 不存在时备份）
- 安装 `/boot/Image`、`/boot/a3.dtb`、`/boot/a3-padt00.dtb`、`/boot/refind_linux.conf`
- 安装 `/boot/config-<ver>`、`/boot/System.map-<ver>`
- 安装 `/lib/modules/<ver>/`，并运行 `depmod -b`
- 安装 `/lib/firmware` 下的 WiFi 固件（含原 CI 的 `APRDEB_WIFI`）；已有 `APRDEB_WIFI` 不会被覆盖
- 安装 `/usr/sbin/a3wcn` 与 WiFi 服务单元（systemd 或 OpenRC）
- 安装 fnOS 的 `trim_acl_shim.ko`、`tools/a3_peek.ko`、`pinctrl/a3-pinctrl-msdc1.ko`

如果打算完全替换原 rootfs 的 `/boot`，先备份：

```sh
sudo mv /mnt/rootfs/boot /mnt/rootfs/boot.bak
```

### 5. 可选：单独更新 WiFi 用户态

内核包已经带 `a3wcn` 和 WiFi 服务；只有想单独更新用户态时才需要这一步：

```sh
tar -xzf a3-wifi-userspace-*.tar.gz
cd a3-wifi-userspace-*
sudo ROOT=/mnt/rootfs ./install.sh --no-start
```

`install.sh` 支持 `--check`（只检查）、`--uninstall`（卸载）；在已启动的设备上直接
`sudo ./install.sh` 会安装并启动 `a3-wifi.service`。

### 6. 卸载并重新打包

```sh
sudo umount /mnt/rootfs
# 如果用了 losetup：
sudo losetup -d /dev/loop0

# 如果 rootfs 需要 sparse 格式：
img2simg a3-rootfs-debian.img a3-rootfs-debian.simg
```

`a3-rootfs-*.img` 可以直接 `dd` / `fastboot` 使用；`.simg` 适合 `fastboot`。
卡镜像用 `gzip -9` 压缩后交给 Rufus / balenaEtcher，或 `dd` 到 microSD。

> 刷写前先确认分区和回滚路径，详见 `docs/boot-flow.md`、`docs/refind.md` 与 `docs/emmc-timing.md`。
> 没有验证过的恢复路径和 boot 分区备份，不要上真机。

## 替换 WiFi 校准：自己从手机提取 `APRDEB_WIFI`（可选）

CI 产物沿用原 CI，已经包含 WiFi 校准文件（`APRDEB_WIFI`、`WIFI_NVRAM`、`WIFI_CUSTOM`），
所以默认出包不需要额外操作。`APRDEB_WIFI` 来自 `nvdata` 的 `/APCFG/APRDEB/WIFI`，含 WiFi MAC、
国家码、发射功率表和 5G 能力位；换机或想用本机 MAC 时，按下面步骤提取自己的文件并覆盖。

### 1. 从手机取出 `WIFI` 文件

手机已 root（Android 下 `su` 可用）时，最直接的是读 `nvdata` 里的
`/APCFG/APRDEB/WIFI`：

```sh
adb shell su -c 'cat /mnt/vendor/nvdata/APCFG/APRDEB/WIFI' > APRDEB_WIFI
wc -c APRDEB_WIFI        # 应为 1026 字节
```

如果路径不对，先在手机上找：

```sh
adb shell su -c 'ls -l /mnt/vendor/nvdata/APCFG/APRDEB/'
```

也可以先把整个 `nvdata` 分区备份出来，再在电脑上从 ext4 镜像里取文件：

```sh
# 在手机上导出 nvdata 分区（旧布局是 mmcblk0p13；有 by-name 时优先用 by-name）
adb shell su -c 'dd if=/dev/block/by-name/nvdata of=/sdcard/nvdata.img'
adb pull /sdcard/nvdata.img

# 电脑上从 ext4 镜像取出 WIFI 文件（不需要 mount）
debugfs -R "dump /APCFG/APRDEB/WIFI APRDEB_WIFI" nvdata.img
wc -c APRDEB_WIFI        # 应为 1026 字节
```

如果你已经有自己手机的 `nvdata.img` 备份，直接从第 2 条 `debugfs` 命令开始即可。

> CI 自带的是原 CI 打包时的那份 WiFi 校准；换机或想用本机 MAC 时，用自己手机提取的文件覆盖，
> 不要拿别人的 `APRDEB_WIFI`。`nvdata` 里还含 IMEI、RF 校准等数据，**不要提交到仓库，也不要打包进公开镜像**。

### 2. 放进 rootfs

直接放进已挂载 rootfs 的 `/lib/firmware/`：

```sh
sudo install -D -m 0644 APRDEB_WIFI /mnt/rootfs/lib/firmware/APRDEB_WIFI
```

如果之后用内核包的 `install.sh` 更新内核，它会保留 rootfs 里已有的 `APRDEB_WIFI`，不会覆盖你的本机校准。

### 3. 验证

启动后：

```sh
ip link show wlan0
dmesg | grep -i nvram
```

`wlan0` 的 MAC 应与本机一致；5 GHz 扫描/关联应可用。若仍提示 NVRAM 不可用，
确认 `/lib/firmware/APRDEB_WIFI` 是 1026 字节且属主为 root。

## 旧文档路径映射

与旧单仓 [kesry/edk2-mt6771](https://github.com/kesry/edk2-mt6771) 的逐项差异（含未迁入文件、功能差异与
原因）见 [`docs/repo-comparison.md`](docs/repo-comparison.md)。

`docs/` 里的文档来自旧单仓 `edk2-mt6771`，部分路径仍按旧布局书写。在新三仓布局中：

| 旧文档里的路径 | 新位置 |
| --- | --- |
| `kernel/6.18/`（内核补丁、connectivity、vpu、ccci） | `mt6771-kernel` 的 `padt00-v6.18.58` 分支（补丁已合入内核树） |
| `Platform/`、`Silicon/`、`BootShim/`、`Patches/`、`Common/` | `edk2` 仓库 |
| `Tools/`、`fnnas/kmod/`、`tools/`、`docs/` | 本仓库 `mt6771-ci` |
| `build.sh` | `edk2/build.sh` |

读旧文档时按上表替换路径即可；内核树里不再有 `patches/` 目录。

## 约定

- 构建产物不入库；构建放 CI / 远端构建机。
- 提交信息 `<area>: <summary>`；内核树分支在 `mt6771-kernel` 仓，命名 `padt00-v<upstream>`；
  本仓库分支用 `feat/<name>`、`fix/<name>`。
- 工作区不是 git 仓库；工作区根目录的 `README.md` 记录整体规划与当前进度。
- 含 IMEI 的原机分区备份（如 `nvdata.img`、`vendor.img`）不要打进发行版镜像，也不要提交到本仓库；
  WiFi 校准文件（`APRDEB_WIFI`、`WIFI_NVRAM`、`WIFI_CUSTOM`）按原 CI 随包保留。
