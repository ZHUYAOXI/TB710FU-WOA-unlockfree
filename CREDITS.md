# 致谢与来源 / Credits

本项目是一次社区折腾的记录。思路、镜像、工具链都不是我一个人从零做出来的——
特此把用到的公开项目和来源写清楚。

## 主要参考（最需要感谢的两个）

### 1. [ArmadaOS-Freedom/armadaos-freedom](https://github.com/ArmadaOS-Freedom/armadaos-freedom)

- **免解锁刷机思路提供**。
- 本仓库“Bootloader 保持锁定，用 testkey 启动链 + 9008/EDL 写入”的思路来源于该项目/社区。
- 本仓库没有复制该项目的代码；只在 README 中致谢其思路与资料。

### 2. [deinthoedoka/TB710FU-WOA](https://github.com/deinthoedoka/TB710FU-WOA)

- **本项目的主要参考项目**。
- 本仓库使用的 **2026-12-12 直刷包**（`images/boot_a.img`、`misc_zero.img`、`super_esp.img`、
  `win11_userdata.img`）来自该项目；U-Boot / UEFI / 驱动与真机测试经验也来自这里。
- 本仓库 README 的项目结构、硬件支持表述参考了该项目的 README。
- 授权：MIT License（Copyright (c) 2026 TB710FU Windows on ARM port contributors）。
  其 `CREDITS.md` 里还列了大量上游（U-Boot、Project-Silicium/Mu-Silicium、Project Mu、Mesa、SharkyWoA 等）。
- 原项目的直刷流程要求 **已解锁 Bootloader**；本仓库的差异只是把它改成 **免解锁** 的 9008 方案。

## 手写笔（主动笔）驱动特别致谢

### [DrrrrrrZM](https://github.com/DrrrrrrZM) —— `tb710touch` 主动笔驱动源码提供者

本仓库实测使用的 `tb710touch` 1.0.0.6 主动笔支持源码来自其 fork
[DrrrrrrZM/TB710FU-WOA](https://github.com/DrrrrrrZM/TB710FU-WOA) 的 [`touch-active-pen` 分支](https://github.com/DrrrrrrZM/TB710FU-WOA/tree/touch-active-pen)
（commit [`59c63a38`](https://github.com/DrrrrrrZM/TB710FU-WOA/commit/59c63a383fd948320f923948ee0e0cad038cc6ec)）。
该版本新增了 NT36532 主动笔使能、HID Pen 集合（笔尖/悬停/侧键/橡皮/压感/坐标）与笔数据解析。
**特别感谢 DrrrrrrZM 提供这份驱动源码**，让 TB710FU 的主动笔压感/笔键支持得以落地。

## 其它重要来源

| 来源 | 用到了什么 | 许可 |
|---|---|---|
| [lich-wang/tb710fu-hyperos](https://github.com/lich-wang/tb710fu-hyperos) | 9008 工具链与经验：kit 的 `tb` 模块（`check` / `backup` / `Writer` / layout）、Python + bkerler/edl 运行时、`docs/boot-chain.md`、CN 17.0.04.279 的 `abl.elf`、`xbl_s_devprg_ns.melf` 9008 loader | GPL-2.0（本仓库不复制其源码，只引用/依赖其工具包；如需分发其工具包，请遵守其 GPL 条款） |
| AOSP `avbtool` / `testkey_rsa4096` | `avbtool.py` 原文件（文件头保留版权），AVB hash footer / vbmeta 重签；testkey RSA-4096 公开测试密钥 | 见 `avbtool.py` 文件头（AOSP） |
| [WASDDestroy TB710FU Doc](https://wasddestroy.site/tb710fu-doc/) | 9008 进法、`sn.img`/frp 等调研细节 | 资料参考 |
| [bkerler/edl](https://github.com/bkerler/edl) | HyperOS kit 内置的 EDL 客户端（Sahara/Firehose） | GPL-3.0（通过 kit 使用） |
| [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium)、[Microsoft Mu](https://github.com/microsoft/mu_basecore) | TB710FU-WOA 的 UEFI 基线 | BSD-2-Clause-Patent 等 |
| [U-Boot](https://source.denx.de/u-boot/u-boot) | WoA 的 U-Boot (`woa_prep`) | GPL-2.0+ |
| [deinthoedoka/TB710FU-WOA](https://github.com/deinthoedoka/TB710FU-WOA) PR #2（[hkxgithub](https://github.com/hkxgithub)） | GPU KMD 1.0.17.9 的 `0x119` fence 竞态修复（抢占队列清理、同 node FIFO、通知锁、虚拟提交队列保护）；基线 `1.0.17.8` 与 `tb710batt` 1.0.0.17（GLINK/S4 重同步与电量修复）来自 PR #1（[Minanol](https://github.com/Minanol)）；1.0.0.18 的 0xD1 锁内访问修复为本仓库本地补丁（未上游提交） | 见上游仓库许可（MIT） |
| [SharkyWoA/QcomIris](https://github.com/SharkyWoA/QcomIris)、[SM8550Kit](https://github.com/SharkyWoA/SM8550Kit) | Iris VPU/MFT 基线（`4e40ea7c817b`）、SM8550 公共头文件与构建工具；本次据此编译 SM8650 `QcomIris.sys` 2.6.4.0 与 ARM64X/x86 MFT | AGPL-3.0 / 见上游 |
| [SharkyWoA/Adreno740-D3D11-DXVK](https://github.com/SharkyWoA/Adreno740-D3D11-DXVK)、[SharkyWoA-sheng](https://github.com/SharkyWoA/SharkyWoA-sheng) | D3D11 UMD（本次使用 v1.8.1 发布包，重新签名后替换） | AGPL-3.0 / 见上游 |
| [SpendyYT/linux-firmware-tb710fu](https://github.com/SpendyYT/linux-firmware-tb710fu) | TB710FU 的 VPU 3.3 固件 `qcom/sm8650/xiaoxin/gt/vpu33_4v.mbn`（本次实测使用，SHA256 `8e15610b…`） | 见上游 |
| SharkyWoA、Mesa 等 | TB710FU-WOA 的 GPU/音频等驱动基线 | 见 TB710FU-WOA 的 CREDITS |

## 本仓库新增部分

- 免解锁启动链的实测整理：换 CN279 ABL + 完整描述符 testkey vbmeta + boot 重签 + GPT 槽位修复。
- `woa_unlockfree.py`、`sparse_tool.py`、本 README / CREDITS。
- README 新增的实测记录：GPU 视频硬解（Adreno 750 1.0.17.9 + D3D11 UMD v1.8.1 + QcomIris 2.6.4.0 + MFT + vpu33_4v.mbn）、手写笔（tb710touch 1.0.0.6），以及睡眠唤醒后没声音/电量不更新 + 电池回调 0xD1 → `tb710batt` 1.0.0.18（上游 1.0.0.17 + 本地 TbBattQueryStatus/TbBattSetStatusNotify 修复）。相关驱动为本地按源码编译和测试签名，未随本仓库分发。
- 本仓库新增的文档与脚本采用 **MIT License**（见 [LICENSE](LICENSE)，Copyright (c) 2026 ZHUYAOXI）。
- 第三方文件保留各自许可：`avbtool.py`（AOSP，文件头为 MIT 式许可文本）、`testkey_rsa4096`（AOSP 公开测试密钥）。
- 上游项目各自许可：TB710FU-WOA 为 MIT；ArmadaOS-Freedom / tb710fu-hyperos 为 GPL-2.0（本仓库仅借鉴其思路 / 使用其工具包，未复制其源码）。
- **转载/引用请保留以上致谢与来源链接**；如果使用本仓库内容，请同时遵守上述外部项目的授权条款。

## 说明

- 本仓库 **不包含** 17 GB 的 WoA 镜像（GitHub 不适合）；镜像由作者分享在夸克网盘：
  https://pan.quark.cn/s/715d679cdd2e
- 也不包含完整 HyperOS flashkit 工具包；请从 `lich-wang/tb710fu-hyperos` Releases 下载
  `TB710FU-flashkit-v0.0.7-windows-x64.zip`。
- 本项目与联想（Lenovo）无关，未得到联想官方支持或认可。
