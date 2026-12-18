# Qualcommax NSS Builder — AX3600 / 红米 AX6 定制构建

本仓库基于官方 [JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)
的 `ppe-nss` 构建体系，只为自己云编译 **小米 AX3600** 与 **红米 AX6**，
并同时提供两条独立的固件流水线：

| Workflow | 上游分支 | Wi‑Fi 卸载 |
|---|---|---|
| `Build ppe-nss`（`.github/workflows/build.yml`） | `openwrt-ppe-nss@ppe-nss` | `nss-wifi-drv` + NSS 固件 |
| `Build ppe-wifi-offload`（`.github/workflows/build-ppe-wifi-offload.yml`） | `openwrt-ppe-nss@ppe-wifi-offload` | PPE 加速，Wi‑Fi 保留在宿主机 AQL 路径，不使用 NSS |

两条线共用 `build-flavour.yml` 的编译、打包、发布与缓存逻辑，产物只在各自的 Release 前缀下发布。

## 机型范围

- `devices/xiaomi_ax3600/`：小米 AX3600。
- `devices/ipq807x-512m/`：本 fork 已精简为**只选红米 AX6**；该目录同时带自己的静态无线配置。
- 两个 workflow 的 `devices` 矩阵都只有 `xiaomi_ax3600` 和 `ipq807x-512m`。

## 两个版本的配置关系

`devices/common/config` 是公共的非 NSS 配置，包含两个版本都保留的软件包和编译选项：

- LuCI、OpenSSL、OpenSSH、curl、htop、iperf3、wpad-openssl；
- USB 存储、block-mount、TUN、WireGuard、ramoops、ppe-help；
- `qca-ppe-qos`、`luci-app-qca-ppe-qos`、`sqm-scripts`、`luci-app-sqm` 及 tc/sched/DCB 相关包；
- GCC 15 / Binutils 2.46 / mold / LTO / PIE、SSP、FORTIFY_SOURCE=3、RELRO 等加固设置；
- 全部 kmod、全部 nonshared 包与独立 ImageBuilder。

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

## 已移除的 ppe-update

本 fork 不提供 `ppe-update`：`devices/common/files.ppe-nss/` 的更新守护进程、LuCI 页面、
首启安装脚本和专属测试均已删除。其他第三方软件包保持原样。

更新固件请手动下载对应 workflow 的 sysupgrade 镜像，再用 LuCI 或 `sysupgrade` 刷入。

## 默认 Wi‑Fi 与首次启动配置

两款机型均带静态 `/etc/config/wireless`，首次启动即开启两个 AP：

- SSID：`Openwrt`
- 密码：`123456789`
- 加密：`sae-mixed`（WPA2/WPA3 过渡模式）
- 5 GHz：信道 36、HE160；2.4 GHz：信道 1、HE40；国家代码 DE（沿用原配置）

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
2. 在 Actions 中选择 **Build ppe-nss** 或 **Build ppe-wifi-offload**，手动 `Run workflow`。
3. 两条流水线也保留官方触发方式：相关路径 push，以及每日 UTC 01:00（北京时间 09:00）的有变更定时构建。
4. 成功后在该 workflow 对应的 `ppe-nss-*` 或 `ppe-wifi-offload-*` Release 下载：
   `openwrt-qualcommax-ipq807x-xiaomi_ax3600-squashfs-sysupgrade.bin` 或
   `openwrt-qualcommax-ipq807x-redmi_ax6-squashfs-sysupgrade.bin`。

只产 sysupgrade，不产 factory/initramfs；先有可用的 OpenWrt 再刷。同一个 workflow 中两个分组
全成功才会发布，任意一组失败会丢弃整个草稿。

编译与发布仍复用官方流水线的 feed 签名、target kmod feed、ImageBuilder、发布索引等逻辑。
若没有设置 `APK_SIGN_KEY` / `PAGES_DEPLOY_KEY`，workflow 会按官方逻辑给出警告/使用自身仓库的
发布路径；只需要下载镜像时不必使用这些密钥。

## 上游与许可

原始项目：[JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)；
固件源码：[JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss)。
GPL-2.0，见 [LICENSE](LICENSE)。原项目致谢见上游仓库。
