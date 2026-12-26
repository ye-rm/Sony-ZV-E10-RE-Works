# Sony ZV-E10 逆向项目索引

[English](README.md) | 简体中文

**更新日期**：2026-12-26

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
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin) | **已初步实测** | [ye-rm](https://github.com/ye-rm) 已实机测试，确认可在相机上正常运行。 |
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

以下两表分别按上游默认分支的最近提交时间（UTC）倒序排列。项目名下的日期也计入文档和其他机型的更新。

| 项目 | 功能与适用范围 | 验证状态与限制 | 许可证与备注 |
| --- | --- | --- | --- |
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin)<br>2026-12-25<br>固件 2.02 / 2.03<br>v1.1.3 | • 触控主菜单/Fn 菜单（含翻转屏）及回放滑动、双击放大、拖动<br>• 左滑滤镜抽屉（内置胶片滤镜、9 项微调、SD 卡 `.zplook` 热导入）与长按 `Fn` 二维调色盘<br>• 人像姿势线稿引导（`.zppose`、纯净取景叠加、自动旋屏、W/T 拨杆切换）<br>• 独立屏幕校色、12 种画幅遮罩与三分构图线、回放合焦框、Log/HLG 监看还原与仅监看伪色曝光辅助<br>• 4.9K 超采（4K 150M / 1080p 8/10-bit 4:2:2）、3:2 OpenGate 全片门录制，以及 USB RAW 外录（HD 与 3:2 `cRAW` / 无压真 12-bit `RAW`，30fps，配套 Windows 端 `ZVP-Tool.exe` 同步与 CinemaDNG/WAV 解包）<br>• 安全快门、录像自动锁定 AWB/AE（`AWB-L`）、双重曝光、对焦/胶片包围、虚拟模式拨盘、跳过 S&Q、录像元数据 Sidecar 与温度浮窗<br>• 无线文件共享（HTTP 扫码相册含 SD 卡浏览、FTP 边拍边推、5 GHz AP/STA）、自定义 WAV 快门音、变焦拨杆 25 项自定义、按需 5 GHz Wi-Fi 与 7 语言 Full/Lite 版本 | 作者称已在 2.02/2.03 实机测试核心功能。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 已在实机测试可正常运行。<br>当前 `10-bit` 录像为 10-bit 容器存 8-bit 内容；全宽 1080p 仅 8 位 4:2:0 可机内回放，4:2:2 需导出观看。USB RAW 外录禁用 SD 卡写入（`SSD`/`4.9K 30` 暂未开放）。5 GHz 采用中国大陆配置。上游文档限定本地编译仅限开发者。 | 仓库标注 [GPL-3.0](https://github.com/nolan2628/ZVE10-Plugin/blob/main/LICENSE)。包含 [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool)（无开源许可）等子模块、源自 GPL-3.0 上游的示例 WAV 及预编译 `.so`，各组件许可待核对。 |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT)<br>2026-12-25<br>固件 2.02 / 2.03<br>v0.6.5 | • 原厂第 7 标签集成（简中/繁中/英文），触控主菜单、弹窗、Fn 菜单与照片回放左右滑动<br>• 硬件四管道实时滤镜预览与 JPEG 直出，支持 7 项微调、11 套内置包（112 款）、SD 卡导入、PC 训练工具、可选 LUT 写入 EXIF 与回放直方图短码徽章<br>• 6 档独立屏幕校色（内置 4 套预设），不影响照片与视频<br>• 2400 万像素硬件双重曝光，支持取景实时叠影、7 种原厂混合模式、连续叠加与 `3:2`/`16:9`/`4:3`/`1:1` 全纵横比<br>• 闭环对焦包围（A→B 按张数/步长或当前焦点起拍，自动锁定曝光）<br>• 变焦拨杆 W/T 独立重映射（原厂变焦、仅拍摄禁用而回放保留缩放，或 58 项原厂快捷功能含 AWB 锁定切换） | 作者在 2.02 上测过滤镜预览与 JPEG 直出，在 2.03 实机及 18/18 Unicorn ARM 仿真套件中验证了 v0.6.x 各项功能（对焦包围 V2、触控刷新、OSD 浮窗）。另见 [ye-rm](https://github.com/ye-rm) 的[实测照片](image/CustomLut.jpg)。<br>v0.4.9–v0.6.5 修复删除键（`?`）重启、视频/回放变焦拨杆异常、触控切页与第 7 标签绕回刷新及 OSD 浮窗粘滞屏蔽位。<br>双重曝光需静态拍照 + 纯 JPEG + 单拍。开启图片配置文件（PP）或照片效果时滤镜暂停。安装或停用后需重新装入电池再开机。 | GPL-3.0（见 [LICENSE](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/LICENSE) 与 [licenses/](https://github.com/dino2048/ZV-E10-Custom-LUT/tree/main/licenses)）。默认滤镜参考了第三方色彩数据（见 [looks/README.md](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/looks/README.md)），其授权遵循各自条款。 |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods)<br>2026-12-25<br>固件 2.02 / 2.03<br>v0.3.5 | • 自定义最低快门速度（A/P 档、自动 ISO，支持「我的菜单」断电保留、照相自定义键与全部 12 格 Fn 菜单）<br>• 点测光跟随对焦点、半按快门 AEL、曝光步级与测光基准调整<br>• 原生多帧降噪，高 ISO 下将 4 张照片合成 1 张 JPEG（原厂双栏 ISO 与标准/高降噪子菜单）<br>• 纯内存原厂 AWB 锁定（快门 AWB 锁定及照相自定义键 AWB 锁定保持/切换，屏幕显示 `AWB-L`）<br>• 在原厂菜单切换 2.4 GHz 和 5 GHz Wi-Fi；支持从旧版 5 GHz 补丁迁移 | 作者已在 2.02 和 2.03 上实测曝光和 Wi-Fi，[ye-rm](https://github.com/ye-rm) 也做过初测。<br>多帧降噪仅支持 JPEG，**2.03 已实机测试，2.02 仅离线测试**。<br>安装后需重新装入电池再开机。5 GHz 默认采用中国大陆地区配置。 | [GPL-3.0](https://github.com/dino2048/ZV-E10-Mods/blob/main/LICENSE)。仓库包含预编译 `libzvm_preload.so`，并参考了 ZV-1 最小快门速度解锁研究。启用 5 GHz 前请确认所在地区无线电规定。 |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit)<br>2026-12-24 | 在 macOS 和 Windows 上通过 USB 备份相机分区并读取 BootROM；另提供 BootROM / fastboot 工具与组装排查指南，用于恢复最多 16 个用户分区。<br>**适用固件**：2.02、2.03。 | **作者自测**：2.02/2.03 均有实机记录（含 Windows 下 2.03 USB 服务备份），社区反馈兼容不同容量 eMMC；另有社区反馈（#6）称未修改负载成功救砖 `ILCE-6100`（实验性）。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 已初步测试使用（[参考 Pico 硬件](image/Pico-Hardware.jpg)）。<br>**限制**：Windows 目前仅支持 USB 服务备份；BootROM 读取和 fastboot 恢复仅记录了 macOS 流程。文档注明 2.03 Jiritsu 拔 USB 后预期出现一次重启，再拔电池 5 秒。 | 仓库标注 MIT。作者注明部分移植代码的上游未声明再分发许可。 |
| [CokeeNetworks/ZVE10-AppFw](https://github.com/CokeeNetworks/ZVE10-AppFw)<br>2026-12-20<br>固件 2.03 | • 使用 ZV-1M2 的 ASTRA 拍摄界面和竖向触控菜单<br>• 拍摄和回放 JPEG 照片，录制视频并添加镜头标记<br>• 最高每秒连拍 11 张<br>• 在新增的 Cokee 菜单中自定义自动 ISO 最低快门速度<br>• 切换 12 种创意外观，支持从 SD 卡载入滤镜包<br>• 调节胶片颗粒强度（5 档）<br>• 校准屏幕颜色，微调屏幕色温<br>• 显示电量百分比，解锁 34 种菜单语言<br>• 自定义快门音和系统提示音<br>• 开启 5 GHz Wi-Fi | 作者已在实机上测试触控菜单、拍照和录像。部分区域点按无响应。<br>**实验项目，仅限开发者。** 需自备 ZV-E10 2.03 和 ZV-1M2 固件。刷写不当可能导致相机无法开机。 | 基于 [ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) 开发，新增 Cokee 菜单，修复连拍崩溃和录像保存问题。[GPL-3.0](https://github.com/CokeeNetworks/ZVE10-AppFw/blob/main/LICENSE)。[第三方组件](https://github.com/CokeeNetworks/ZVE10-AppFw/blob/main/THIRD_PARTY_NOTICES.md)中的 [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool) 未授予开源许可。 |
| [AlphaPrism-dev/prism-research](https://github.com/AlphaPrism-dev/prism-research)<br>2026-12-17<br>固件 2.02 / 2.03 | • [触控主菜单](https://github.com/AlphaPrism-dev/prism-research/blob/main/tools/native_camera/zve10/README.md)，可滑动翻页<br>• 点选 Fn 菜单全部 12 个选项<br>• A 档自动 ISO 下可将[最低快门速度设为 1/250 秒](https://github.com/AlphaPrism-dev/prism-research/blob/main/mods/iso_min_ss/README.md)<br>• ZV-E10 PC Only RAW 运行时研究、跨平台 QEMU 测试框架与 `dmm.ko`/ILCE-6400 研究映射 | 作者已在实机测试触控和最低快门速度。Mod Loader v2 尚未实机测试。<br>相机重启后触控失效，不支持「我的菜单」。**点按 Fn 菜单中的 ISO 等滑块会导致相机崩溃。** 截至 2026-12-17 的最新提交包含跨机型 `libmpr` 批量分析。 | 原名 `ivica00/bionz-x-research`。MIT。跨机型一代 ZV-E10 映射见 [PLATFORM_MODEL.md](https://github.com/AlphaPrism-dev/prism-research/blob/main/docs/PLATFORM_MODEL.md)。 |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock)<br>2026-12-12 | 修改 `/usr` 和 Backup 设置，让用户在原厂菜单中选择 5 GHz 热点频段。附还原工具。上游推荐新用户和旧版迁移用户使用 [ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods)。<br>**适用固件**：2.02、2.03。 | **作者自测**：2.02/2.03 实机可用（基于中国大陆配置测通连接）。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 在 Windows 上用 2.03 实机（中国大陆配置）测通频段菜单与 5 GHz 热点连接（[测试记录 #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4)、[效果图](image/5GHz-Wifi.jpg)）。 | MIT。使用前请参阅项目的地区与频段说明。 |
| [qn06142/zv-e10-re](https://github.com/qn06142/zv-e10-re)<br>2026-12-02 | 在 Sony-PMCA-RE 基础上加入裸机系统 ZVOS，可演示屏幕显示与按键交互。QEMU 可启动原厂内核并显示适配菜单。采集 Bayer RAW 并通过 USB 输出仍是研究目标。<br>**适用固件**：2.02、2.03。 | **作者自测**：裸机 `ZVOS` 和 USB 彩条测试已在实机跑通；QEMU 可启动原厂内核并显示适配菜单。<br>**限制**：Bayer RAW 采集会超时，实拍/1080p USB 视频未验证，QEMU 传感器与实时取景仿真不完整。 | MIT（见 [CREDITS.md](https://github.com/qn06142/zv-e10-re/blob/master/CREDITS.md)）。新增内容及第三方材料的授权待进一步核对。 |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public)<br>2026-11-26 | 通过[运行时适配层](https://raw.githubusercontent.com/nolan2628/ZVE10-Astra-Public/main/src/appFwBoot_g4host.c)移植 ZV-1M2 的 ASTRA 拍摄界面和竖向菜单。提供基于 QEMU 的网页触控演示及 fastboot 刷写和恢复工具。<br>**固件基线**：ZV-E10 2.03。 | **作者自测**：实机可显示新版拍摄界面和竖向菜单，触控交互目前在 QEMU 中演示。<br>**限制**：仅面向开发者，当前尚不稳定且不能稳定复现，实机仍有启动/崩溃问题，不建议没有固件恢复手段（如树莓派 Pico）的人尝试；需自备固件；FL/VV 创意外观尚未打通，自定义 LUT 需另寻方案。<br>**用户反馈**：有一名用户在小红书称相机固件已损坏，已返厂维修。 | 仓库标注 [GPL-3.0](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/LICENSE)（2026-11-26 由 MIT 切换）。内置第三方组件见 [THIRD_PARTY_NOTICES.md](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/THIRD_PARTY_NOTICES.md)（其中 `Sony-ZVE-10-Camtool` 无开源许可）。 |
| [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu)<br>2026-11-16 | 在 QEMU 中启动相机固件，测试移植的新菜单。另提供 BootROM 和 fastboot 工具，用于读取和恢复实机 eMMC 数据。 | **作者自测**：BootROM/fastboot 救砖已实机跑通；新菜单移植可在 QEMU 中运行。<br>**限制**：新菜单尚未实机验证；QEMU 显示管线未完成。 | PolyForm Noncommercial 1.0.0（见 [LICENSE](https://github.com/cokeenet/zve10-qemu/blob/main/LICENSE) 与 [NOTICE](https://github.com/cokeenet/zve10-qemu/blob/main/NOTICE.md)）。各组件许可待核对。 |
| [Mrliujunwen/zve10-shutter-sound-tool](https://github.com/Mrliujunwen/zve10-shutter-sound-tool)<br>2026-11-07 | 在 Windows 上试听 WAV/BIN 音效，替换两份电子快门音或单独调整音量（0–7）。相机须已安装对应的快门音补丁，工具本身不安装补丁。<br>**适用固件**：仅限项目指定的 2.02 补丁固件。 | **限制**：作者说明重构后的协议层尚未在实机复测。 | 原创代码与合成示例采用 MIT（见 [LICENSE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/LICENSE) 与 [NOTICE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/licenses/NOTICE.md)）；不含 Sony 资源及可选第三方音频的再分发许可。 |

## 软件兼容性补丁

| 项目 | 内容与适用范围 | 验证状态与限制 | 许可证与备注 |
| --- | --- | --- | --- |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher)<br>2026-09-17 | 在本地修补原版应用，支持通过 USB 或 Wi-Fi 实时取景、调曝光、拍照、录像和自动复制照片。浏览存储卡和导入文件需使用 Wi-Fi「智能手机连接」模式。<br>**适用版本**：Android 版 Creators' App 3.5.0。 | **作者自测**：Android 16、固件 2.03。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 实测补丁及 PR [#1](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/1)、[#2](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/2) 可用，PR #2 基本功能在手机上正常（[效果图](image/Creator%E2%80%98s%20App.jpg)）。 | MIT。依赖项与补丁内容的授权待核对。 |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher)<br>2026-09-16 | 在本地修补原版应用，通过 USB 或 Wi-Fi 监看拍照和视频模式的实时画面，可远程调整曝光和白平衡，并在视频模式下开始或停止录像。<br>**适用版本**：Android 版 Monitor & Control 3.0.1。 | **作者自测**：Android 16、固件 2.03 已测 USB 和 Wi-Fi。不支持拍照、切换 AF/MF 或触控对焦。<br>**初步实测**：[ye-rm](https://github.com/ye-rm) 实测补丁可用。 | MIT。依赖项与补丁内容的授权待核对。 |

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
