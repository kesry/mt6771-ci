# mt6771-ci

OPPO A3 / MT6771 移植项目的主仓库：只负责「文档 + 流程 + 自动化」，不存放内核与 edk2 源码
（分别在 [mt6771-kernel](https://github.com/kesry/mt6771-kernel)、
[edk2](https://github.com/kesry/edk2) 仓库）。
内核树在 mt6771-kernel 的 `padt00-v<版本号>` 分支（当前 `padt00-v6.18.58`），该仓库只提供内核树、不提供补丁文件。

设备：OPPO A3 2018（PADT00，MediaTek MT6771 / Helio P60，4×Cortex-A73 + 4×Cortex-A53，
**64 位 SoC**，4 GB RAM + 128 GB eMMC，1080×2280 NT36672A，Micro-USB）。

> 当前状态（2026-12-25）：仓库刚初始化，只有本说明；移植文档、脚本、工作流与 CI 待从旧单仓
> [kesry/edk2-mt6771](https://github.com/kesry/edk2-mt6771) 迁入。整个项目的规划与工作区约定见
> 工作区根目录的 `README.md`。

## 职责

| 范围 | 内容 |
| --- | --- |
| 移植文档 | 设备信息、分区备份说明、阶段计划、移植笔记（`docs/`） |
| 脚本工具 | 经过验证的 boot 打包/解包、DTB 处理等脚本（`tools/`） |
| 解包产物 | 从原机镜像提取/反编译的中间产物（`artifacts/`） |
| 工作流 | 构建、打包、刷机、回滚的操作步骤（`workflows/`） |
| 用户态与系统镜像 | rootfs、initramfs、系统镜像构建脚本（按实际落地内容建目录） |
| CI/CD | GitHub Actions：内核与镜像构建、产物归档、Release |

## 目录规划

```
docs/            移植文档；0-progress.md 作为进度与文档索引入口
tools/           经过验证、可复用的脚本
artifacts/       原机镜像的解包产物与必要的二进制输入
workflows/       可执行的操作流程（刷机、构建、回滚）
.github/         CI 工作流
```

目录在对应内容落地时创建，每个目录带一份说明文件。

## 约定

- 构建产物不入库；构建放 CI / 远端构建机。
- 提交信息 `<area>: <summary>`；内核树分支在 `mt6771-kernel` 仓，命名 `padt00-v<upstream>`；
  本仓库分支用 `feat/<name>`、`fix/<name>`。
- 工作区不是 git 仓库；工作区根目录的 `README.md` 记录整体规划与当前进度。
- 原机分区备份含本机独有的 MAC / IMEI，不要打进发行版镜像，也不要提交到本仓库。
