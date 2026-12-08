# Sony ZV-E10 Reverse Engineering Index

English | [简体中文](README.zh-CN.md)

**Last updated:** 2026-12-08

A curated index of public reverse engineering research, tools, and compatibility patches for the **first-generation Sony ZV-E10 (ILCE-ZV-E10)**. The ZV-E10 II is a different model; projects are listed only when they explicitly cover the original ZV-E10. This repository links to external projects only—it does not distribute firmware or third-party code and is not affiliated with Sony.

> [!WARNING]
> - **Firmware damage and warranty risk:** Some projects listed in this repository are unstable, unverified, or cannot yet be reliably reproduced. Flashing them **may damage camera firmware and void your warranty**.
> - **Do not try unstable projects without recovery hardware:** If you do not have the hardware required to enter fastboot recovery, **do not attempt unstable or unverified projects** (see [Firmware recovery](#firmware-recovery) below).
> - **Non-developers should not modify and flash code:** Even for projects that have been tested by the community, it is **strongly discouraged for non-developers to modify project code and flash the modified build**.

## Firmware recovery

If flashing or modification damages camera firmware (e.g., the camera fails to boot), in some cases it can be recovered by using dedicated hardware to enter **fastboot mode**:

- **Recovery tools:** Refer to the BootROM / fastboot recovery tools provided by projects such as [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) (as well as [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu)).
- **Typical hardware required:** A Raspberry Pi Pico (RP2040), a breadboard, a 24-pin USB Type-C male breakout board, male-to-female jumper wires (10 are sufficient), two 470 Ω resistors, and one 5.1 kΩ resistor ([reference hardware photo](image/Pico-Hardware.jpg)).
- **Parts & assembly guide:** For a detailed shopping list and step-by-step assembly instructions, see the [fastboot hardware assembly guide](https://github.com/dino2048/zv-e10-toolkit/blob/main/fastboot/docs/beginner-assembly.md).
- **Recovery procedure:** Always follow the exact wiring diagram, fastboot entry, and partition recovery instructions in the corresponding repository, and back up stock partitions beforehand whenever possible. Hardware recovery is not guaranteed to work in all damage scenarios; factory service may still be required.

## Preliminary review (2026-11-29)

Entries below are candidates and have not undergone a full license compliance audit. Unless noted otherwise, features and validation status are reported by the project authors. The table below highlights projects with preliminary testing or known instability; all other indexed projects are grouped under `Other`. Feedback is welcome before final inclusion.

| Project | Review & test status | Notes |
| --- | --- | --- |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) | **Preliminarily tested** | Preliminarily tested by [ye-rm](https://github.com/ye-rm) on Windows with firmware 2.03 (mainland China config; [Report #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4)). |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) | **Preliminarily tested** | Preliminarily tested on camera by [ye-rm](https://github.com/ye-rm) (confirmed running on hardware). |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) | **Preliminarily tested** | Preliminarily tested and used by [ye-rm](https://github.com/ye-rm). |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) | **Preliminarily tested** | Preliminarily tested and used by [ye-rm](https://github.com/ye-rm). |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher) | **Preliminarily tested** | Preliminarily tested by [ye-rm](https://github.com/ye-rm) (patch and PRs [#1](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/1)/[#2](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/2)). |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher) | **Preliminarily tested** | Preliminarily tested by [ye-rm](https://github.com/ye-rm). |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | **⚠️ Unstable** | Untested by maintainer; cannot yet be reliably reproduced. One user on Xiaohongshu reported damaged camera firmware requiring factory repair. |
| Other | Untested | All other indexed projects have not been tested by the maintainer; status and features are author-reported only (see tables below). |

## Scope and review criteria

**Included:**
- Reverse engineering and modifications of camera firmware and software, including related research, backup, and recovery tools.
- Patches adapting software that did not originally support the first-generation ZV-E10.

**Review criteria:**
- Projects must publicly provide substantial source code, documentation, or tools with original work of their own.
- Empty repositories, pseudo-open-source projects, and forks without substantial changes are excluded.
- Review focuses on technical substance and relevance to the original ZV-E10. License details are provided for reference; public source code does not automatically grant redistribution rights.

See [CONTRIBUTING.md](CONTRIBUTING.md) for review guidance. Contributions are welcome—open an issue or pull request to suggest a project, correct an entry, or report a broken link.

## Camera firmware and software reverse engineering

| Project | Summary & target | Validation & limitations | License & notes |
| --- | --- | --- | --- |
| [qn06142/zv-e10-re](https://github.com/qn06142/zv-e10-re) | Sony-PMCA-RE fork with ZV-E10 service-mode, firmware, resource-format & Bayer RAW research, bare-metal `ZVOS` runtime, and standalone QEMU 11.1.2 (`-M zve10`) emulator (`docs/`, `research/`, `emulator/`, `retool/`).<br>**FW:** 2.02, 2.03. | **Author:** Bare-metal `ZVOS` & USB color-bar run on hardware; QEMU boots stock kernel + adapted menu.<br>**Limits:** On hiatus (2026-11-24); Bayer RAW times out; live/1080p USB unverified; QEMU sensor/live-view incomplete. | MIT ([CREDITS.md](https://github.com/qn06142/zv-e10-re/blob/master/CREDITS.md)). Additions & third-party licensing need review. |
| [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu) | QEMU boot patches, research notes, and BootROM/fastboot hardware recovery tools. | **Author:** BootROM/fastboot eMMC recovery works on hardware; new-menu port runs in QEMU.<br>**Limits:** New menu untested on hardware; QEMU display pipeline unfinished. | PolyForm Noncommercial 1.0.0 ([LICENSE](https://github.com/cokeenet/zve10-qemu/blob/main/LICENSE), [NOTICE](https://github.com/cokeenet/zve10-qemu/blob/main/NOTICE.md)). Components need review. |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) | Legacy `/usr` & Backup patch, technical notes, and restore helper (`tools/restore.arm`) to unlock the native 5 GHz Wi-Fi menu. Upstream now recommends [ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) for new users (existing installs can migrate via it).<br>**FW:** 2.02, 2.03. | **Author:** Works on 2.02/2.03 (mainland China config).<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) on Win + 2.03 (CN config): menu opened, 5 GHz hotspot connected ([Report #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4), [photo](image/5GHz-Wifi.jpg)). | MIT. Check regional/band guidance before use. |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) | In-memory `/etc/ld.so.preload` plugin (zero `/usr` or Backup writes in normal install/use) with toggleable native **ISO AUTO Min. SS** (minimum shutter speed) and in-memory **5 GHz Wi-Fi** unlocks. Coexists with [ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) and supports migrating from [ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) via `detect` and `restore-legacy-5g`.<br>**FW:** 2.02, 2.03. | **Author:** Hardware-verified on 2.02 (`terminal`) & 2.03 (`jiritsu`): Min. SS menu/A-mode control, legacy 5 GHz restore, in-memory 5 GHz hotspot, Custom LUT v0.3.3 coexistence.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) tested on hardware and confirmed running on camera.<br>**Limits:** Battery-pull cold boot needed to take effect (WBI warm boot may skip preload); legacy 5 GHz migration temporarily remounts `/usr` writable and needs original Backup values + legacy `tools/restore.arm`; default 5 GHz profile (`2 / 22`) is CN-tested. | [GPL-3.0](https://github.com/dino2048/ZV-E10-Mods/blob/main/LICENSE). Includes prebuilt `libzvm_preload.so`; references ZV-1 Min. SS research. Check regional/radio rules before enabling 5 GHz. |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) | USB service-interface backup (macOS/Windows), BootROM reading, and fastboot partition recovery tools.<br>**FW:** 2.02, 2.03. | **Author:** Tested on 2.02/2.03 (incl. Win 2.03 USB backup); multiple eMMC sizes confirmed.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) ([Pico ref](image/Pico-Hardware.jpg)).<br>**Limits:** Windows: USB backup only; BootROM/fastboot docs are macOS-only. | Marked MIT. Some ported upstream code lacks a redistribution license. |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) | RAM-only look/LUT plugin via `/etc/ld.so.preload` (no flashing): 7th menu tab (`自定义`), 4-pipeline hardware color controls (3×3 matrix, chroma, 96-pt Gamma, 5×9×9 grid) for live view/JPEG, 18 looks (7 sliders each), SD hot import, and PC `.cube`/`.dcp`/TIFF trainer.<br>**FW:** 2.02, 2.03. | **Author:** Works on 2.02 (live view/JPEG); 2.03 offline-checked only.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) ([photo](image/CustomLut.jpg)).<br>**Limits:** Battery-pull cold boot to toggle; fitted approximation (not native `.cube`); no Fn shortcuts; video/AF/burst untested; overridden by Picture Profile. | MIT ([LICENSE](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/LICENSE), [licenses/](https://github.com/dino2048/ZV-E10-Custom-LUT/tree/main/licenses)). Default looks reference third-party profiles ([looks/README.en.md](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/looks/README.en.md)) under their own terms. |
| [Mrliujunwen/zve10-shutter-sound-tool](https://github.com/Mrliujunwen/zve10-shutter-sound-tool) | Windows source tool to manage sounds/volume on cameras with a specific shutter-sound patch preinstalled (does not install the patch).<br>**FW:** 2.02 (project-specified patched FW only). | **Limits:** Refactored protocol layer not yet retested on hardware (per author). | MIT for original code & synthetic demo ([LICENSE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/LICENSE), [NOTICE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/licenses/NOTICE.md)); excludes Sony/third-party audio. |
| [ivica00/bionz-x-research](https://github.com/ivica00/bionz-x-research) | Shared BIONZ X (`CXD90045`) research: QEMU/Unicorn emulation, ZV-E10 mapping & QEMU menu replay, plus merged RAM-only MTF2 main-menu and 12-tile Fn touch mod ([ZV-E10 docs](https://github.com/ivica00/bionz-x-research/blob/main/tools/native_camera/zve10/README.md)).<br>**FW (touch mod):** 2.02, 2.03. | **Author:** Main-menu & 12-tile Fn touch work on 2.02/2.03 via RAM injection (resets on reboot).<br>**Limits:** Mod Loader untested; Fn slider dialogs (e.g., ISO) crash; no My Menu (tab 6). | MIT. Cross-model ZV-E10 mapping: [PLATFORM_MODEL.md](https://github.com/ivica00/bionz-x-research/blob/main/docs/PLATFORM_MODEL.md). |
| [XiaoQAQ10086/ZV-E10-Firmware-Research](https://github.com/XiaoQAQ10086/ZV-E10-Firmware-Research) | Windows installer framework with pre-write checks, backup, and rollback.<br>**FW:** 2.02, 2.03. | **Author:** Restored 5 GHz menu on 2.03 after cold boot; shutter-sound write/rollback worked.<br>**Limits:** 5 GHz Wi-Fi connection untested; replacement shutter audio didn't play. | MIT. Attribution & component licenses: [NOTICE](https://github.com/XiaoQAQ10086/ZV-E10-Firmware-Research/blob/main/NOTICE.md). |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | Experimental ZV-1M2 ASTRA touch UI port with [runtime shim](https://raw.githubusercontent.com/nolan2628/ZVE10-Astra-Public/main/src/appFwBoot_g4host.c), QEMU Web touch UI, and build/fastboot flash & recovery tools (2026-11-26: watchdog keepalive, sparse flash, key/recording & cross-image input fixes).<br>**Baseline:** 2.03. | **Author:** New UI & vertical menu on hardware; touch shown in QEMU.<br>**Limits:** Dev-only, unstable (boot/crash issues; Pico recovery needed); user-supplied FW; FL/VV incomplete; LUTs need external tool.<br>**User report:** Xiaohongshu user reported damaged firmware requiring factory repair. | Marked [GPL-3.0](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/LICENSE) (was MIT until 2026-11-26). Bundled items in [THIRD_PARTY_NOTICES.md](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/THIRD_PARTY_NOTICES.md) (incl. unlicensed `Sony-ZVE-10-Camtool`). |
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin) | Experimental `LD_PRELOAD` plugin loaded via USB to `/tmp`: LVGL v9.2 overlay menu (C1 toggle, touch/180° flip & button/dial), 5 GHz Wi-Fi unlock, SD-card WAV shutter sounds + mini widget, and reset controls.<br>**Target:** ZV-E10 (checks stock `libNetService.so`/`CautionConfig.so` bytes; FW unpinned). | **Author:** Beta (2026-11-25); 3 modules work on hardware.<br>**Limits:** Temp USB load only (Win needs `libusbK`/Zadig); 7/10 slots placeholder; 5 GHz defaults to `CN1/CN2`. | Marked [MIT](https://github.com/nolan2628/ZVE10-Plugin/blob/main/LICENSE). Bundles unlicensed [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool), GPL-3.0 sample WAVs & prebuilt `.so`; needs review. |

## Software compatibility patches

| Project | Summary & target | Validation & limitations | License & notes |
| --- | --- | --- | --- |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher) | Patcher and analysis enabling the original ZV-E10 (users supply and locally patch the original app).<br>**Target:** Creators' App 3.5.0 (Android). | **Prelim. test:** [ye-rm](https://github.com/ye-rm) tested patch & PRs [#1](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/1)/[#2](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/2) as working; PR #2 basic features worked on phone ([screenshot](image/Creator%E2%80%98s%20App.jpg)). | MIT. Dependencies & patch content need license review. |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher) | Patcher and compatibility analysis enabling the original ZV-E10.<br>**Target:** Monitor & Control 3.0.1 (Android). | **Author:** Tested over USB & Wi-Fi.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) tested patch as working. | MIT. Dependencies & patch content need license review. |

## Reference hardware & test previews

The photos below show preliminary test results by [ye-rm](https://github.com/ye-rm) and a reference Raspberry Pi Pico setup for fastboot firmware recovery (wiring shown for reference only—always follow the exact diagram and steps in the corresponding repository).

| 5 GHz Wi-Fi menu unlocked ([dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock)) | Custom LUT menu ([dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT)) |
| :---: | :---: |
| <img src="image/5GHz-Wifi.jpg" alt="ZV-E10 5 GHz Wi-Fi band menu unlocked" width="400" /> | <img src="image/CustomLut.jpg" alt="ZV-E10 Custom LUT menu showing ClassicNeg" width="400" /> |

| Patched Creators' App over Wi-Fi ([peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher)) | Fastboot recovery Pico hardware (reference; [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit)) |
| :---: | :---: |
| <img src="image/Creator%E2%80%98s%20App.jpg" alt="Patched Sony Creators' App connected to ZV-E10 over Wi-Fi" width="180" /> | <img src="image/Pico-Hardware.jpg" alt="Reference Raspberry Pi Pico hardware setup for ZV-E10 fastboot recovery" width="300" /> |

## Projects without an open-source license

| Project | Reason |
| --- | --- |
| [nolan2628/Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool) | Contains service-mode and backup tools, but its README explicitly grants no open-source license and permits no redistribution or reuse. |

## Risks

- **Hardware and warranty risks:** Listed projects may not have been independently verified. Firmware, partition, and recovery operations can cause data loss, damage the camera, render it unbootable, or affect warranty coverage. Always check each project's supported firmware versions, backup steps, and recovery procedures before use.
- **Legal and compliance risks:** Reverse engineering and modifications may carry legal, licensing, or regulatory risks (including wireless and radio rules) depending on the activity and jurisdiction. Assess applicable requirements before proceeding.
