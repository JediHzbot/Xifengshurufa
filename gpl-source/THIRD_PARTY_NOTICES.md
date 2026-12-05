# 第三方开源组件与许可声明（THIRD_PARTY_NOTICES）

> 适用产品：**息烽输入法（XifengIME）** 与 **息烽管理器（XifengManager）**  
> 上游基线：`rime/weasel` **v0.17.4**（tag commit `9cc96e20dc71b80876b12f689bb5863c76c2a7ed`）

根据各开源许可证要求，任何收到上述安装包或衍生程序的用户均享有对应许可证赋予的权利。安装引导界面全程不展示冗余声明，本清单及 `licenses/` 随安装包一并写入目标安装目录。

---

## 1. 核心衍生与自有组件

| 组件 | 来源 / 基线 | 许可证 | 修改与隔离说明 |
|---|---|---|---|
| **息烽输入法核心组件**（`XifengServer.exe`、`XifengDeployer.exe`、`XifengSetup.exe`、`xifeng.dll`、`xifengx64.dll`、`xifeng.ime`、`xifengx64.ime` 等） | 基于 `rime/weasel` v0.17.4 衍生构建 | **GNU GPLv3** | 已应用息烽品牌与并存隔离补丁（`xifeng-brand-v0.17.4.patch`）：重生成 TSF CLSID/Profile GUID、隔离管道/互斥量/注册表/卸载项与日志目录、替换品牌名与图标、增加托盘/语言栏/设置页「输入法迁移…」入口、移除 `WinSparkle` 自动联网检查更新。衍生部分完整修改后源码随发行方书面源码要约提供。 |
| **息烽设置中心与独立修复器**（`XifengManager.exe`） | 息烽项目组原创独立组件 | **专有版权（保留所有权利）** | 作为完全独立的可执行进程运行，仅通过标准用户配置文件与命令行调用 `XifengDeployer.exe /deploy` 协同工作，不静态或动态链接进 GPLv3 输入法组件。 |

---

## 2. 上游引擎与依赖库（随 Weasel v0.17.4 核对）

| 组件 | 来源 | 许可证 |
|---|---|---|
| **librime** | <https://github.com/rime/librime> | **BSD-3-Clause** |
| **雾凇拼音默认简体方案与词库**（`iDvel/rime-ice`，锁定 `2026.06.30` / `6810e89`） | <https://github.com/iDvel/rime-ice> | **GNU GPLv3**（仅保留默认简体全拼 `rime_ice` 所需词库、字典与 OpenCC 数据，已移除仓颉/注音/地球拼音/双拼/繁体方案） |
| **Boost C++ Libraries** | <https://www.boost.org/> | **Boost Software License 1.0** |
| **OpenCC（開放中文轉換）** | <https://github.com/BYVoid/OpenCC> | **Apache License 2.0** |
| **yaml-cpp** | <https://github.com/jbeder/yaml-cpp> | **MIT License** |
| **LevelDB** | <https://github.com/google/leveldb> | **BSD-3-Clause** |
| **google-glog** | <https://github.com/google/glog> | **BSD-3-Clause** |
| **marisa-trie** | <https://github.com/s-yata/marisa-trie> | **BSD-2-Clause / LGPL-2.1** |

---

## 3. 打包与运行时组件（仅息烽管理器与安装包使用）

| 组件 | 说明 | 许可证 |
|---|---|---|
| **Python 3.12 运行时** | 用于构建免装环境的独立管理器 | **PSF License Agreement** |
| **Tcl / Tk** | Tkinter 界面运行时 | **Tcl/Tk License (BSD-like)** |
| **PyInstaller Bootloader** | 单文件/独立目录封装引导程序 | **GPLv2 with Bootloader Exception**（官方例外条款允许封装非 GPL 应用） |

---

## 4. 首版离线精简与剔除声明

- **WinSparkle**（MIT）及 **curl.exe**（MIT-like）：首版息烽输入法定位为离线完整包，已在补丁中禁用/移除自动联网检查更新逻辑，默认不向外部发起后台更新请求。
- 本项目不宣称 Rime / 小狼毫官方背书；「息烽输入法」与用户电脑中原有的「小狼毫」独立并存，互不覆盖。
