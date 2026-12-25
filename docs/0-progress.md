# 0 · 移植进度总览

> 本文件是 `docs/` 的进度入口，记录当前三仓状态与下一步。含 IMEI 的原机分区备份不在仓库里；
> WiFi 校准文件按原 CI 保留，替换方法见根目录 `README.md`。

## 当前状态（2026-12-25）

| 项 | 内容 |
| --- | --- |
| 内核树 | `mt6771-kernel` 的 `padt00-v6.18.58` 分支：Linux 6.18.58 上游基线 + 6.18 板级补丁 + connectivity/ccci/vpu + `a3_defconfig` |
| UEFI | `edk2` 仓库已迁入 `Platform/`、`Silicon/`、`BootShim/`、`Patches/`、`Common/` 子模块与 edk2 工具 |
| CI | `mt6771-ci` 已迁入 `Tools/`、`docs/`、`configs/`、`fnnas/kmod/`、`tools/`；`build.yml` 与 `build-trim-acl-shim.yml` 已按三仓布局改写 |
| 最新 CI | `build.yml` 多次全绿（`51773690341`、`51783250200`、`51794138872` 等）；`build-trim-acl-shim.yml` 首跑因缺 `mkdir -p work` 失败，已修复并同步快照配置，待重跑验证 |
| 与旧仓库对比 | 详见 [repo-comparison.md](repo-comparison.md)：2195 个旧 tracked 条目中 2163 个已迁入或合入内核树，其余 32 个为有意不存的补丁/配置或历史资料 |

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

- `APRDEB_WIFI`（1026 B）来自 `nvdata` 的 `/APCFG/APRDEB/WIFI`，含 WiFi MAC、国家码、
  发射功率表、5G 能力位。为保持与旧 CI 出包一致，它和 `WIFI_NVRAM`、`WIFI_CUSTOM` 一起随
  `edk2` 仓库保留，CI 照旧打进 kernel bundle 与 rootfs 镜像。
- `nvdata.img`、`vendor.img` 等原机分区备份含 IMEI / RF 校准，不要提交、不要打进公开镜像。
- 换机或想用本机 MAC 时，按根目录 `README.md` 的“替换 WiFi 校准”教程提取自己的
  `APRDEB_WIFI` 并覆盖 rootfs 的 `/lib/firmware/APRDEB_WIFI`。

## 下一步

1. 验证修复后的 `build-trim-acl-shim.yml` 跑通并产出 `trim-acl-shim.zip`。
2. 视需要决定：是否补 `padt00-v6.12.115` 内核树分支、是否在 `mt6771-ci` 自建 `kernel` release 让 ESP 不再依赖旧仓库、是否加跨仓 push 自动触发。
3. 把剩余旧专题文档里的旧路径按根目录“旧文档路径映射”逐篇修正。
