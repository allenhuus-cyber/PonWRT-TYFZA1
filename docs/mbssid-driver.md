# 同频多 SSID（mbssid）无线驱动集成说明

本仓库在 **PonWRT-TYFZA1 v0.9.5-beta** 的基础上，将社区项目
[allenhuus-cyber/TYFZA1-mbssid-driver](https://github.com/allenhuus-cyber/TYFZA1-mbssid-driver)
的 `rtl_ax_ap` 同频多 SSID 补丁直接合并进固件源码树，由 GitHub Actions 与固件一起编译，
因此发布的 `sysupgrade.bin` 内置多 BSS 驱动，无需再单独安装 `.ko` 或安装包。

## 来源与基线

| 项目 | 版本 / 提交 |
| :--- | :--- |
| 固件上游 | `LeoooChen/PonWRT-TYFZA1` `7655bfe53c8e68815564b9eecadc30ee0f35d011`（`v0.9.5-beta`） |
| 驱动来源 | `allenhuus-cyber/TYFZA1-mbssid-driver` `d4182cf555aed76515cbbb5ecf2e41ac34878a0a` |
| 驱动路径 | `port/overlay/target/linux/rtl9617c/files-6.18/drivers/net/wireless/realtek/rtl_ax_ap/` |

驱动目录整体取自 `TYFZA1-mbssid-driver` 的 `driver/rtl_ax_ap/`（共 74 个文件），其中相对上游修改的 5 个文件为：

- `beacon.h`
- `monitor.h`
- `pci.c`
- `role.h`
- `port0.h`

行尾统一为 LF，其余文件与上游逐字节一致。

## 功能范围

- 每个 radio 支持最多 8 个 BSS（1 个主 BSS + 7 个扩展 BSS），两个频段合计最多 16 个 SSID。
- 驱动增加扩展 BSS 状态、MBID / self-role 映射、每 BSS 的 beacon 与 BSSID CAM 处理、
  组播密钥与 TX 路由、接口生命周期处理，以及 port-0 MBSSID 寄存器初始化。

## 使用方式

刷入本仓库构建的固件后，驱动默认只启用原有主 SSID。扩展 SSID 在 LuCI
**网络 → 无线** 中添加：设备选同一 radio、模式接入点、网络选 `lan`（或自建接口），
填写自己的 SSID、密码和一个本机独有的本地管理单播 MAC。

- 保守配置建议先使用 WPA2-PSK / CCMP、`ieee80211w=0`；WPA3-SAE、PMF 与 WPA2/WPA3 混合也已在驱动项目验证。
- 同一 radio 下的所有 BSS 共用同一信道与频宽。
- 不要复制其他设备的无线配置。
- 不要将原厂驱动（无多 BSS 支持）与多 SSID 配置混用。

## 固件版本差异

- 本固件仅包含 `v0.9.5-beta` 的固件代码与上述驱动改动，不包含上游之后的其他提交。
- `VERSION` 标记为 `0.9.5-mbssid-beta`，用于在 LuCI 与发布记录中区分定制构建。

## 许可

驱动与修改沿用 `GPL-2.0-only`，与上游仓库一致；详见 [COPYING](../COPYING) 与驱动项目
[NOTICE.md](https://github.com/allenhuus-cyber/TYFZA1-mbssid-driver/blob/main/NOTICE.md)。
