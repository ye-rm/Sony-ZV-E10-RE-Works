# Sony ZV-E10 Reverse Engineering Index

English | [简体中文](README.zh-CN.md)

**Last updated:** 2026-12-31

A curated index of public reverse engineering research, tools, and compatibility patches for the **first-generation Sony ZV-E10 (ILCE-ZV-E10)**. The ZV-E10 II is a different model; projects are listed only when they explicitly cover the original ZV-E10. This repository links to external projects only—it does not distribute firmware or third-party code and is not affiliated with Sony.

> [!WARNING]
> - **Firmware damage and warranty risk:** Some projects listed in this repository are unstable, unverified, or cannot yet be reliably reproduced. Flashing them **may damage camera firmware and void your warranty**.
> - **Do not try unstable projects without recovery hardware:** If you do not have the hardware required to enter fastboot recovery, **do not attempt unstable or unverified projects** (see [Firmware recovery](#firmware-recovery) below).
> - **Non-developers should not modify and flash code:** Even for projects that have been tested by the community, it is **strongly discouraged for non-developers to modify project code and flash the modified build**.

## Firmware recovery

If flashing or modification damages camera firmware (e.g., the camera fails to boot), in some cases it can be recovered by using dedicated hardware to enter **fastboot mode**:

- **Recovery tools:** Refer to the BootROM / fastboot recovery tools provided by projects such as [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) (as well as [cokeenet/zve10-qemu](https://github.com/cokeenet/zve10-qemu)).
- **Typical hardware required:** A Raspberry Pi Pico (RP2040), a breadboard, a 24-pin USB Type-C male breakout board, male-to-female, male to male jumper wires (10 are sufficient), two 470 Ω resistors, and one 5.1 kΩ resistor ([reference hardware photo](image/Pico-Hardware.jpg)).
- **Parts & assembly guide:** For a detailed shopping list and step-by-step assembly instructions, see the [fastboot hardware assembly guide](https://github.com/dino2048/zv-e10-toolkit/blob/main/fastboot/docs/beginner-assembly.md).
- **Recovery procedure:** Always follow the exact wiring diagram, fastboot entry, and partition recovery instructions in the corresponding repository, and back up stock partitions beforehand whenever possible. Hardware recovery is not guaranteed to work in all damage scenarios; factory service may still be required.

## Hardware testing (2026-12-31)

Hardware testing only indicates that the maintainer was able to install the project on the camera and that it works normally after booting. If you encounter bugs or have suggestions, please open an issue in the corresponding project's repository. The maintainer's camera is on firmware version **2.03**, and all tests were conducted on this version.

| Project | Test status |
| --- | --- |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock) | ✅ |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) | ✅ |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) | ✅ |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT) | ✅ |
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin) | ✅ |
| [peiyuanix/zv-e10-creators-app-patcher](https://github.com/peiyuanix/zv-e10-creators-app-patcher) | ✅ |
| [peiyuanix/zv-e10-monitor-control-patcher](https://github.com/peiyuanix/zv-e10-monitor-control-patcher) | ✅ |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | ⚠️ Unstable |
| Other | Untested |

## Installing with an AI Agent

If you are not familiar with command-line tools, you can use an AI Agent (such as Codex, Antigravity, Claude Code, or DeepSeek Harness) to assist with reading the repository instructions and running the official installation steps.

**Reference prompt:**

```text
Please help me install <project repository URL> on my Sony ZV-E10 (ILCE-ZV-E10).
My camera firmware version is <e.g., 2.03>, and my computer OS is <e.g., Windows 11 / macOS>.

Requirements:
1. Carefully read the project's README and official installation/recovery documentation first.
2. Confirm that my firmware version and OS are supported, and list any prerequisites, backup steps, and risks before starting.
3. Follow the project's official instructions and use its official release/tools as-is. Do NOT modify the project's source code.
4. Execute one step at a time and ask for my confirmation before any step that writes to, flashes, or modifies the camera.
5. Do not perform unnecessary operations, and help me verify the result after installation.
```

**Precautions during installation:**
- **Keep the connection stable:** Use a reliable USB data cable and a stable port; do not unplug or bump the cable while installing.
- **Do not lose power:** Ensure the camera battery is sufficiently charged (and the computer will not sleep or shut down). Never power off the camera mid-installation.
- **Do not close the Agent app:** Wait until the AI Agent confirms the current step or installation has finished before closing the application or terminal.
- **Do not modify project code:** Do not impulsively ask the AI to rewrite, tweak, or "improve" project code on the fly and flash a custom build. Use only the official upstream workflow and releases.
- **Check firmware version & back up first:** Double-check that your camera firmware matches the project's supported version, and back up stock partitions beforehand whenever possible.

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

| Project | Features & scope | Validation & limitations | License & notes |
| --- | --- | --- | --- |
| [nolan2628/ZVE10-Plugin](https://github.com/nolan2628/ZVE10-Plugin)<br>2026-12-25<br>Firmware 2.02 / 2.03<br>v1.1.3 | • Touch controls for main/Fn menus (incl. flipped screen) and playback swipe/zoom/pan<br>• Left-edge swipe filter drawer (built-in film looks, 9 adjustments, SD `.zplook` hot import) and `Fn` long-press 2D color palette<br>• Portrait pose line-art guide (`.zppose`, clean view overlay, auto-rotate, W/T switch)<br>• Independent LCD calibration, 12 aspect masks & rule-of-thirds grid, playback focus box, Log/HLG monitor restore, and monitor-only false color<br>• 4.9K oversampling (4K 150M / 1080p 8/10-bit 4:2:2), 3:2 OpenGate full-sensor recording, and USB RAW external recording (HD & 3:2 `cRAW` / uncompressed 12-bit `RAW`, 30 fps) with Windows `ZVP-Tool.exe` for sync and CinemaDNG/WAV unpacking<br>• Safety shutter, recording auto AWB/AE lock (`AWB-L`), double exposure, focus/film bracketing, virtual mode dial, skip S&Q, video metadata sidecar, and temperature overlay<br>• Wireless file sharing (HTTP QR gallery with SD browser, FTP shoot-and-push, 5 GHz AP/STA), custom WAV shutter sounds, zoom lever 25-action remap, on-demand 5 GHz Wi-Fi, and 7-language Full/Lite builds | The author reports testing core features on 2.02/2.03 hardware.<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) tested on hardware and confirmed running on camera.<br>Current `10-bit` video writes 8-bit content in a 10-bit container; full-width 1080p in-camera playback is limited to 8-bit 4:2:0 (export 4:2:2). USB RAW external rec disables SD writes (`SSD`/`4.9K 30` not open). 5 GHz targets mainland China. Local builds are restricted to developers per upstream docs. | Marked [GPL-3.0](https://github.com/nolan2628/ZVE10-Plugin/blob/main/LICENSE). Bundles unlicensed [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool), GPL-3.0 sample WAVs & prebuilt `.so`; needs review. |
| [dino2048/ZV-E10-Custom-LUT](https://github.com/dino2048/ZV-E10-Custom-LUT)<br>2026-12-25<br>Firmware 2.02 / 2.03<br>v0.6.5 | • Native 7th menu tab (`zh-CN`/`zh-TW`/`en`) with touch controls for main menu, pop-ups, Fn menu, and playback swipe<br>• Live 4-pipeline filter preview and in-camera JPEG output with 7 adjustments, 11 built-in packs (112 looks), SD card import, PC training tool, optional LUT EXIF recording, and Histogram playback badge<br>• 6 independent LCD calibration profiles (4 presets) that leave photos and video unchanged<br>• 24MP hardware double exposure with live translucent ghost, 7 native Sony blend modes, continuous mode, and all 4 aspect ratios (`3:2`/`16:9`/`4:3`/`1:1`)<br>• Closed-loop focus bracketing (A→B by count/step or from current focus, auto AEL)<br>• Independent W/T zoom lever remap (stock zoom, disabled in shooting with playback zoom kept, or 58 native shortcuts incl. AWB Lock Toggle) | The author tested LUT preview/JPEG on 2.02 and verified v0.6.x features (focus bracketing V2, touch refresh, OSD HUD) on 2.03 hardware plus 18/18 Unicorn ARM suites. See [ye-rm](https://github.com/ye-rm)’s [test photo](image/CustomLut.jpg).<br>v0.4.9–v0.6.5 fixed Delete (`?`) reboot, movie/playback zoom-lever issues, touch tab/page & Tab 7 wrap refresh, and sticky OSD HUD overlay bit.<br>Double exposure requires Still Photo + JPEG-only + Single Shooting. Filters pause when Picture Profile or Picture Effect is active. Remove and reinsert the battery after installing or disabling. | GPL-3.0 ([LICENSE](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/LICENSE), [licenses/](https://github.com/dino2048/ZV-E10-Custom-LUT/tree/main/licenses)). Default looks reference third-party profiles ([looks/README.en.md](https://github.com/dino2048/ZV-E10-Custom-LUT/blob/main/looks/README.en.md)) under their own terms. |
| [dino2048/ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods)<br>2026-12-25<br>Firmware 2.02 / 2.03<br>v0.3.5 | • Auto ISO minimum shutter speed in A/P mode (persists in My Menu; available in still Custom Keys and all 12 Fn slots)<br>• Spot metering linked to focus point, shutter half-press AEL, exposure steps, and exposure standard adjustment<br>• Native Multi Frame NR combining 4 high-ISO shots into one JPEG (dual-column ISO & Standard/High NR submenu)<br>• In-memory native AWB Lock (Shut. AWB Lock in menu, plus AWB Lock Hold/Toggle in still Custom Keys with `AWB-L` indicator)<br>• Switch between 2.4 and 5 GHz Wi-Fi in the stock menu; migrate from older 5 GHz patch | The project team tested exposure and Wi-Fi on cameras running 2.02 and 2.03. [ye-rm](https://github.com/ye-rm) also ran a preliminary test.<br>Multi Frame NR requires JPEG. **It was tested on camera on 2.03 and only offline on 2.02.**<br>Remove and reinsert the battery after installation. The default 5 GHz settings are for mainland China. | [GPL-3.0](https://github.com/dino2048/ZV-E10-Mods/blob/main/LICENSE). Includes prebuilt `libzvm_preload.so`; references ZV-1 Min. SS research. Check regional/radio rules before enabling 5 GHz. |
| [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit)<br>2026-12-24 | Backs up camera partitions and reads BootROM over USB on macOS and Windows; restores up to 16 user partitions via BootROM/fastboot (with Pico wiring and troubleshooting guides).<br>**FW:** 2.02, 2.03. | **Author:** Tested on 2.02/2.03 (incl. Win 2.03 USB backup); multiple eMMC sizes confirmed; community report (#6) also confirmed unmodified recovery on an `ILCE-6100` (experimental).<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) ([Pico ref](image/Pico-Hardware.jpg)).<br>**Limits:** Windows: USB backup only; BootROM/fastboot docs are macOS-only. Docs note expected one-time reboot on FW 2.03 Jiritsu USB unplug before 5 s battery pull. | Marked MIT. Some ported upstream code lacks a redistribution license. |
| [CokeeNetworks/ZVE10-AppFw](https://github.com/CokeeNetworks/ZVE10-AppFw)<br>2026-12-20<br>Firmware 2.03 | • Use the ZV-1M2 ASTRA shooting screen and vertical touch menus<br>• Save and review JPEGs, record video and add shot marks<br>• Shoot bursts at up to 11 fps<br>• Set the Auto ISO minimum shutter speed in the new Cokee menu<br>• Choose from 12 Creative Looks or load filter packs from an SD card<br>• Adjust film grain across 5 levels<br>• Calibrate the LCD and fine-tune its color temperature<br>• Show battery percentage and unlock 34 menu languages<br>• Customize shutter and system sounds<br>• Enable 5 GHz Wi-Fi | The authors report testing touch menus, photos and video on camera. Some screen areas still miss taps.<br>**Experimental, developers only.** Requires your own ZV-E10 2.03 and ZV-1M2 firmware. Flashing can leave the camera unable to boot. | Extends [ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) with the Cokee menu and fixes for burst shooting and video recording. [GPL-3.0](https://github.com/CokeeNetworks/ZVE10-AppFw/blob/main/LICENSE). [Third-party notices](https://github.com/CokeeNetworks/ZVE10-AppFw/blob/main/THIRD_PARTY_NOTICES.md) list [Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool), which has no open-source license. |
| [AlphaPrism-dev/prism-research](https://github.com/AlphaPrism-dev/prism-research)<br>2026-12-17<br>Firmware 2.02 / 2.03 | • [Tap the main menu](https://github.com/AlphaPrism-dev/prism-research/blob/main/tools/native_camera/zve10/README.md) and swipe between pages<br>• Select all 12 Fn tiles by touch<br>• Set a [minimum shutter speed of 1/250 s](https://github.com/AlphaPrism-dev/prism-research/blob/main/mods/iso_min_ss/README.md) in A mode with Auto ISO<br>• ZV-E10 PC Only RAW runtime research, cross-platform QEMU harness, and `dmm.ko`/ILCE-6400 research maps | The authors tested touch and minimum shutter speed on camera. Mod Loader v2 was tested offline only.<br>Touch stops working after a restart and does not cover My Menu. **Tapping Fn sliders such as ISO crashes the camera.** Latest commits (through 2026-12-17) include cross-model `libmpr` batch analysis. | Formerly `ivica00/bionz-x-research`. MIT. Cross-model ZV-E10 mapping: [PLATFORM_MODEL.md](https://github.com/AlphaPrism-dev/prism-research/blob/main/docs/PLATFORM_MODEL.md). |
| [dino2048/ZV-E10-5GHz-WiFi-Unlock](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock)<br>2026-12-12 | Enables 5 GHz hotspot selection in the native Wi-Fi menu by modifying `/usr` and Backup settings. Includes a restore tool. Upstream recommends [ZV-E10-Mods](https://github.com/dino2048/ZV-E10-Mods) for new installs and migration.<br>**FW:** 2.02, 2.03. | **Author:** Works on 2.02/2.03 (mainland China config).<br>**Prelim. test:** [ye-rm](https://github.com/ye-rm) on Win + 2.03 (CN config): menu opened, 5 GHz hotspot connected ([Report #4](https://github.com/dino2048/ZV-E10-5GHz-WiFi-Unlock/issues/4), [photo](image/5GHz-Wifi.jpg)). | MIT. Check regional/band guidance before use. |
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
