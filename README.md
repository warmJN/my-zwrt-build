# my-zwrt-build

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支）的个人自动编译仓库，参考教程：<https://github.com/fxfall/ZWRT/issues/269>。

## 目录结构

```text
configs/star_sg350h.config       # STAR SG350H
configs/zte_f7005mv3.config      # ZTE F7005MV3
configs/zte_g7615.config         # ZTE G7615
.github/workflows/build-zwrt.yml # GitHub Actions：三机型矩阵并行编译 + 汇总发布 Release（含 ccache）
```

> OpenWrt 的 `CONFIG_TARGET_zte_zx279133_DEVICE_*` 是单选项，一份 `.config` 只能选一个机型，因此每个机型单独一份配置，由工作流矩阵并行编译后合并发布。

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

- 修改并推送 `configs/` 或 `.github/workflows/build-zwrt.yml` 时自动触发；
- 或在 **Actions → Build ZWRT Firmware → Run workflow** 手动触发：
  - `devices`：`all`（默认，三机型）或单个机型；
  - `enable_ccache`：是否启用 ccache + dl 缓存（默认开启）；
  - `all_kmods`：是否额外编译全部 kmod（默认关闭）。

每个机型 Job 在 `Apply .config` 之后有一步 `Verify requested device & packages`，会校验机型与 6 个插件确实被 `defconfig` 保留，缺失时提前失败而不是等编译结束。

## 产物（Releases）

标签形如 `zwrt-YYYYMMDD-<fxfall/ZWRT sha>`，包含：

- 各机型固件镜像（文件名自带机型，如 `*-star_sg350h-squashfs-sysupgrade.bin`、`*-initramfs.itb`）；
- 合并后的 `sha256sums`；
- `<机型>.manifest`、`<机型>-config.buildinfo`、`<机型>-feeds.buildinfo`、`<机型>-version.buildinfo`、`profiles.json`。

> 说明：`ZTE G7615` 上游当前仅产出 `initramfs.itb`；`F7005MV3` 视上游状态产出对应镜像。

## 在线升级（OTA）

路由器 LuCI 中打开 `luci-app-fwupdate`，把固件仓库设置为 `warmJN/my-zwrt-build`，之后每次发布新 Release 即可在网页端检测并升级。
