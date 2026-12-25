# 0 · 移植进度总览

> 本文件是 `docs/` 的进度入口，记录当前三仓状态与下一步。设备专属文件（MAC/IMEI 等）
> 不在仓库里，提取方法见根目录 `README.md`。

## 当前状态（2026-12-25）

| 项 | 内容 |
| --- | --- |
| 内核树 | `mt6771-kernel` 的 `padt00-v6.18.58` 分支：Linux 6.18.58 上游基线 + 6.18 板级补丁 + connectivity/ccci/vpu + `a3_defconfig` |
| UEFI | `edk2` 仓库已迁入 `Platform/`、`Silicon/`、`BootShim/`、`Patches/`、`Common/` 子模块与 edk2 工具 |
| CI | `mt6771-ci` 已迁入 `Tools/`、`docs/`、`configs/`、`fnnas/kmod/`、`tools/`；`build.yml` 与 `build-trim-acl-shim.yml` 已按三仓布局改写 |
| 首次 CI | run `51773690341`（2026-12-25）全部 job 通过：`build`、`esp`、`wifi-userspace`、`kernel`、`rootfs` ×3、`disk` ×3 |

## CI job

| Job | 作用 | 状态 |
| --- | --- | --- |
| `build` | 编译 UEFI（`edk2/`）与调试工具 | 已通过（run `51773690341`） |
| `esp` | 用 `edk2/Tools/mkesp*.sh` 构建 rEFInd ESP | 已通过（run `51773690341`） |
| `wifi-userspace` | 构建 `a3wcn` 用户态包 | 已通过（run `51773690341`） |
| `kernel` | 从 `mt6771-kernel` 分支构建内核与 `/boot` 包 | 已通过（run `51773690341`） |
| `rootfs` | fnOS / Debian / Alpine rootfs 矩阵 | 已通过（run `51773690341`） |
| `disk` | GPT 卡镜像 | 已通过（run `51773690341`） |

## 设备专属文件

- `APRDEB_WIFI`（1026 B）来自本机 `nvdata` 的 `/APCFG/APRDEB/WIFI`，含 WiFi MAC、国家码、
  发射功率表、5G 能力位。**不在仓库、不在 CI 产物里**；用户自己提取后放进 rootfs 的
  `/lib/firmware/APRDEB_WIFI`。
- `nvdata.img`、`vendor.img` 等原机备份同样含 MAC / IMEI / RF 校准，不要提交、不要打进公开镜像。
- 提取与安装步骤见根目录 `README.md` 的“设备专属文件：自己从手机提取 `APRDEB_WIFI`”。
- `edk2` 仓库的提交历史已重写，`APRDEB_WIFI` / `WIFI_NVRAM` / `WIFI_CUSTOM` 不在任何提交里。

## 下一步

1. 首次 CI 已全绿；后续改动继续跑 `build.yml` 回归。
2. 把剩余旧文档里的旧路径按根目录“旧文档路径映射”逐篇修正。
3. 视需要补充 Release 流程与 `padt00-v<版本>` 新分支。
