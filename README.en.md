<div align="center">

# XifengIME (息烽输入法)

**100% Offline · Zero Ads & Popups · Zero Telemetry · One-Click Sogou Dictionary Import**

[简体中文](README.md) | [English](README.en.md)

[![Public Beta](https://img.shields.io/badge/Public%20Beta-v0.1.1-f97316?style=for-the-badge)](https://github.com/JediHzbot/Xifengshurufa/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-2563eb?style=for-the-badge)](#system-requirements--installation)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline-16a34a?style=for-the-badge)](#why-xifengime)

<br/>

👉 **[Download v0.1.1 Offline Installer (~46.6 MB)](https://github.com/JediHzbot/Xifengshurufa/releases/latest)** 👈
&nbsp;&nbsp;|&nbsp;&nbsp;
📝 **[1-Minute Feedback Form (No Login Required)](https://lcn4ijm0qo1i.feishu.cn/share/base/form/shrcnO7OX0dzrsfS7DuS72RuZFf)**

</div>

---

## Why XifengIME?

Mainstream commercial Chinese IMEs on Windows often come with intrusive popup ads and background data collection, while traditional open-source IMEs require editing complex YAML configuration files before they feel comfortable to use.

**XifengIME** brings together the best of both worlds for Simplified Chinese Pinyin & mixed Chinese-English typing:
- **100% Purely Offline**: Zero ads, zero news popups, zero background network calls, and zero keystroke telemetry.
- **Ready Out of the Box**: Ships with a precompiled comprehensive Simplified Chinese lexicon and a clean warm-orange horizontal candidate bar—start typing immediately after installation.
- **Seamless Dictionary Migration**: Built-in graphical Settings app automatically discovers local Sogou cell dictionaries (`.scel`) and supports importing exported `.txt` personal dictionaries.
- **Isolated, Repairable & Clean Uninstall**: Runs completely independently alongside Microsoft Pinyin, Sogou IME, or existing Rime/Weasel setups without overwriting them. Includes a standalone one-click Repair Tool and a clean uninstaller.

---

## Screenshots

### 1. Clean Warm-Orange Horizontal Candidate Bar
<img src="assets/screenshots/typing-preview.png" alt="Typing Candidate Bar Preview" width="620" />

### 2. Graphical Settings & One-Click Sogou Dictionary Migration
| Appearance & Live Preview | One-Click Sogou Dictionary Scanner |
| :---: | :---: |
| <img src="assets/screenshots/settings-appearance.jpg" alt="Appearance Settings" width="420" /> | <img src="assets/screenshots/settings-migrate.jpg" alt="Dictionary Migration" width="420" /> |

### 3. Standalone One-Click Repair Tool (Auto-Backup Included)
<img src="assets/screenshots/repair-tool.jpg" alt="Standalone Repair Tool" width="680" />

---

## System Requirements & Installation

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Recommended Public Beta Installer**: `XifengIME-Setup.exe` (`v0.1.1` Full Offline Package)
  - **Exact Size**: `48,814,701` bytes (~46.6 MB)
  - **SHA-256**: `97a3d7e5ea27c127034f937c1f16181365d35aa9e64eecbfaa91ddb96664573b`

### ⚠️ Note on Windows SmartScreen Prompt (2-Step Bypass)

> During this early public beta, the installer is not yet signed with a commercial Authenticode code-signing certificate. Windows Defender SmartScreen may display a blue warning dialog when running the installer for the first time:

1. Click **"More info"** on the blue *"Windows protected your PC"* screen;
2. Click **"Run anyway"** to launch the installer;
3. Approve the standard Windows UAC prompt (required only once to install into Program Files and register the Windows TSF text service; **daily typing, Settings, and Repair Tool all run without administrator privileges**).

---

## Default Shortcuts (v0.1.1)

| Action | Shortcut | Notes |
| :--- | :--- | :--- |
| **Toggle Chinese / English** | Left / Right `Shift` | Tap once to switch inline |
| **Direct Switch to / from XifengIME** | `Ctrl + Shift + Space` | Press once to enter XifengIME, press again to return to your previous IME (configurable in Settings) |
| **Toggle Simplified / Traditional** | `Ctrl + Shift + 4` | Instant Simplified ↔ Traditional conversion |
| **Open Schema Menu** | `F4` or ``Ctrl + ` `` | Switch options with automatic persistence |
| **Page Up / Page Down** | `- / =` or `, / .` | Comma only pages back after paging down, never blocking normal punctuation |
| **Toggle Chinese / English Punctuation** | `Ctrl + Shift + 3` | Also configurable in Settings → Keys & Punctuation |

---

## Feedback & Community

We are actively collecting real-world feedback during this public beta to prioritize the next release:

- **Fast Web Form (No GitHub Account Needed)**: [Submit 1-Minute Feedback Form (Feishu)](https://lcn4ijm0qo1i.feishu.cn/share/base/form/shrcnO7OX0dzrsfS7DuS72RuZFf)
- **GitHub Issues (English & Chinese Welcome)**: [Report a Bug, Request a Feature, or Suggest Missing Words](https://github.com/JediHzbot/Xifengshurufa/issues/new/choose)
- **Community Test Groups (Chinese)**:
  - **QQ Beta Group**: `1139027684` (*息烽输入法测试*)
  - **Douyin Beta Group**: `933253575539` (*输入法内部测试群*)

| Feishu Feedback QR | QQ Test Group (`1139027684`) | Douyin Test Group (`933253575539`) |
| :---: | :---: | :---: |
| <img src="assets/community/feishu-feedback.png" alt="Feishu Feedback QR" width="200" /> | <img src="assets/community/qq-group.jpg" alt="QQ Group QR" width="200" /> | <img src="assets/community/douyin-group.jpg" alt="Douyin Group QR" width="200" /> |

---

## Known Beta Limitations & Roadmap

- The current `v0.1.1` public beta focuses on Simplified Chinese Pinyin & mixed Chinese-English typing on Windows and is not yet commercially code-signed.
- Upcoming priorities driven by community voting:
  - One-click **Simplified / Traditional toggle** in the taskbar right-click menu;
  - Built-in **Shortcuts Cheat Sheet** and ultra-simplified switching controls in Settings;
  - Smart **Emoji / Kaomoji / Symbol recommendations** in the 5th candidate slot;
  - Optional 100% offline **next-word association (prediction)** toggle;
  - Custom hotkey recording, taskbar icon polish, official brand visual theme, and commercial code signing before general release.

---

## Licensing, Trademark & Commercial Rights

This repository is the official public release, feedback hub, and open-source compliance distribution for **XifengIME (息烽输入法)**. Please see [TRADEMARK_AND_LICENSE.md](TRADEMARK_AND_LICENSE.md) and [gpl-source/THIRD_PARTY_NOTICES.md](gpl-source/THIRD_PARTY_NOTICES.md) for full details:

1. **Open-Source Core Compliance (GPLv3)**: The underlying Windows IME engine shell is derived from `rime/weasel` (v0.17.4, GPLv3) and uses a curated Simplified Chinese lexicon derived from `iDvel/rime-ice` (2026.06.30, GPLv3). In full compliance with GPLv3, the complete modification patch and all third-party license texts are published in [gpl-source/](gpl-source/).
2. **Proprietary Companion Applications**: The standalone graphical Settings & Repair application (`XifengManager.exe`) runs as an independent process communicating strictly via standard user configuration files and command-line invocations without linking against GPLv3 components. All source code and future commercial value-added services remain proprietary to the project owner.
3. **Trademark Notice**: The names **"息烽输入法"** and **"XifengIME"**, as well as associated logos and visual artwork, are proprietary brand assets of the project owner and may not be used to distribute unofficial builds or confusingly similar derivatives without prior written permission.
