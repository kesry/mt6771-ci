# 与旧单仓 edk2-mt6771 的差异清单

对照目录：`/workspace/test/edk2-mt6771`（远端 `https://github.com/kesry/edk2-mt6771`，HEAD `321ba2c`）。
新项目位于 `/workspace/oppoa3` 下的三个仓库：`mt6771-ci`、`mt6771-kernel`（`padt00-v6.18.58` 等分支）、`edk2`。

最后核对：**2026-12-25**（第二轮差异处理完成）。

## 1. 文件层面盘点（按旧仓库 `git ls-files`，共 2195 个条目）

逐条比对后，旧仓库**所有有效代码、工具、配置与文档内容都已进入新项目**，只剩 1 个文件按安全规则有意不迁入：

| 旧路径 | 数量 | 新项目去向 / 原因 |
| --- | --- | --- |
| `kernel/6.18/patches/*.patch`、`kernel/6.18/config.fragment` | 9 | 按规则**不存补丁文件**，已直接合入 `mt6771-kernel` 的 `padt00-v6.18.58` 分支提交 |
| `kernel/6.12.115/`（8 个补丁 + config.fragment + README） | 10 | 已整理成 `mt6771-kernel` 的完整内核树分支 **`padt00-v6.12.115`**（纯上游 6.12.115 基线 + 8 个补丁各一提交 + 合并 `config.fragment`），不含补丁文件；该分支 README 说明已写入 `mt6771-kernel` 的 `main` README |
| `docs/ci/*.log`（11 份旧 CI 构建日志） | 11 | **已迁入** `mt6771-ci/docs/ci/`（已扫描确认不含凭据或私钥） |
| `README.en.md` | 1 | 已按当前三仓布局新写英文说明 **`mt6771-ci/README.en.md`**（旧英文 README 有 GRUB/安装器等过期段落，未照搬） |
| `docs/security.md` | 1 | **有意不迁入**：凭据保存说明按项目规则只能写在工作区 `README.md`，不写进仓库文件 |
| 其余 2163 项（平台包、驱动、子模块 gitlink、BootShim、Patches、Tools、vendored 内核子树、configs、fnnas/kmod、tools/a3-peek、markdown 文档等） | 2163 | 均已迁入对应仓库或合入内核树；`Tools/a3wcn/prebuilt/a3wcn` 也已强制入库作无 Go 环境的回退 |

## 2. CI 工作流对比与状态

| 工作流 / Job | 现状 |
| --- | --- |
| `build.yml` — `build` | 在 `edk2/` 构建 UEFI 与调试工具，CI 已通过 |
| `build.yml` — `esp` | 与原 CI 一致：`needs: build`，下载旧仓库 `kernel` release 作为回滚内核（用户明确保留此项） |
| `build.yml` — `wifi-userspace` | 构建 `a3wcn` 用户态包，CI 已通过 |
| `build.yml` — `kernel` | 从 `mt6771-kernel` 分支直接构建完整内核树（不下载补丁、不打补丁），CI 已通过；`KVER` 由 `kernel/Makefile` 自动读取 |
| `build.yml` — `rootfs` | fnnas / debian / alpine 矩阵；直接安装内核、模块和 `/lib/firmware` 到 rootfs（不调用 `install.sh`），打包前断言固件存在 |
| `build.yml` — `disk` | 三个 GPT 卡镜像，CI 已通过 |
| `build-trim-acl-shim.yml` | 已修复 `work/` 目录与 `LOCALVERSION` 版本名问题并刷新快照配置，实跑通过（run `51799027968`），vermagic 为 `6.18.58 SMP preempt mod_unload aarch64` |

触发与分支选择：

- `build.yml` 触发方式：`mt6771-ci` 的 `main` push / PR、手动 `workflow_dispatch`、以及**每天定时调度**
  （`schedule`：`23 17 * * *` UTC，即北京时间每天 01:23）。
- 定时调度与手动 dispatch（填默认分支）会自动拉取 `mt6771-kernel` / `edk2` 的对应最新提交。
- 手动 dispatch 可填 `kernel_ref`（如 `padt00-v6.18.58` 或 `padt00-v6.12.115`）与 `edk2_ref`。
- 没有用 `repository_dispatch` 做即时跨仓触发：那需要在其它仓库保存有跨仓权限的 PAT secret，
  与项目“不在仓库配置额外凭据”的约定冲突。

## 3. 有意保留的差异（非缺陷）

1. **ESP 回滚内核仍取自旧仓库 `kernel` release**
   - 按用户要求保留与原 CI 完全一致的行为；`mt6771-ci` 不自建该 release。

2. **旧提交历史不在新仓库主线分支中**
   - 三个新仓库按职责重新组织提交；`padt00-v6.18.58`（12 个提交）与 `padt00-v6.12.115`（10 个提交）
     都是“纯上游基线 + 各补丁/模块独立提交”。
   - 旧仓库 `kesry/edk2-mt6771` 保持不动，完整历史与逐次调试记录继续保留在原仓库（本地 `/workspace/test/edk2-mt6771` 也在）。
     不把旧单仓整树历史塞进 `mt6771-ci`，以遵守“mt6771-ci 不存放内核与 edk2 源码”的分仓规则。

3. **部分旧专题文档正文仍含旧路径写法**
   - 已从单仓迁入的 `docs/*.md` 正文里仍可能写 `kernel/6.18/patches/...`、`Platform/...`、`github.com/kesry/edk2-mt6771`。
   - `README.md` 与 `docs/README.md` 已给出路径映射表，`docs/build.md` 已按三仓重写；专题文档保留原叙述以便查历史，阅读时按映射表换算路径。
   - 另：`Tools/fetch-vendor-wireless.sh` 默认仓库地址已从 gh-proxy 前缀改回 `https://github.com/...` 直连。

## 4. 三仓路径速查

| 旧文档写法 | 三仓位置 |
| --- | --- |
| `kernel/6.18/`、`work/linux-6.18.58/` | `mt6771-kernel` 的 `padt00-v6.18.58` 分支（CI 检出为 `kernel/`） |
| `kernel/6.12.115/` | `mt6771-kernel` 的 `padt00-v6.12.115` 分支（完整内核树） |
| `kernel/6.18/connectivity` | `kernel/drivers/misc/mediatek-connectivity` |
| `kernel/6.18/vpu` | `kernel/drivers/misc/mediatek-a3codec` |
| `kernel/6.18/ccci*` | `kernel/drivers/misc/mediatek-ccci*` |
| `kernel/6.18/pinctrl/a3-pinctrl-msdc1` | `mt6771-ci/Tools/a3-pinctrl-msdc1` |
| `kernel/6.18/config-mainline-6.18.58` | `mt6771-ci/configs/config-mainline-6.18.58` |
| `Platform/`、`Silicon/`、`BootShim/`、`Patches/`、`Common/`、`build.sh` | `edk2` 仓库（CI 检出为 `edk2/`） |
| `Tools/`、`fnnas/kmod/`、`tools/`、`docs/` | `mt6771-ci` 仓库根目录 |
| 旧仓库的 `Tools/mkesp.sh`、`mkbootimg-a3.py` 等固件工具 | `edk2/Tools/` |
