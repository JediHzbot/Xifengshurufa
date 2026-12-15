# 品牌商标、商业权利与开源合规声明 / Trademark, Commercial Rights & Open-Source Compliance

---

## 简体中文说明

### 1. 品牌与商标权保留
- **「息烽输入法」**、**「XifengIME」** 名称、专属应用图标及视觉界面设计均归本项目运营方（息烽项目组）独占所有。
- 任何人依据开源协议使用本仓库 `gpl-source/` 目录下的开源衍生代码进行二次开发或重新分发时，**必须完整移除并更换上述品牌名称、图标与标识**，不得冒充「息烽输入法 / XifengIME」官方版本或进行商业混淆宣传。

### 2. 开源组件合规披露（GPLv3 及其他第三方许可）
- 息烽输入法底层输入法引擎组件基于开源项目 `rime/weasel`（基线版本 `v0.17.4`，提交 `9cc96e20dc71b80876b12f689bb5863c76c2a7ed`，适用 **GNU GPLv3**）衍生构建；
- 默认简体基础词库基于 `iDvel/rime-ice`（基线版本 `2026.06.30`，提交 `6810e8916d160498620a16fef2135956fecbd485`，适用 **GNU GPLv3**）精选构建；
- 依据 GNU GPLv3 协议要求，针对上述开源基线的完整修改补丁及全部第三方开源许可证文本已完整披露于本仓库 [gpl-source/](gpl-source/) 目录中，任何人均可自由获取、查阅并按 GPLv3 协议条款使用。

### 3. 独立配套软件与商业权利保留
- 息烽输入法离线安装包内附带的图形化 **「息烽输入法设置中心与独立修复器」**（`XifengManager.exe`）为完全独立的外部可执行进程，仅通过标准用户配置文件与命令行参数与输入法部署组件协同工作，**未与任何 GPLv3 组件进行静态或动态链接**。
- 上述独立配套软件以及未来可能推出的专业行业离线词库、主题皮肤、可选增值服务及企业定制版本，其源代码与商业权利均归项目方所有，**不包含在 GPLv3 开源授权范围内**。
- 本项目公开测试版免费向个人用户提供下载与使用；未经书面许可，禁止对官方安装包进行二次篡改、捆绑推广软件或冒名转售。

### 4. 免责声明
- 本软件当前处于公开测试阶段（`v0.2.0`），按“现状”免费提供给用户测试体验。建议用户在导入大型个人词库前做好重要数据留底；如使用中遇到异常，欢迎通过飞书反馈问卷或 GitHub Issues（开源平台问题与建议反馈区）及时反馈。

---

## English Version

### 1. Trademark & Brand Rights
- The names **"息烽输入法"** and **"XifengIME"**, together with all associated icons and visual assets, are proprietary brand assets of the XifengIME Project.
- While anyone may exercise their rights under GNU GPLv3 with respect to the open-source derived patches in `gpl-source/`, **any redistribution or derivative build MUST remove and replace the "息烽输入法" / "XifengIME" name and logos** so as not to imply official endorsement or cause brand confusion.

### 2. Open-Source Compliance (GPLv3 & Third-Party Licenses)
- The underlying Windows IME engine components are derived from `rime/weasel` (`v0.17.4`, commit `9cc96e20dc71b80876b12f689bb5863c76c2a7ed`, licensed under **GNU GPLv3**).
- The curated default Simplified Chinese lexicon is derived from `iDvel/rime-ice` (`2026.06.30`, commit `6810e8916d160498620a16fef2135956fecbd485`, licensed under **GNU GPLv3**).
- In accordance with GNU GPLv3, the complete modification patch (`gpl-source/xifeng-brand-v0.17.4.patch`), third-party attribution list (`gpl-source/THIRD_PARTY_NOTICES.md`), and all corresponding license texts (`gpl-source/licenses/`) are openly provided in this repository.

### 3. Proprietary Companion Tools & Commercial Rights
- The graphical Settings & Repair application (`XifengManager.exe`) bundled alongside the installer runs as a completely separate standalone executable process that interacts solely via standard user configuration files and command-line invocations, and **does not link against any GPLv3-licensed code**.
- All source code and commercial rights to `XifengManager.exe`, as well as future specialized offline dictionaries, visual themes, optional value-added services, and enterprise editions, are reserved by the XifengIME Project and are **not** licensed under GPLv3.
- Public beta installers are provided free of charge for individual testing. Tampering with, repackaging with third-party adware, or reselling official installers under the XifengIME name without written permission is strictly prohibited.

### 4. Disclaimer
- This public beta (`v0.2.0`) is provided "AS IS" without warranty of any kind. Feedback and bug reports are warmly welcomed via our feedback form or GitHub Issues.
