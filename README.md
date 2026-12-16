# my-zwrt-build

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支）的个人自动编译仓库，参考教程：<https://github.com/fxfall/ZWRT/issues/269>。

## 目录结构

```text
configs/my.config              # 机型与插件配置（star_sg350h / zte_f7005mv3 / zte_g7615 + 6 个插件）
.github/workflows/build-zwrt.yml  # GitHub Actions 编译并发布到 Releases（含 ccache 加速）
```

## 已启用的插件

| 包名 | 来源 |
| --- | --- |
| `luci-app-zte-sqm` | ZWRT 内置 `package/zte` |
| `luci-app-fwupdate` | ZWRT 内置 `package/utils` |
| `luci-app-prism` | ZWRT 内置 `package/fxfall` |
| `luci-app-flowproxy` | ZWRT 内置 `package/fxfall` |
| `luci-app-lumen` | ZWRT 内置 `package/fxfall` |
| `luci-app-diskman` | `fxfall/luci` feed（`feeds.conf.default` 已锁定） |

## 触发编译

- 推送到 `configs/` 或 `.github/workflows/build-zwrt.yml` 时自动触发；
- 或在 **Actions → Build ZWRT Firmware → Run workflow** 手动触发（可传入 `config_file`、`enable_ccache`、`all_kmods`）。

编译完成后固件（`squashfs-sysupgrade.bin` / `initramfs.itb` / `sha256sums` / `.manifest` 等）发布到本仓库 **Releases**，标签形如 `zwrt-YYYYMMDD-<sha>`。

## 在线升级（OTA）

路由器 LuCI 中打开 `luci-app-fwupdate`，将目标仓库设置为 `warmJN/my-zwrt-build`，之后每次发布新 Release 即可在网页端一键检测升级。

> 说明：`luci-theme-design`、`luci-app-zte-sqm` 等属于 ZWRT 机型默认装配；`ZTE G7615` 目前上游仅产出 `initramfs.itb`。
