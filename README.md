# Airtel AirFiber AAP4221ZY: OpenWrt PR #26294 builds

Automatic builds of OpenWrt `main` with [openwrt/openwrt PR #26294](https://github.com/openwrt/openwrt/pull/26294) (`mediatek:filogic: airtel aap4221zy: merge ubi and ubi2`) applied, for people who want to try the PR before it is merged.

**Unofficial test builds. Not merged upstream. Flash at your own risk.**

## Download

Go to the [Releases](../../releases) page. The newest build is marked **Latest**.

Each release contains:

| File | Use |
|------|-----|
| `...initramfs-kernel.bin` | Boot over TFTP for the first migration (UART) |
| `...squashfs-sysupgrade.bin` | Flash with sysupgrade |
| `...squashfs-factory.ubi` | First install from stock firmware over root SSH, see below |
| `sha256sums` | Verify your download |
| `config.buildinfo` | Exact package config of the build |

## Build schedule

Builds run twice a day, at **00:00 IST** and **12:00 IST** (18:30 and 06:30 UTC), until the PR is merged. A new release is made only if OpenWrt `main` or the PR changed since the last one. You can also start one by hand from the **Actions** tab (Run workflow).

If the PR stops merging cleanly into `main`, the build fails until the PR author rebases it.

## What the PR changes

The old flash layout has two 128 MiB banks (`ubi`, `ubi2`) and a large `zyubi`. The PR merges them:

| | before | after |
|---|---|---|
| ubi | 128 MiB | 454 MiB |
| ubi2 | 128 MiB | removed |
| zyubi | ~218 MiB | 20 MiB (only `poeconf` kept) |


## Important: first install needs a migration

These images use **compat version 2.0**. A device on the current layout (compat 1.0) **cannot** sysupgrade directly, `sysupgrade -T` refuses the image.

If your device is still on stock firmware and you have root SSH, you can install without UART using `factory.ubi`, see [About `factory.ubi`](#about-factoryubi).

1. Enter the U-Boot shell (send `ATGU` twice at the `ZHAL>` prompt).
2. Load the initramfs image over TFTP:
   ```
   setenv ipaddr 192.168.1.1
   setenv serverip 192.168.1.2
   tftpboot 0x46000000 openwrt-mediatek-filogic-airtel_aap4221zy-initramfs-kernel.bin
   bootm 0x46000000
   ```
3. Once OpenWrt boots, copy the sysupgrade image to the router and run `sysupgrade -n <image>`.

The full and authoritative steps are in the PR description, check there if anything differs. After the device is on the new layout, normal sysupgrade works.

This changes the partition table (`mtdparts` in U-Boot env). 

### About `factory.ubi`

`factory.ubi` is used to flash OpenWrt from the **stock firmware over root SSH**, without UART. Follow the step by step guide: **[AAP4221ZY-OpenWrt-Install](https://github.com/anishthevictorious/AAP4221ZY-OpenWrt-Install)**.

- Take a full flash backup first. This method erases the stock firmware.
- Use `factory.ubi` and `sysupgrade.bin` from the **same release**.
- Do not write it by guesswork or give it to `sysupgrade`. Follow the guide exactly, a wrong step can leave the device unbootable.

The PR itself only defines the `sysupgrade.bin` image for this device. The workflow adds `factory.ubi` on top (`IMAGE/factory.ubi := append-ubi`), so it is not part of the PR.


### Need another package?

Please **raise a pull request** that adds it to `EXTRA_PACKAGES` in [`.github/workflows/build.yml`](.github/workflows/build.yml),do not add packages that need hardware this device does not have (for example USB).
