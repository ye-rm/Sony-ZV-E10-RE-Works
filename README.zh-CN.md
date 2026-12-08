# Sony ZV-E10 逆向项目索引

[English](README.md) | 简体中文

**更新日期**：2026-12-08

本仓库收录针对 **Sony ZV-E10 一代（ILCE-ZV-E10）** 的公开逆向研究、工具与兼容性补丁。ZV-E10 II 属于不同机型，仅当项目明确覆盖一代时才会收录。本仓库仅提供外部项目索引，不分发任何固件或第三方代码，亦与 Sony 无关。

> [!WARNING]
> - **固件损坏与保修风险**：本仓库中部分项目尚不稳定、未经充分验证或无法稳定复现，刷写相关固件或修改**可能导致相机固件损坏并失去保修**。
> - **无恢复硬件切勿尝试不稳定项目**：在未备妥进入 fastboot 恢复所需的硬件前，**切勿尝试不稳定或未经验证的项目**（详见下方「[固件损坏后的恢复方法](#固件损坏后的恢复方法)」）。
> - **非开发者切勿修改代码后刷写**：即使部分项目已经过社区测试，也**极不建议非开发者自行修改项目代码并刷写修改后的项目**。

## 固件损坏后的恢复方法

若因刷写或修改导致相机固件损坏（如无法正常开机），在部分情况下可以通过专用硬件触发进入 **fastboot 模式** 尝试恢复固件：

- **恢复工具**：可参考 [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit)（以及 [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu)）提供的 BootROM / fastboot 恢复方案。
- **一般所需硬件**：树莓派 Pico（RP2040）、面包板、Type-C 公座 24-pin 测试板、杜邦线（公对母，10 根足够）、470 Ω 电阻两个、5.1 kΩ 电阻一个（[参考硬件实物图](image/Pico-Hardware.jpg)）。
- **采购与组装指南**：所需购买的硬件清单及详细组装方法，请参阅 [fastboot 恢复硬件采购与组装指南](https://github.com/dino2048/zv-e10-toolkit/blob/main/fastboot/docs/beginner-assembly.zh-CN.md)。
- **恢复操作说明**：具体的接线核对、进入 fastboot 及分区恢复步骤请务必以对应项目仓库的文档为准，并在条件允许时提前备份原厂分区。硬件恢复不保证在所有损坏场景下均有效，必要时仍需联系官方售后维修。

## 初步审查状态（2026-11-29）

下列收录项目目前均为候选项，尚未完成完整的许可证合规审计。除特别注明外，功能与验证状态均来自项目作者说明。下表列出已初步实测及已知尚不稳定的项目，其余收录项目归入「其他」。欢迎在正式收录前参与审查与反馈。

| 项目 | 测试与稳定性状态 | 说明 |
| --- | --- | --- |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 在 Windows 上以 2.03 实机（中国大陆配置）初步实测通过（[测试记录 #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4)）。 |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 已实机测试，确认可在相机上正常运行。 |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 已初步测试使用。 |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 已初步测试使用。 |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 初步实测补丁及 PR [#1](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/1)、[#2](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/2) 可用。 |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 初步实测补丁可用。 |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | **⚠️ 尚不稳定** | 维护者未实测，尚不能稳定复现；有一名用户在小红书称相机固件已损坏，已返厂维修。 |
| 其他 | 未实测 | 其余收录项目维护者暂未实测，功能与验证状态均以项目作者说明为准（详见下文各表）。 |

## 收录范围与审查标准

**收录内容：**
- 相机固件与软件的逆向研究及修改，包括相关研究文档、备份与恢复工具。
- 面向原本不支持一代 ZV-E10 的软件所做的兼容性补丁。

**审查标准：**
- 项目须公开实质性的源码、文档或工具，并包含自身原创工作。
- 不收录空仓库、伪开源项目以及无实质改动的 fork。
- 审查重点在于实际技术内容与一代机型的相关性；许可证信息仅供参考，公开源码并不等同于授予再分发许可。

详细审查要求见 [CONTRIBUTING.md](CONTRIBUTING.md)。欢迎通过 issue 或 pull request 推荐项目、修正信息或报告失效链接。

## 相机固件与软件的逆向修改

| 项目 | 内容与适用范围 | 验证状态与限制 | 许可证与备注 |
| --- | --- | --- | --- |
| [qn06142/zv-e10-re](https://github.com/qn06142/zv-e10-re) | 基于 Sony-PMCA-RE 的 fork，涵盖 ZV-E10 服务模式、固件、资源格式与 Bayer RAW 研究、裸机 `ZVOS` 运行时及独立 QEMU 11.1.2（`-M zve10`）仿真器（`docs/`、`research/`、`emulator/`、`retool/`）。<br>**适用固件**：2.02、2.03。 | **作者自测**：裸机 `ZVOS` 和 USB 彩条测试已在实机跑通；QEMU 可启动原厂内核并显示适配菜单。<br>**限制**：2026-11-24 起暂停更新；Bayer RAW 采集会超时，实拍/1080p USB 视频未验证，QEMU 传感器与实时取景仿真不完整。 | MIT（见 [CREDITS.md](https://github.com/qn06142/zv-e10-re/blob/master/CREDITS.md)）。新增内容及第三方材料的授权待进一步核对。 |
| [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu) | QEMU 启动补丁、研究笔记与 BootROM/fastboot 硬件恢复工具。 | **作者自测**：BootROM/fastboot 救砖已实机跑通；新菜单移植可在 QEMU 中运行。<br>**限制**：新菜单尚未实机验证；QEMU 显示管线未完成。 | PolyForm Noncommercial 1.0.0（见 [LICENSE](https://github.com/cokeenet/zve10-qemu/blob/main/LICENSE) 与 [NOTICE](https://github.com/cokeenet/zve10-qemu/blob/main/NOTICE.md)）。各组件许可待核对。 |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) | 解锁一代相机原生 5 GHz Wi-Fi 菜单的旧版方案（修改 `/usr` 与 Backup）、技术笔记与还原工具（`tools/restore.arm`）。上游现推荐新用户使用纯内存版 [ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods)（已安装旧版也可通过其迁移）。<br>**适用固件**：2.02、2.03。 | **作者自测**：2.02/2.03 实机可用（基于中国大陆配置测通连接）。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 在 Windows 上用 2.03 实机（中国大陆配置）测通频段菜单与 5 GHz 热点连接（[测试记录 #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4)、[效果图](image/5GHz-Wifi.jpg)）。 | MIT。使用前请参阅项目的地区与频段说明。 |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) | 通过 `/etc/ld.so.preload` 运行的纯内存原厂功能解锁插件（常规安装、运行与卸载零修改 `/usr` 和 Backup 属性），内置可独立开关的 **ISO AUTO 最小快门速度**（安全快门）与纯内存 **5 GHz Wi-Fi** 解锁模块；可与 [ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) 无缝共存，并支持通过 `detect` 与 `restore-legacy-5g` 从 [ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) 安全迁移。<br>**适用固件**：2.02、2.03。 | **作者自测**：2.02（`terminal`）与 2.03（`jiritsu`）实机全功能验证，涵盖最小快门速度菜单与 A 档控快门、旧版 5 GHz 还原、纯内存 5 GHz 热点及与 Custom LUT v0.3.3 共存。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 已在相机上实测可正常运行。<br>**限制**：安装后需拔电池冷启动（WBI 暖启动可能跳过 preload）；从旧版 5 GHz 迁移时会临时将 `/usr` 重挂为可写，且需提供原厂 Backup 原值与旧版 `tools/restore.arm`；默认 5 GHz 配置（`2 / 22`）为中国大陆实测配置。 | [GPL-3.0](https://github.com/dino2048/ZV-E10-Mods/blob/main/LICENSE)。仓库包含预编译 `libzvm_preload.so`，并参考了 ZV-1 最小快门速度解锁研究。启用 5 GHz 前请确认所在地区无线电规定。 |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) | USB 服务接口备份（支持 macOS 与 Windows）、BootROM 读取及 fastboot 分区恢复工具。<br>**适用固件**：2.02、2.03。 | **作者自测**：2.02/2.03 均有实机记录（含 Windows 下 2.03 USB 服务备份），社区反馈兼容不同容量 eMMC。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 已初步测试使用（[参考 Pico 硬件](image/Pico-Hardware.jpg)）。<br>**限制**：Windows 目前仅支持 USB 服务备份；BootROM 读取和 fastboot 恢复仅记录了 macOS 流程。 | 仓库标注 MIT。作者注明部分移植代码的上游未声明再分发许可。 |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) | 通过 `/etc/ld.so.preload` 在内存中运行的自定义滤镜/LUT 插件（免刷固件）：新增主菜单第 7 标签「自定义」，以四类硬件色彩参数驱动实时取景与直出 JPEG，内置 18 款默认滤镜、7 项独立微调、SD 卡热导入及电脑端拟合训练工具（支持 `.cube`/`.dcp`/TIFF）。<br>**适用固件**：2.02、2.03。 | **作者自测**：2.02 已实机跑通（取景与直出 JPEG）；2.03 已通过离线二进制核对，尚待实机验证。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 已初步测试使用（[效果图](image/CustomLut.jpg)）。<br>**限制**：安装或停用后需拔电池冷启动；为硬件参数拟合近似，非直接加载 `.cube`；暂无 Fn/自定义键入口；视频、对焦及连拍未测；开启图片配置文件（PP）时会被覆盖。 | MIT（见 [LICENSE](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/LICENSE) 与 [licenses/](https://github.com/dino2048/ZV-E10-Custom-LUT/tree/main/licenses)）。代码采用 MIT；默认滤镜参考了第三方色彩数据（见 [looks/README.md](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/looks/README.md)），其授权遵循各自条款。 |
| [Mrliujunwen/zve10-shutter-sound-tool](https://github.com/Mrliujunwen/zve10-shutter-sound-tool) | Windows 源码工具，用于管理已安装对应电子快门音效补丁的相机音效与音量（工具本身不安装补丁）。<br>**适用固件**：仅限项目指定的 2.02 补丁固件。 | **限制**：作者说明重构后的协议层尚未在实机复测。 | 原创代码与合成示例采用 MIT（见 [LICENSE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/LICENSE) 与 [NOTICE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/licenses/NOTICE.md)）；不含 Sony 资源及可选第三方音频的再分发许可。 |
| [ivica00/bionz-x-research](https://github.com/ivica00/bionz-x-research) | BIONZ X（CXD90045）同平台研究，涵盖 QEMU 与 Unicorn 仿真、一代 ZV-E10 固件映射与可选 QEMU 适配菜单回放，并已合入一代 ZV-E10 纯 RAM 注入的 MTF2 主菜单与 12 格 Fn 触控修改（[ZV-E10 文档](https://github.com/ivica00/bionz-x-research/blob/main/tools/native_camera/zve10/README.md)）。<br>**适用固件（ZV-E10 触控修改）**：2.02、2.03。 | **作者自测**：主菜单和 12 格 Fn 触控已在 2.02/2.03 通过内存注入实机跑通（重启失效）。<br>**限制**：Mod Loader 未在 ZV-E10 上测试；点击 Fn 连续滑块弹窗（如 ISO）会崩溃；暂不支持「我的菜单」（第 6 栏）。 | MIT。跨机型一代 ZV-E10 映射见 [PLATFORM_MODEL.md](https://github.com/ivica00/bionz-x-research/blob/main/docs/PLATFORM_MODEL.md)。 |
| [XiaoQAQ10086/ZV-E10-Firmware-Research](https://github.com/XiaoQAQ10086/ZV-E10-Firmware-Research) | Windows 安装框架，提供写入前检查、备份与回滚功能。<br>**适用固件**：2.02、2.03。 | **作者自测**：在一台 2.03 相机冷启动后恢复了 5 GHz 菜单，快门音实验测通写入与回滚。<br>**限制**：未测试实际 5 GHz 无线连接；替换的快门音未能播放。 | MIT。上游署名及组件许可见 [NOTICE](https://github.com/XiaoQAQ10086/ZV-E10-Firmware-Research/blob/main/NOTICE.md)。 |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | 将 ZV-1M2 的 ASTRA 触控界面实验性移植到一代 ZV-E10，提供[运行时适配层](https://raw.githubusercontent.com/nolan2628/ZVE10-Astra-Public/main/src/appFwBoot_g4host.c)、QEMU 网页触控界面以及构建、fastboot 刷写与恢复工具（截至 2026-11-26 持续更新，加入看门狗保活、分片刷写提速、按键映射/录像修复与跨底包输入单例动态解析）。<br>**固件基线**：ZV-E10 2.03。 | **作者自测**：实机可显示新版拍摄界面和竖向菜单，触控交互目前在 QEMU 中演示。<br>**限制**：仅面向开发者，当前尚不稳定且不能稳定复现，实机仍有启动/崩溃问题，不建议没有固件恢复手段（如树莓派 Pico）的人尝试；需自备固件；FL/VV 创意外观尚未打通，自定义 LUT 需另寻方案。<br>**用户反馈**：有一名用户在小红书称相机固件已损坏，已返厂维修。 | 仓库标注 [GPL-3.0](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/LICENSE)（2026-11-26 由 MIT 切换）。内置第三方组件见 [THIRD_PARTY_NOTICES.md](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/THIRD_PARTY_NOTICES.md)（其中 `Sony-ZVE-10-Camtool` 无开源许可）。 |
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin) | 实验性 `LD_PRELOAD` 运行时插件，基于 LVGL v9.2 提供半透明悬浮菜单（C1 键呼出，支持触控、180° 翻转屏与机身按键/波轮），通过 USB 临时载入 `/tmp` 运行；目前已实现 5 GHz Wi-Fi 解锁、SD 卡自定义 WAV 快门音（含拍摄小悬浮窗）及安全复位模块。<br>**适用范围**：一代 ZV-E10（运行期脚本校验 `libNetService.so` 与 `CautionConfig.so` 原厂字节；README 未明确限定固件版本号）。 | **作者自测**：Beta 版（2026-11-25），已实现的 3 个模块已在实机跑通。<br>**限制**：仅支持电脑 USB 临时载入（无永久安装，Windows 需用 Zadig 装 `libusbK` 驱动）；10 个菜单项有 7 项仍是占位；5 GHz 配置默认面向中国大陆（`CN1/CN2`）。 | 仓库标注 [MIT](https://github.com/nolan2628/ZVE10-Plugin/blob/main/LICENSE)。包含 [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool)（无开源许可）等子模块、源自 GPL-3.0 上游的示例 WAV 及预编译 `.so`，各组件许可待核对。 |

## 软件兼容性补丁

| 项目 | 内容与适用范围 | 验证状态与限制 | 许可证与备注 |
| --- | --- | --- | --- |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher) | 补丁程序与分析文档，使应用支持一代 ZV-E10（作者说明需由用户自行提供原版应用并在本地修补）。<br>**适用版本**：Android 版 Creators' App 3.5.0。 | **初步实测**：[ye-rm](https://github.com/ye-rm) 实测补丁及 PR [#1](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/1)、[#2](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/2) 可用，PR #2 基本功能在手机上正常（[效果图](image/Creator%E2%80%98s%20App.jpg)）。 | MIT。依赖项与补丁内容的授权待核对。 |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher) | 补丁程序与兼容性分析，使应用支持一代 ZV-E10。<br>**适用版本**：Android 版 Monitor & Control 3.0.1。 | **作者自测**：已测 USB 和 Wi-Fi 连接。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 实测补丁可用。 | MIT。依赖项与补丁内容的授权待核对。 |

## 参考硬件与实测效果图

以下图片为 [ye-rm](https://github.com/ye-rm) 初步实测效果图及用于 fastboot 固件恢复的树莓派 Pico 硬件实物参考（接线仅供参考，实际操作请务必以对应项目仓库的接线图和步骤为准）。

| 解锁 5 GHz Wi-Fi 菜单（[dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock)） | 自定义 LUT 滤镜菜单（[dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT)） |
| :---: | :---: |
| <img src="image/5GHz-Wifi.jpg" alt="ZV-E10 解锁 5 GHz Wi-Fi 频段菜单效果图" width="400" /> | <img src="image/CustomLut.jpg" alt="ZV-E10 自定义 LUT 滤镜菜单效果图（ClassicNeg）" width="400" /> |

| 修补后的索尼 Creators' App 连接效果（[peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher)） | 固件恢复 Pico 硬件（参考；[dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit)） |
| :---: | :---: |
| <img src="image/Creator%E2%80%98s%20App.jpg" alt="修补后的索尼 Creators' App 通过 Wi-Fi 连接 ZV-E10 效果图" width="180" /> | <img src="image/Pico-Hardware.jpg" alt="用于 ZV-E10 fastboot 固件恢复的树莓派 Pico 硬件参考图" width="300" /> |

## 无开源许可证的项目

| 项目 | 原因 |
| --- | --- |
| [nolan2628/Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool) | 包含服务模式与备份工具，但其 README 明确声明未授予开源许可，也不允许再分发或复用。 |

## 风险提示

- **设备与保修风险**：本索引收录的项目可能未经独立验证。涉及固件、分区或恢复的操作可能导致数据丢失、相机损坏或无法启动，并可能影响保修。操作前请务必核对各项目的适用固件版本、备份步骤及恢复方案。
- **法律与合规风险**：逆向与修改行为可能涉及法律法规、软件许可条款及无线电管理等方面的合规风险，具体要求因操作内容与所在地区而异，请在操作前自行评估。
