# Sony ZV-E10 Reverse Engineering Index

English | [简体中文](README.zh-CN.md)

**Last updated:** 2026-12-12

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

Both tables list projects by latest commit on the upstream default branch (UTC), newest first. Dates under project names include documentation changes and work on other models.

| Project | Summary & target | Validation & limitations | License & notes |
| --- | --- | --- | --- |
| [ivica00/bionz-x-research](https://github.com/ivica00/bionz-x-research)<br>2026-12-11 | Adds tap and swipe navigation to the main menu and touch selection to all 12 Fn tiles via a temporary [RAM mod](https://github.com/ivica00/bionz-x-research/blob/main/tools/native_camera/zve10/README.md). Also maps ZV-E10 firmware and replays menus in QEMU.<br>**FW (touch mod):** 2.02, 2.03. | **Author:** Main-menu & 12-tile Fn touch work on 2.02/2.03 via RAM injection (resets on reboot).<br>**Limits:** Mod Loader untested; Fn slider dialogs (e.g., ISO) crash; no My Menu (tab 6). | MIT. Cross-model ZV-E10 mapping: [PLATFORM_MODEL.md](https://github.com/ivica00/bionz-x-research/blob/main/docs/PLATFORM_MODEL.md). |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods)<br>2026-12-10 | Restores two exposure pages with Auto ISO minimum shutter speed (A/P modes) and spot metering linked to the focus point. v0.2.2 keeps the shutter shortcut in My Menu after power loss. The in-memory 5 GHz switch works independently and supports migration from the legacy patch.<br>**FW:** 2.02, 2.03. | **Author:** Hardware-verified on 2.02 (`terminal`) & 2.03 (`jiritsu`): Min. SS menu/A-mode control, legacy 5 GHz restore, in-memory 5 GHz hotspot, Custom LUT v0.3.3 coexistence.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) tested on hardware and confirmed running on camera.<br>**Limits:** Battery-pull cold boot needed to take effect (WBI warm boot may skip preload); legacy 5 GHz migration temporarily remounts `/usr` writable and needs original Backup values + legacy `tools/restore.arm`; default 5 GHz profile (`2 / 22`) is CN-tested. | [GPL-3.0](https://github.com/dino2048/ZV-E10-Mods/blob/main/LICENSE). Includes prebuilt `libzvm_preload.so`; references ZV-1 Min. SS research. Check regional/radio rules before enabling 5 GHz. |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT)<br>2026-12-09 | Applies looks to live view and JPEGs from a custom menu or assigned key. v0.3.4 imports packs from SD and remembers each pack’s look and adjustments. Includes 18 default looks and a desktop converter for `.cube`, `.dcp` and 16-bit TIFF.<br>**FW:** 2.02, 2.03. | **Author:** Works on 2.02 (live view/JPEG); 2.03 installation, file readback and menu activation confirmed.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) ([photo](image/CustomLut.jpg)).<br>**Limits:** Battery-pull cold boot to toggle; fitted approximation (not native `.cube`); no Fn shortcuts; video/AF/burst untested; suspended during Picture Profile or Picture Effect. | GPL-3.0 ([LICENSE](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/LICENSE), [licenses/](https://github.com/dino2048/ZV-E10-Custom-LUT/tree/main/licenses)). Default looks reference third-party profiles ([looks/README.en.md](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/looks/README.en.md)) under their own terms. |
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin)<br>2026-12-07 | Adds touch controls for menus, Fn and playback, 78 looks, LCD calibration, custom shutter sounds, zoom lever shortcuts and 5 GHz Wi-Fi. Video options include 4.9K oversampling, full-width 1080p and 3:2 Open Gate.<br>**Target:** Original ZV-E10, firmware unspecified on the project homepage. | **Author:** Core features tested on hardware.<br>**Limits:** In-camera playback of full-width binned 1080p requires 8-bit 4:2:0. Export 4:2:2 footage for playback. 5 GHz targets mainland China. | Marked [GPL-3.0](https://github.com/nolan2628/ZVE10-Plugin/blob/main/LICENSE). Bundles unlicensed [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool), GPL-3.0 sample WAVs & prebuilt `.so`; needs review. |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock)<br>2026-12-07 | Enables 5 GHz hotspot selection in the native Wi-Fi menu by modifying `/usr` and Backup settings. Includes a restore tool. Upstream recommends [ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) for new installs and migration.<br>**FW:** 2.02, 2.03. | **Author:** Works on 2.02/2.03 (mainland China config).<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) on Win + 2.03 (CN config): menu opened, 5 GHz hotspot connected ([Report #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4), [photo](image/5GHz-Wifi.jpg)). | MIT. Check regional/band guidance before use. |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit)<br>2026-12-07 | Backs up camera partitions over USB on macOS and Windows. Also reads BootROM and restores up to 16 user partitions via fastboot.<br>**FW:** 2.02, 2.03. | **Author:** Tested on 2.02/2.03 (incl. Win 2.03 USB backup); multiple eMMC sizes confirmed.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) ([Pico ref](image/Pico-Hardware.jpg)).<br>**Limits:** Windows: USB backup only; BootROM/fastboot docs are macOS-only. | Marked MIT. Some ported upstream code lacks a redistribution license. |
| [qn06142/zv-e10-re](https://github.com/qn06142/zv-e10-re)<br>2026-12-02 | Extends Sony-PMCA-RE with a bare-metal ZVOS display and button demo. QEMU boots the stock kernel and shows an adapted menu. Native Bayer RAW capture over USB remains a research goal.<br>**FW:** 2.02, 2.03. | **Author:** Bare-metal `ZVOS` & USB color-bar run on hardware; QEMU boots stock kernel + adapted menu.<br>**Limits:** Bayer RAW times out; live/1080p USB unverified; QEMU sensor/live-view incomplete. | MIT ([CREDITS.md](https://github.com/qn06142/zv-e10-re/blob/master/CREDITS.md)). Additions & third-party licensing need review. |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public)<br>2026-11-26 | Ports the ZV-1M2 ASTRA shooting screen and vertical menu to the ZV-E10 using a [runtime shim](https://raw.githubusercontent.com/nolan2628/ZVE10-Astra-Public/main/src/appFwBoot_g4host.c). Includes a browser-based QEMU touch demo and fastboot flashing and recovery tools.<br>**Baseline:** 2.03. | **Author:** New UI & vertical menu on hardware; touch shown in QEMU.<br>**Limits:** Dev-only, unstable (boot/crash issues; Pico recovery needed); user-supplied FW; FL/VV incomplete; LUTs need external tool.<br>**User report:** Xiaohongshu user reported damaged firmware requiring factory repair. | Marked [GPL-3.0](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/LICENSE) (was MIT until 2026-11-26). Bundled items in [THIRD_PARTY_NOTICES.md](https://github.com/nolan2628/ZVE10-Astra-Public/blob/main/THIRD_PARTY_NOTICES.md) (incl. unlicensed `Sony-ZVE-10-Camtool`). |
| [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu)<br>2026-11-16 | Boots camera firmware in QEMU to test a new menu. Separate BootROM and fastboot tools read and restore eMMC data on physical cameras. | **Author:** BootROM/fastboot eMMC recovery works on hardware; new-menu port runs in QEMU.<br>**Limits:** New menu untested on hardware; QEMU display pipeline unfinished. | PolyForm Noncommercial 1.0.0 ([LICENSE](https://github.com/cokeenet/zve10-qemu/blob/main/LICENSE), [NOTICE](https://github.com/cokeenet/zve10-qemu/blob/main/NOTICE.md)). Components need review. |
| [Mrliujunwen/zve10-shutter-sound-tool](https://github.com/Mrliujunwen/zve10-shutter-sound-tool)<br>2026-11-07 | Previews WAV/BIN sounds on Windows, replaces two electronic shutter sounds and saves volume (0–7). Requires an existing sound patch and cannot install it.<br>**FW:** 2.02 (project-specified patched FW only). | **Limits:** Refactored protocol layer not yet retested on hardware (per author). | MIT for original code & synthetic demo ([LICENSE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/LICENSE), [NOTICE](https://github.com/Mrliujunwen/zve10-shutter-sound-tool/blob/main/licenses/NOTICE.md)); excludes Sony/third-party audio. |

## Software compatibility patches

| Project | Summary & target | Validation & limitations | License & notes |
| --- | --- | --- | --- |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher)<br>2026-09-17 | Locally patches the original app for live view, exposure control, photo and movie capture and automatic photo copying over USB or Wi-Fi. Browsing the card and importing files require Wi-Fi Smartphone Connect.<br>**Target:** Creators' App 3.5.0 (Android). | **Author:** Android 16, firmware 2.03.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) tested patch & PRs [#1](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/1)/[#2](https://github.com/peiyuanix/zv-e10-creators-app-patcher/pull/2) as working; PR #2 basic features worked on phone ([screenshot](image/Creator%E2%80%98s%20App.jpg)). | MIT. Dependencies & patch content need license review. |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher)<br>2026-09-16 | Locally patches the original app for USB or Wi-Fi monitoring in photo and movie modes. Adjust exposure and white balance remotely and start or stop recording in movie mode.<br>**Target:** Monitor & Control 3.0.1 (Android). | **Author:** USB and Wi-Fi tested on Android 16, firmware 2.03. No photo capture, AF/MF switching or touch focus.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) tested patch as working. | MIT. Dependencies & patch content need license review. |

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
