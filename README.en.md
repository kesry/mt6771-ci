# mt6771-ci

[中文](README.md) | English

Main repository for the **OPPO A3 2018 (PADT00, MediaTek MT6771 / Helio P60)** port:
documentation, scripts, workflows and CI/CD. It does not hold kernel or EDK2 source trees.

Device: MT6771 (4×Cortex-A73 + 4×Cortex-A53, **64-bit** ARMv8-A), 4 GB RAM, 128 GB eMMC,
1080×2280 Novatek NT36672A display/touch, MT6358 PMIC, MT6631 Wi-Fi/BT/GPS, Micro-USB.

Companion repositories:

- Kernel tree: [kesry/mt6771-kernel](https://github.com/kesry/mt6771-kernel) — branches named
  `padt00-v<version>` (default `padt00-v6.18.58`). **Full kernel trees only; no patch files.**
- UEFI: [kesry/edk2](https://github.com/kesry/edk2) — EDK2 platform packages, BootShim, pinned
  upstream submodules and firmware/ESP tools.

## Layout

```
Tools/                  Kernel / rootfs / Wi-Fi userspace scripts
Tools/a3wcn/            Wi-Fi userspace helper (Go; replaces wmt_loader/wmt_launcher)
Tools/wifi-userspace/   Wi-Fi service units and installer
Tools/a3-pinctrl-msdc1/ microSD pinmux out-of-tree module
fnnas/kmod/             fnOS trim_acl_shim kernel module
tools/a3-peek/          Physical memory peek module
configs/                config-mainline-6.18.58 (full config snapshot for out-of-tree modules)
docs/                   Porting documentation (migrated from old single repo)
.github/workflows/      build.yml and build-trim-acl-shim.yml
```

## CI

`build.yml` runs on pushes to `mt6771-ci` `main`, on a nightly schedule (to pick up commits in
`mt6771-kernel` or `edk2`), and via manual `workflow_dispatch` (with `kernel_ref` and `edk2_ref`
overrides). Jobs:

| Job | Artifacts |
| --- | --- |
| `build` | `mt6771-uefi-<run>` (FD, EFI apps), `boot-uefi-<run>`, `a3-tools-<run>` |
| `esp` | `esp-<run>` (`esp.img`, `esp.simg`, rEFInd files) — keeps the original CI rollback kernel URL |
| `wifi-userspace` | `a3-wifi-userspace-<run>` |
| `kernel` | `kernel-boot-<run>` (`a3-kernel-boot.tar.gz`), `kernel-log-<run>` |
| `rootfs` | `a3-rootfs-{uefi,debian,alpine}-{img,simg}-<run>` |
| `disk` | `a3-disk-{alpine,debian,fnnas}-<run>` (`.img.gz` + sha256) |

`build-trim-acl-shim.yml` separately builds `trim_acl_shim.ko` into artifact `trim-acl-shim`
and checks vermagic `6.18.58 SMP preempt mod_unload aarch64`.

CI checkout layout inside a job: `mt6771-ci` at the workspace root, `mt6771-kernel` at `kernel/`,
`edk2` at `edk2/`.

## Rootfs contents and unpacking files yourself

The CI-built `a3-rootfs-*.img` images **already contain** the kernel, modules and `/lib/firmware`
Wi-Fi files (including the same `APRDEB_WIFI`, `WIFI_NVRAM`, `WIFI_CUSTOM` as the original CI).
The rootfs builders unpack and install them directly into the rootfs tree; they do **not** run
the bundle's `install.sh`. `install.sh` inside `a3-kernel-boot.tar.gz` is meant for **updating a
kernel package later** on an installed system.

Image formats:

- `a3-rootfs-*.img`: raw ext4 filesystem image (no partition table) → `sudo mount -o loop <img> /mnt/rootfs`
- `a3-rootfs-*.simg`: Android sparse image → convert first with `simg2img`
- `a3-disk-*.img.gz`: compressed GPT disk image → `gzip -d`, then `losetup -Pf` and mount the partition

### Copy files into a rootfs manually (without `install.sh`)

```sh
mkdir -p kernel-bundle
tar -xzf a3-kernel-boot.tar.gz -C kernel-bundle

# 1) Wi-Fi firmware and calibration into /lib/firmware
sudo mkdir -p /mnt/rootfs/lib/firmware
sudo cp -a kernel-bundle/firmware/. /mnt/rootfs/lib/firmware/

# 2) Kernel, DTBs and modules
VER=$(ls kernel-bundle/lib/modules | head -1)
sudo cp -a kernel-bundle/boot/. /mnt/rootfs/boot/
sudo mkdir -p /mnt/rootfs/lib/modules
sudo cp -a "kernel-bundle/lib/modules/$VER" /mnt/rootfs/lib/modules/
sudo depmod -b /mnt/rootfs "$VER"

# 3) Wi-Fi userspace and service (systemd shown; OpenRC unit is services/a3-wifi.openrc)
sudo install -D -m 0755 kernel-bundle/a3wcn /mnt/rootfs/usr/sbin/a3wcn
sudo install -D -m 0644 kernel-bundle/services/a3-wifi.service /mnt/rootfs/etc/systemd/system/a3-wifi.service
sudo mkdir -p /mnt/rootfs/etc/systemd/system/sysinit.target.wants
sudo ln -sf ../a3-wifi.service /mnt/rootfs/etc/systemd/system/sysinit.target.wants/a3-wifi.service
```

### Replacing Wi-Fi calibration with your own `APRDEB_WIFI` (optional)

The default CI images ship Wi-Fi calibration matching the original CI. To use your own phone's
Wi-Fi MAC, country code, TX power tables and 5 GHz capability flag, extract `WIFI` from that
phone's `nvdata` partition:

```sh
adb shell su -c 'cat /mnt/vendor/nvdata/APCFG/APRDEB/WIFI' > APRDEB_WIFI
wc -c APRDEB_WIFI   # must be 1026 bytes

# Or from a local nvdata.img ext4 dump:
debugfs -R "dump /APCFG/APRDEB/WIFI APRDEB_WIFI" nvdata.img

# Install into the rootfs (overrides the bundled one):
sudo install -D -m 0644 APRDEB_WIFI /mnt/rootfs/lib/firmware/APRDEB_WIFI
```

Never put raw `nvdata.img` or other backups containing IMEI into public repositories or public
images. On-device later kernel updates can use the bundle's `./install.sh`; it keeps an existing
`APRDEB_WIFI` on the target.
