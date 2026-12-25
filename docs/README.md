# mt6771-ci 文档

本目录的文档从旧单仓 [kesry/edk2-mt6771](https://github.com/kesry/edk2-mt6771) 迁入，保留原始
移植记录和排错过程。**当前三仓布局以仓库根目录的 `README.md` 为准**；旧文档里的路径按下表理解：

| 旧文档路径 | 新位置 |
| --- | --- |
| `kernel/6.18/`（板级补丁、connectivity、vpu、ccci） | `mt6771-kernel` 的 `padt00-v6.18.58` 分支（补丁已合入内核树） |
| `Platform/`、`Silicon/`、`BootShim/`、`Patches/`、`Common/` | `edk2` 仓库 |
| `Tools/`、`fnnas/kmod/`、`tools/`、`docs/` | `mt6771-ci` 仓库（本仓库） |
| `build.sh` | `edk2/build.sh` |

## 设备专属文件

`APRDEB_WIFI`（本机 WiFi 的 MAC、国家码、发射功率表、5G 能力位）以及 `nvdata.img` 等原机备份
含本机独有的 MAC / IMEI，**不在仓库里、也不在 CI 产物里**。用户需要从自己的手机提取
`APRDEB_WIFI` 后放进 rootfs 的 `/lib/firmware/`，步骤见根目录 `README.md` 的
“设备专属文件：自己从手机提取 `APRDEB_WIFI`”一节。

## 文档索引

| 主题 | 文档 |
| --- | --- |
| 进度与下一步 | [0-progress.md](0-progress.md) |
| 启动流程、内核安装到 rootfs、分区布局 | [boot-flow.md](boot-flow.md) |
| 构建与 CI | [build.md](build.md) |
| eMMC / HS400 / 写保护区 | [emmc-timing.md](emmc-timing.md) |
| PMIC 型号 / regulator | [pmic-mt6358.md](pmic-mt6358.md) |
| microSD（MSDC1） | [sdcard.md](sdcard.md) |
| rEFInd 引导管理器 | [refind.md](refind.md) |
| 内核 6.18 组装与 DTB 策略 | [kernel-6.18.md](kernel-6.18.md) |
| WiFi（MT6631 / CONSYS） | [wifi.md](wifi.md) |
| VPU / 编解码 | [vpu-port.md](vpu-port.md)、[vpu-p0-report.md](vpu-p0-report.md) |
| USB（host / role / ACM） | [otg.md](otg.md)、[usb-role.md](usb-role.md)、[usb-acm.md](usb-acm.md) |
| 实体按键 | [keys.md](keys.md) |
| ACPI 表 | [uefi-acpi.md](uefi-acpi.md) |
| LK / kaeru | [kaeru.md](kaeru.md) |
| CI 历史 | [ci/README.md](ci/README.md) |
