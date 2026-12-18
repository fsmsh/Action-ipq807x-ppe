# Qualcommax NSS Builder — AX3600 / 红米 AX6 定制构建

本仓库基于官方 [JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
的 `ppe-nss` 构建体系，只为自己云编译 **小米 AX3600** 与 **红米 AX6**，
并同时提供两条独立的固件流水线：

| Workflow | 上游分支 | Wi‑Fi 卸载 |
|---|---|---|
| `Build ppe-nss`（`.github/workflows/build.yml`） | `openwrt-ppe-nss@ppe-nss` | `nss-wifi-drv` + NSS 固件 |
| `Build ppe-wifi-offload`（`.github/workflows/build-ppe-wifi-offload.yml`） | `openwrt-ppe-nss@ppe-wifi-offload` | PPE 加速，Wi‑Fi 保留在宿主机 AQL 路径，不使用 NSS |

两条线共用 `build-flavour.yml` 的编译、打包、发布逻辑，产物只在各自的 Release 前缀下发布。
**只编译固件**：只产出 sysupgrade 镜像，不发布 kmod feed、ImageBuilder 或在线镜像选择器。

## 机型范围

- `devices/xiaomi_ax3600/`：小米 AX3600。
- `devices/ipq807x-512m/`：只选红米 AX6；该目录同时带自己的静态无线配置。
- 两个 workflow 的 `devices` 矩阵都只有 `xiaomi_ax3600` 和 `ipq807x-512m`。

## 两个版本的配置关系

`devices/common/config` 是公共的非 NSS 配置，包含两个版本都保留的软件包和编译选项：

- LuCI、OpenSSL、OpenSSH、curl、htop、iperf3、wpad-openssl；
- USB 存储、block-mount、TUN、WireGuard、ramoops、ppe-help；
- `qca-ppe-qos`、`luci-app-qca-ppe-qos`、`sqm-scripts`、`luci-app-sqm` 及 tc/sched/DCB 相关包；
- GCC 15 / Binutils 2.46 / mold / LTO / PIE、SSP、FORTIFY_SOURCE=3、RELRO 等加固设置。

`devices/common/config.ppe-nss` 是只在 ppe-nss 流程追加的片段，**只增加三项 NSS Wi‑Fi 配置**：

```text
CONFIG_PACKAGE_kmod-nss-wifi-drv=y
CONFIG_ATH11K_NSS_WIFI=y
CONFIG_NSS_FIRMWARE_VERSION_12_5=y
```

ppe-wifi-offload 流程不传这个片段、不添加 `nss-packages` feed，除此之外使用同一份公共配置。
它的 Wi‑Fi 卸载来自 `ppe-wifi-offload` 分支自己的 ath11k/mac80211 与 PPE 代码
（该分支 `config-default` 默认 `CONFIG_QCOM_80211AX_PPE=y`），不是可选的 NSS 软件包。
`qca-ppe-qos` 和修改版 `sqm-scripts` 来自该分支源码树；`luci-app-qca-ppe-qos` 由 LuCI fork feed 提供。

`scripts/prepare-build.sh` 依次拼接 `devices/common/config`、`devices/<设备>/config` 和可选的
`CONFIG_FRAGMENT`，执行 `make defconfig`，并校验配置里所有被置为 `=y` 的符号在 defconfig
之后仍然保留——任何依赖不满足被 kconfig 静默丢弃的符号都会让构建直接失败。

### 固件只包含选中的包

与上游 fork 不同，本仓库**不再启用** `CONFIG_ALL_KMODS`、`CONFIG_ALL_NONSHARED`、`CONFIG_IB`：
只编译上面配置里明确选中的包，构建更快、占用的磁盘更小。
代价是没有自建的 kmod APK feed：刷机后普通软件包仍可从固件自带的 OpenWrt 官方源更新，
但官方源的 `kmod-*` 与这个自编译内核的 vermagic 不匹配，无法在线安装；
需要额外的 kmod 时，把它加进对应配置文件后重新编译即可。

## 已移除的 ppe-update

本 fork 不提供 `ppe-update` 及其更新守护进程、LuCI 页面和首启安装脚本。
更新固件请手动下载对应 workflow 的 sysupgrade 镜像，再用 LuCI 或 `sysupgrade` 刷入。

## 默认 Wi‑Fi 与首次启动配置

两款机型均带静态 `/etc/config/wireless`，首次启动即开启两个 AP：

- 5 GHz AP：SSID `Xiaomi_7322_5G`，信道 149、HE80，`cell_density 0`，国家代码 CN
- 2.4 GHz AP：SSID `Xiaomi_7322`，信道 11、HE20，`cell_density 0`，国家代码 US
- 两个 AP 共用：密码 `123456789`，加密 `psk2`（WPA2），`time_advertisement 2`

> 警告：上述密码和 Wi‑Fi 密钥是公开写在仓库里的固定值。刷入后请先改 Wi‑Fi 密码，
> 并给 root 设置密码；不要把这个 PSK 用在不可信网络。

`devices/common/files/etc/uci-defaults/999-QOL_config` 仍只在首次启动生效一次，
并通过 `system.@system[0].qol_defaults=1` 记录，避免覆盖用户后续修改。当前默认值为：

- WAN 防火墙 zone 的 `input` 设为 `DROP`；
- BCP38 保留并配置 `wan`，但 `enabled='0'`；
- `system.ntp.enable_server='1'`；
- **不**向 LAN 下发 DHCP option 42，不再根据 LAN 地址添加该选项；
- `uhttpd.main.redirect_https='0'`，不强制 HTTP → HTTPS 重定向。

## 如何云编译

1. 把本仓库推送到你自己的 GitHub 仓库的 `main` 分支，开启 Actions。
2. 在 Actions 中选择 **Build ppe-nss** 或 **Build ppe-wifi-offload**，手动 `Run workflow`
   （两个 workflow 都只有 `workflow_dispatch`，没有任何自动或定时触发）。
3. 每个 workflow 用矩阵并行编译 `xiaomi_ax3600` 和 `ipq807x-512m` 两台设备。
   两组都成功后才把草稿 Release 正式发布；任意一组失败会删掉草稿并报错。
4. 成功后在该 workflow 对应的 `ppe-nss-*` 或 `ppe-wifi-offload-*` Release 下载：
   `openwrt-qualcommax-ipq807x-xiaomi_ax3600-squashfs-sysupgrade.bin` 或
   `openwrt-qualcommax-ipq807x-redmi_ax6-squashfs-sysupgrade.bin`，
   同附 `sha256sums-<设备>.txt` 和 `config-<设备>.buildinfo`。
5. 每个前缀只保留最新 3 个 Release，更早的 Release 连同 tag 自动删除。

只产 sysupgrade，不产 factory/initramfs；先有可用的 OpenWrt 再刷。
不需要配置任何 secrets（不再使用 `APK_SIGN_KEY` / `PAGES_DEPLOY_KEY`）。

### 缓存

- `dl-*`：OpenWrt 源码下载缓存，避免镜像站抖动导致重新下载；
- `ccache-<variant>-<toolchain hash>-*`：编译器缓存，key 覆盖全部 toolchain 输入，toolchain 变化时自动从空缓存开始。

## 上游与许可

原始项目：[JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)；
固件源码：[JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss)。
GPL-2.0，见 [LICENSE](LICENSE)。原项目致谢见上游仓库。
