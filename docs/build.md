# 构建说明（三仓布局）

本项目拆成三个仓库，构建时要同时知道它们的位置：

| 仓库 | 内容 | CI 检出位置 |
| --- | --- | --- |
| [mt6771-ci](https://github.com/kesry/mt6771-ci) | 文档、`Tools/` 脚本、工作流、rootfs 打包 | 工作区根目录 |
| [mt6771-kernel](https://github.com/kesry/mt6771-kernel) | 完整内核树（补丁已合入，**没有补丁文件**），分支 `padt00-v<版本号>` | `kernel/`（默认 `padt00-v6.18.58`） |
| [edk2](https://github.com/kesry/edk2) | EDK2 平台包、BootShim、子模块、固件与 ESP 打包工具 | `edk2/` |

## GitHub Actions

`.github/workflows/build.yml` 在 `mt6771-ci` 的 `main` 推送或手动 `workflow_dispatch` 时运行。
`mt6771-kernel` 或 `edk2` 单独推送不会自动触发它；手动 dispatch 时可以指定：

- `kernel_ref`：默认 `padt00-v6.18.58`
- `edk2_ref`：默认 `main`

| Job | 作用 | 主要 artifact |
| --- | --- | --- |
| `build` | 构建调试工具与 UEFI（在 `edk2/` 里执行 `./build.sh`） | `mt6771-uefi-<run>`、`boot-uefi-<run>`、`a3-tools-<run>` |
| `esp` | 在 `edk2/` 里执行 `Tools/fetch-refind.sh` 与 `mkesp-refind.sh` 构建 rEFInd ESP | `esp-<run>`（`esp.img`、`esp.simg`） |
| `wifi-userspace` | `Tools/mk-wifi-userspace.sh` 构建 `a3wcn` 用户态包 | `a3-wifi-userspace-<run>` |
| `kernel` | 用 `Tools/build-kernel.sh` 编译 `kernel/`（`mt6771-kernel` 分支） | `kernel-boot-<run>`（`a3-kernel-boot.tar.gz`）、`kernel-log-<run>` |
| `rootfs` | `fnnas` / `debian` / `alpine` 三个 rootfs 矩阵 | `a3-rootfs-*.img` / `.simg` 对应 artifact |
| `disk` | 把 rootfs `.img` 包成带 GPT 的卡镜像 | `a3-disk-<flavor>-<run>`（`.img.gz` + sha256） |

补充说明：

- `esp` 使用 `edk2/Tools/` 下的脚本，并从 `kesry/edk2-mt6771` 的 `kernel` release 下载回滚内核，
  与原 CI 行为一致；新仓库尚未单独发布自己的回滚内核 release。
- `kernel` job 的 bundle 缓存键包含 `mt6771-kernel` 与 `edk2` 的提交哈希以及 `Tools/build-kernel.sh` 等文件哈希，
  避免换了代码或固件 blob 却复用旧包。
- 内核 bundle 内的 `install.sh` 是给**已安装系统后续更新内核**用的；rootfs 镜像构建不调用它。

`.github/workflows/build-trim-acl-shim.yml`：单独编译 `fnnas/kmod/trim_acl_shim.c` 并打包 `trim-acl-shim.zip`。
它检出 `mt6771-kernel` 分支到 `kernel/`，使用 `configs/config-mainline-6.18.58`（与 CI 内核构建配置同步），
校验 vermagic 为 `6.18.58 SMP preempt mod_unload aarch64`。

## EDK2 本地构建

在 `edk2` 仓库中构建（子模块固定在 `Common/edk2` 与 `Common/edk2-platforms`）：

```sh
sudo apt-get update
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu python3 python3-pip \
  make git curl ca-certificates device-tree-compiler uuid-dev libssl-dev llvm clang iasl \
  mono-complete ca-certificates-mono mtools dosfstools p7zip-full
python3 -m pip install --break-system-packages edk2-pytool-extensions edk2-pytool-library pyyaml

git submodule update --init --recursive
./build.sh -s -t RELEASE OPPO/A3Pkg
USB_MODE=OTG ./build.sh -t RELEASE OPPO/A3Pkg
```

产物（在 `edk2/` 下）：

- `Build/a3/RELEASE_CLANG38/FV/*_UEFI.fd`：EDK2 固件
- `Build/boot-uefi-otg.img`：可刷入 boot 分区的 OTG 镜像
- `Build/a3/.../A3Reboot.efi`、`A3Shutdown.efi`、`A3EmmcInfo.efi`：放在 ESP 上的小应用

开启 ACPI 表的变体：

```sh
USB_MODE=OTG ./build.sh -t RELEASE -D A3_ENABLE_ACPI=TRUE OPPO/A3Pkg
```

ESP 打包工具在 `edk2/Tools/`：

```sh
cd edk2
REFIND_FETCH_DRIVERS=1 sh Tools/fetch-refind.sh
sh Tools/mkesp-refind.sh -o ../esp.img -A /path/to/Image -B /path/to/a3.dtb
sh Tools/check-refind-esp.sh ../esp.img
```

## 内核本地构建

`mt6771-kernel` 的分支已经是**完整内核树**，不需要手动打 `patches/`（仓库里也没有补丁文件）。
直接克隆对应分支：

```sh
git clone -b padt00-v6.18.58 https://github.com/kesry/mt6771-kernel.git kernel
```

### 方式一：用 mt6771-ci 的打包脚本

同时克隆 `mt6771-ci` 与 `edk2`（内核包需要 `edk2` 里的 `Platform/OPPO/A3Pkg/Firmware` 和 DTB blob）：

```sh
git clone https://github.com/kesry/mt6771-ci.git ci
git clone https://github.com/kesry/edk2.git edk2

sudo apt-get install -y build-essential bc bison flex libssl-dev libelf-dev xz-utils \
  gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu libc6-dev-arm64-cross \
  kmod cpio rsync git curl ca-certificates device-tree-compiler python3

cd ci
SRC="$PWD/../kernel" EDK2_ROOT="$PWD/../edk2" OUT="$PWD/out-kernel" \
  sh Tools/build-kernel.sh
```

产物为 `out-kernel/a3-kernel-boot.tar.gz`（`boot/Image`、DTB、配置、模块、固件、`install.sh`）。
之后如需合并厂商 DTB 的后处理，可运行（`EDK2_ROOT` 指到 `edk2` 检出目录）：

```sh
EDK2_ROOT="$PWD/../edk2" sh Tools/patch-bundle-dtb.sh out-kernel/a3-kernel-boot.tar.gz
```

### 方式二：直接在内核树里编译

`a3_defconfig` 已包含 `config.fragment` 与 connectivity / codec / modem 选项：

```sh
cd kernel
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- a3_defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)" Image dtbs modules
```

输出：

- `arch/arm64/boot/Image`
- `arch/arm64/boot/dts/mediatek/mt6771-oppo-a3.dtb`
- `arch/arm64/boot/dts/mediatek/mt6771-oppo-a3-padt00.dtb`

`config-mainline-6.18.58`（mt6771-ci `configs/`）是完整 `.config` 快照，供树外模块匹配结构体布局使用。

## rootfs 与卡镜像本地构建

前提：已有内核包（CI 下载或本地构建）和 `Tools/rootfs-lib.sh` 所需工具
（`e2fsprogs`、`mtools`/`dosfstools`、`qemu-user-static`、可选 `android-sdk-libsparse-utils` 等）。

```sh
# Debian（systemd）
KERNEL_BUNDLE=/path/to/a3-kernel-boot.tar.gz sh Tools/build-rootfs-debian.sh

# Alpine（OpenRC）
KERNEL_BUNDLE=/path/to/a3-kernel-boot.tar.gz sh Tools/build-rootfs-alpine.sh

# fnOS（会自动克隆 kesry/mainline-linux-mt6771 跑其 fnnas/build-rootfs-fnnas.sh）
KERNEL_BUNDLE=/path/to/a3-kernel-boot.tar.gz sh Tools/build-rootfs-uefi.sh
```

三个构建器都会把内核、模块和内核包 `firmware/` **直接装进 rootfs 的 `/boot`、`/lib/modules`、
`/lib/firmware`**（fnOS 在 `build-rootfs-uefi.sh` 中直接复制，Debian / Alpine 在 `rfs_install_kernel`
中直接复制），不调用 `install.sh`。打包前会检查 `/lib/firmware/WMT_SOC.cfg`、`WIFI_RAM_CODE_6759`、
`APRDEB_WIFI` 是否存在，缺文件会让构建失败。

rootfs 镜像里的 WiFi 校准来自 CI 包；想换成本机的 `APRDEB_WIFI`，见根目录 `README.md`
“替换 WiFi 校准：自己从手机提取 `APRDEB_WIFI`（可选）”一节。

## boot.img 打包参数

`edk2` 仓库 `Platform/OPPO/A3Pkg/PlatformBuild.py` 调用 `edk2/Tools/mkbootimg-a3.py`：

- header v2、page size 2048、32 MiB 镜像；
- `kernel_addr=0x40080000`、`ramdisk_addr=0x55000000`、`tags_addr=0x54000000`；
- DTB 同时追加到 kernel 段并作为带 64 字节 MTK 头（`0xD7B7AB1E`）的独立段；
- 嫁接 `Blob/stock-vbmeta.bin` 的 AVB footer（LK 校验需要）。

若替换 `edk2/Platform/OPPO/A3Pkg/Blob/` 下的 DTB，必须保留 `/__symbols__`，否则 LK 套用 DTBO 会失败。
