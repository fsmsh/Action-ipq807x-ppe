# Architecture（AX3600 / Redmi AX6 定制 fork）

## Workflows

| Workflow | 上游与 flavour | 构建分组 | Release |
|---|---|---|---|
| `build.yml` | `ppe-nss`，追加 `devices/common/config.ppe-nss` | `xiaomi_ax3600`、`ipq807x-512m`（只含 `redmi_ax6`） | `ppe-nss-*` |
| `build-ppe-wifi-offload.yml` | `ppe-wifi-offload`，不追加 NSS fragment | 同上 | `ppe-wifi-offload-*` |
| `lint.yml` | 不编译 | actionlint、shellcheck、yamllint、prune/custom-conflicts 测试 | — |
| `custom.yml` | 不编译整包；用某 release 的 ImageBuilder 按 issue 定制 | 单镜像 | `custom-<issue>-<run>`，7 天 |
| `pages.yml` | 不编译；重发布选择器 | — | — |

两个构建 workflow 都调用 [build-flavour.yml](../.github/workflows/build-flavour.yml)，只在
`upstream_ref`、`variant`、`release_prefix`、`feeds` 与 `config_fragment` 上不同。
两者都只有两个矩阵分组，并各自保留 workflow_dispatch、相关 push 与每日 UTC 01:00 定时触发。

## Pipeline

```text
check ──> release (draft) ──> build 两分组 ──> publish ──> prune ──> feed/site
  └────> stats
```

| Job | 说明 |
|---|---|
| `check` | 解析上游（以及 ppe-nss 的 nss-packages）SHA。定时跑仅当最新同前缀 release 的正文没有记录当前 SHA 才编译；push/manual 总是编译。 |
| `stats` | 更新下载统计。 |
| `release` | 建草稿 release 并写入源 SHA。 |
| `build` | 每个分组：检出上游源码 → `prepare-build.sh` → 设置 feed 签名与 target kmod feed 元数据 → 可复现环境、dl 缓存、ccache → 编译 → 上传 sysupgrade/校验和/buildinfo/ImageBuilder/overlay → 暂存 kmod feed artifact。 |
| `publish` | 两组全成功才发布；任一失败删掉草稿。 |
| `prune` | 每个前缀各留最新 3 个 release，先折算下载计数。 |
| `feed` | 把 target packages 与发布索引推到 gh-pages；`PREFIXES` 同时索引 ppe-nss 与 ppe-wifi-offload。 |

## prepare-build.sh

1. 追加 `FEEDS`：ppe-nss 有 `nss` + LuCI fork；ppe-wifi-offload 只有提供 `luci-app-qca-ppe-qos` 的 LuCI fork。
2. `feeds update/install`；只有 `variant=ppe-nss` 才应用 `patches/feeds/ppe-nss` 的 sqm-scripts 补丁。
3. 依次拼接 `devices/common/config`、`devices/<group>/config`、输入 `config_fragment`。
   ppe-nss 的最后一项是 `devices/common/config.ppe-nss`（三个 NSS 设置）；ppe-wifi-offload 不追加。
4. `make defconfig`；校验所有请求的非 n 符号未被丢弃；然后覆盖叠加 `files` 层。

本 fork 已删除 `devices/common/files.ppe-nss`（原 ppe-update overlay），所以两层构建均不含
ppe-update 的二进制、init、uci-defaults、LuCI 菜单/页面或 ACL。`devices/common/files` 保留
SSH、999-QOL_config 和 keep-apk-conffiles。

## Defaults

`devices/common/files/etc/uci-defaults/999-QOL_config`：WAN input DROP、BCP38=0、NTP server=1、
不添加 DHCP option 42、uhttpd redirect_https=0，并写 qol_defaults=1 只应用一次。
无线不由此脚本设置：`devices/xiaomi_ax3600` 和 `devices/ipq807x-512m` 各自在 `files/etc/config/wireless`
静态提供两个已启用的 AP，SSID `Openwrt`、密钥 `123456789`、`sae-mixed`。

## Notes

- `CONFIG_ALL_KMODS=y` 与 `CONFIG_ALL_NONSHARED=y` 会编出 kmod/nonshared 包供 feed 使用，不代表默认镜像全装。
- ppe-wifi-offload 不使用 NSS：它的 Wi‑Fi 卸载在内核/ath11k 补丁里，依赖该分支默认的 `CONFIG_QCOM_80211AX_PPE=y`。
- `scripts/publish-site.sh` 的 `PREFIXES` 是 `ppe-nss ppe-wifi-offload`；原有 `site/app.js` 选择器只读 legacy `releases` 字段（ppe-nss），ppe-wifi 的索引在 `releases.json.flavours`。
- 被删除的 ppe-update 不再有实现或测试。仓库保留的只读索引、custom workflow 与发布脚本不依赖它运行。
