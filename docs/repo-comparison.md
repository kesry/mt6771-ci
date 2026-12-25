# 与旧单仓 edk2-mt6771 的差异清单

对照目录：`/workspace/test/edk2-mt6771`（远端 `https://github.com/kesry/edk2-mt6771`，HEAD `321ba2c`）。
新项目位于 `/workspace/oppoa3` 下的三个仓库：`mt6771-ci`、`mt6771-kernel`（`padt00-v6.18.58`）、`edk2`。

最后核对：**2026-12-25**。

## 1. 文件层面盘点（按旧仓库 `git ls-files`）

旧仓库共 **2195** 个 tracked 条目。逐项比对后：

- **2163 项已在新项目中有对应内容**：直接同路径保留、放入对应子仓，或按内核树规则合入 `mt6771-kernel`
  （例如 `kernel/6.18/connectivity/` → `drivers/misc/mediatek-connectivity/`，`kernel/6.18/vpu/` →
  `drivers/misc/mediatek-a3codec/`，`kernel/6.18/ccci*` → `drivers/misc/mediatek-ccci*`，
  `kernel/6.18/pinctrl/a3-pinctrl-msdc1/` → `mt6771-ci/Tools/a3-pinctrl-msdc1/`，
  `config-mainline-6.18.58` → `mt6771-ci/configs/`，视频解码测试头文件 → `mt6771-ci/Tools/a3-vcodec-32/include/`）。
- **其余 32 项未原样保留**，原因如下：

| 旧路径 | 数量 | 状态 / 原因 |
| --- | --- | --- |
| `kernel/6.18/patches/*.patch`、`kernel/6.18/config.fragment` | 9 | **按规则有意不存补丁文件**：`0001`–`0008` 与 `config.fragment` 已直接合入 `mt6771-kernel` 的 `padt00-v6.18.58` 分支 |
| `kernel/6.12.115/`（README、config.fragment、0001–0008 补丁） | 10 | **尚未迁入**：旧 6.12 参考内核。若需要，应按 `mt6771-kernel` 规则另建 `padt00-v6.12.115` 完整内核树分支，而不是把补丁文件放进仓库 |
| `docs/ci/*.log`（旧 CI 构建日志） | 11 | 历史日志（约 10 MB）未迁入，`docs/ci/README.md` 已迁入；需要时查旧仓库 |
| `README.en.md` | 1 | 旧英文 README 未迁入；里面还有 GRUB/安装器等过期段落，新英文说明在各仓库 README |
| `docs/security.md` | 1 | **有意不迁入**：含凭据保存说明；按项目规则凭据相关说明只写在工作区 README，不进仓库文档 |

> `Tools/a3wcn/prebuilt/a3wcn` 起初被 `Tools/a3wcn/.gitignore` 忽略而未提交，现已强制加入
> `mt6771-ci`（与旧仓库一致），保证没有 Go 环境的机器跑 `Tools/mk-wifi-userspace.sh` 时有预编译回退。

## 2. CI 工作流对比

| 项 | 旧仓库 `edk2-mt6771` | 当前三仓 `mt6771-ci` | 备注 |
| --- | --- | --- | --- |
| 工作流文件 | `build.yml`、`build-trim-acl-shim.yml` | 同名两个文件已迁移 | `build.yml` 六个 job：`build`、`esp`、`wifi-userspace`、`kernel`、`rootfs`、`disk` |
| `build`（UEFI） | 单仓根目录 `./build.sh` | 检出 `edk2/` 后执行 `./build.sh` | CI 已通过 |
| `esp` | `needs: build`，下载旧仓库 `kernel` release 作为回滚内核 | **与原 CI 一致**：`needs: build`，下载 `kesry/edk2-mt6771` release `kernel` | ESP 脚本用 `edk2/Tools/` |
| `kernel` | 下载 `linux-6.18.58.tar.xz` 再打 `kernel/6.18/patches` | 直接检出 `mt6771-kernel` 分支 `padt00-v<版本>` 编译 | 不再打补丁 |
| `rootfs` | fnnas / debian / alpine 矩阵 | 同矩阵；Debian/Alpine 直接安装内核和固件到 rootfs | `/lib/firmware` 打包前有断言检查 |
| `disk` | 三个 GPT 卡镜像 | 同原 CI | CI 已通过 |
| `build-trim-acl-shim.yml` | 解包上游 tarball + 快照配置 | 检出内核分支 + 更新后的快照配置 | 已跑通（run `51799027968`），vermagic 为 `6.18.58 SMP preempt mod_unload aarch64` |
| 触发方式 | 本仓 push / PR / dispatch | 本仓 push / PR / dispatch；dispatch 支持 `kernel_ref` / `edk2_ref` | 子仓 push 不会自动触发主仓 CI（见第 3 节） |

## 3. 与旧项目相比仍然存在的功能差异 / 缺口

1. **内核回滚 release 还在旧仓库**
   - `esp` job 仍从 `https://github.com/kesry/edk2-mt6771/releases/download/kernel/a3-kernel-boot.tar.gz`
     拉取回滚内核（为了和原 CI 出包一致）。
   - `mt6771-ci` 自己还没有把 `a3-kernel-boot.tar.gz` 发布为 GitHub Release 的流程。如果旧仓库的 `kernel`
     release 被删除，ESP 构建会失败；ESP 里的回滚内核也不会随新内核树更新。
   - 后续可选：在 `mt6771-ci` 增加发布 `kernel` release 的流程，验证后再切换 ESP 下载地址。

2. **子仓推送不会自动触发主仓 CI**
   - 往 `mt6771-kernel` 或 `edk2` 推送不会自动触发 `mt6771-ci` 的 `build.yml`，需要在 `mt6771-ci` 手动
     `workflow_dispatch`（可填 `kernel_ref` / `edk2_ref`）或推一次 `mt6771-ci` 提交。
   - 尚未配置跨仓 `repository_dispatch` 或 GitHub App 触发（避免在仓库配置额外 token）。

3. **`kernel/6.12.115` 未迁入**
   - 它是 6.18 之前的参考分支。按 `mt6771-kernel` 只放完整内核树的规则，未把它的补丁目录塞进任何仓库。
   - 需要复现 6.12 参考内核时，应下载 Linux 6.12.115 上游源码建 `padt00-v6.12.115` 分支并合入那 8 个补丁与
     `config.fragment`。

4. **旧提交历史未保留**
   - 三个新仓库都是重新初始化/新建分支后按职责提交的，不包含旧仓库从 2026-11 至今的逐次调试 commit 历史。
   - `padt00-v6.18.58` 保留了“上游纯基线 + 按补丁/模块分组”的 12 个提交，便于对照旧补丁。

5. **`Tools/` 中少数脚本的路径和本机假设**
   - 已适配三仓路径的：`Tools/build-kernel.sh`、`Tools/patch-bundle-dtb.sh`、`Tools/mk-wifi-userspace.sh`、
     `Tools/rootfs-lib.sh`、`Tools/check-rootfs-img.sh`、`Tools/ref_diff.sh`、`Tools/gen-clk-mt6771.js`、
     `Tools/vendor-shim-test.sh`。
   - `Tools/vendor-shim-test.sh` 原先还硬编码了旧开发容器的 `/workspace/toolchain/env.sh`，已改为存在才加载，
     默认内核树改为 `./kernel`（也可用 `KSRC` 指定）。
   - 其余历史脚本（如 `Tools/fetch-vendor-wireless.sh`）属于旧 6.12 vendor 方案，6.18 不调用，保留作参考。

6. **旧文档正文仍含旧路径与旧仓库链接**
   - `docs/*.md` 从旧仓库原样迁入，正文里仍有 `kernel/6.18/patches/...`、`Platform/...`、`/workspace/test/...`、
     `github.com/kesry/edk2-mt6771` 等旧写法。
   - `docs/build.md`、根目录 `README.md`、`docs/README.md` 已按三仓布局重写/补充映射；其余专题文档尚未逐篇改写。
   - 三仓路径对照：

   | 旧文档写法 | 三仓位置 |
   | --- | --- |
   | `kernel/6.18/`、`work/linux-6.18.58/` | `mt6771-kernel` 的 `padt00-v6.18.58` 分支（CI 检出为 `kernel/`） |
   | `kernel/6.18/connectivity` | `kernel/drivers/misc/mediatek-connectivity` |
   | `kernel/6.18/vpu` | `kernel/drivers/misc/mediatek-a3codec` |
   | `Platform/`、`Silicon/`、`BootShim/`、`Patches/`、`Common/` | `edk2` 仓库（CI 检出为 `edk2/`） |
   | `Tools/`、`fnnas/kmod/`、`tools/`、`docs/` | `mt6771-ci` 仓库根目录 |
   | `Platform/OPPO/A3Pkg/Firmware`（内核打包引用） | `edk2/Platform/OPPO/A3Pkg/Firmware` |

7. **镜像/Release 发布策略**
   - CI 目前上传 GitHub Actions artifacts（有保留期），没有像部分旧流程那样打 GitHub Release。
   - rootfs 的 fnOS 构建会运行外部仓库 `kesry/mainline-linux-mt6771` 的脚本并下载其 release 的 `trimfs.tgz`，
     这一点与原 CI 相同。
