# GPLv3 衍生底层源码披露说明 / GPLv3 Derived Core Source Disclosure

本目录依据 **GNU General Public License v3.0（GPLv3）** 披露息烽输入法（XifengIME）对上游开源输入法核心所做的全部源码修改，以及随安装包分发的全部第三方开源组件许可文本。

This directory provides the complete source modifications to the GPLv3-licensed upstream IME components distributed with XifengIME, together with all third-party open-source license notices.

## 1. 上游基线版本 / Upstream Baselines

- **输入法框架基线（IME Shell）**：`https://github.com/rime/weasel`
  - 锁定版本：`v0.17.4`（Commit `9cc96e20dc71b80876b12f689bb5863c76c2a7ed`）
  - 许可证：GNU GPLv3
- **默认简体词库基线（Base Lexicon）**：`https://github.com/iDvel/rime-ice`
  - 锁定版本：`2026.06.30`（Commit `6810e8916d160498620a16fef2135956fecbd485`）
  - 许可证：GNU GPLv3（精简保留简体全拼所需字典及 OpenCC 数据，并将面向用户展示的方案名称调整为「息烽拼音」）

## 2. 目录内容 / Contents

- `xifeng-brand-v0.17.4.patch`：基于 `rime/weasel v0.17.4` 的完整统一差异补丁（包含 6 项独立并存隔离、安全热键切换、64 位卸载反注册修复、移除自动联网更新组件、全量简体中文化资源与极简 3 项右键菜单等全部底层源码改动）。
- `THIRD_PARTY_NOTICES.md`：全部第三方开源组件清单及对应许可证说明。
- `licenses/`：全部 10 份上游开源许可证原文。

## 3. 应用补丁方式 / Applying the Patch

```bash
git clone --depth 1 --branch 0.17.4 --recurse-submodules https://github.com/rime/weasel.git weasel-src
cd weasel-src
git apply --binary ../xifeng-brand-v0.17.4.patch
```

> **商标提示 / Trademark Reminder**：若您基于上述补丁构建并公开分发您自己的衍生版本，请遵循 [../TRADEMARK_AND_LICENSE.md](../TRADEMARK_AND_LICENSE.md) 更换「息烽输入法 / XifengIME」品牌名称与专属图标，避免与官方版本混淆。
