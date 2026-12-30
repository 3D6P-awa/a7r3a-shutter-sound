# Sony A7R3A (ILCE-7RM3A) 电子快门声音研究

**English summary** — Original research on the Sony A7R3A (ILCE-7RM3A) electronic shutter sound mechanism: how the silent shutter suppresses certain sound IDs, the CXD90045 "Astra" / BIONZ X sound paths, the analysis tooling, and a documented brick-and-recovery postmortem. This repository contains methodology, analysis scripts and safety notes only — no Sony firmware. Firmware modification is high-risk; prefer RAM-only experiments. License: non-commercial research only (no commercial use, resale or paid redistribution).

**中文摘要** — 本项目研究 Sony A7R3A（ILCE-7RM3A）电子（静音）快门的声音机制：静音快门为何抑制部分音效、CXD90045 “Astra” / BIONZ X 的发声路径、分析工具，以及一次变砖与恢复的复盘。仓库只包含方法论、分析脚本与安全笔记，不含 Sony 固件。固件修改风险很高，优先做纯 RAM 实验。许可：仅限非商业研究；未经书面许可，禁止商用、倒卖、转售、付费再分发。

> **版权与许可**：原创内容版权 © 2026 3D6P-awa（A7R3A Research Contributors），采用《A7R3A 研究非商业许可 v1.0》（见 [LICENSE](LICENSE)）：仅限个人学习、非商业研究与非营利教学；**未经书面许可禁止商用、倒卖、转售、付费再分发、付费墙/会员分发及打包销售**（商业授权请联系 GitHub @3D6P-awa）。上游项目各自遵循其许可证。

> ⚠️ **高风险警告**：本项目涉及相机固件修改。**错误的闪存写入会导致相机变砖（无法开机），需专业维修。**
> 作者已在研究中因固化选洞失误导致一台 A7R3A 软砖（见 `docs/变砖复盘与杜绝指南.md`）。
> **普通用户请勿尝试任何闪存写入。** 仅供安全研究学习。

## 项目目标
让 Sony A7R3A 的电子（静音）快门发出自定义声音（类似 Sony A1 / A7M4 的快门声），
并研究 CXD90045 "Astra" BIONZ X 平台的声音机制。

## ⚖️ 法律免责声明
- 本仓库**只包含原创研究脚本、方法论与笔记**。
- **不包含任何 Sony 专有固件、固件 dump、官方更新包、专有二进制或大段反编译代码。**
- Sony 固件版权归 Sony 所有。用户须自行合法获取固件（如官方更新包），本仓库不分发。
- 逆向工程仅用于互操作性与安全研究。请遵守所在地法律法规。
- 上游开源项目（见下）各自遵循其许可证，本仓库不打包它们。

## 📁 仓库结构（计划）
```
docs/        研究笔记、方法论、守则、变砖复盘、洞区分析结论
tools/
  analysis/  多路引用扫描、init 表定位、洞区评估
  injection/ RAM 注入（零风险，不落盘）
  audio/     f0 音频格式编码/解码
  emulation/ Unicorn 初始化路径仿真
```

## 🔬 核心发现（详见 docs/）
- 声音机制：beeplist 按 kindId 注册样本，PIN 音（kind 1-7）经 CP `SendSysSndPin`；
  静音模式抑制 kind {1,2,3,7}，kind 4/5/6/8 不抑制。
- AP 把 ObjMsg 0x1000 槽值直接当 kindId（非 soundId→kindId 查表）。
- **变砖根因**：`TsOtOS_2_init` 是 .dynsym 导出函数，开机被 `dlsym` 按名动态调用，
  静态零引用扫描漏判 → 误选为洞 → 开机崩溃。
- **libObj.so 无安全代码洞**：.text 密集无缝，.rodata 零块是被引用的数据。

## 🛡️ 安全准则
固化/刷机前必须遵守 `docs/A7R3A固化刷机操作守则v1.1.md`（第 0 节优先）。
**首选 RAM 注入（不落盘、拔电池即恢复、零风险）。**

## 🔗 上游项目（请自行获取，遵守各自许可证）
- [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) — USB 服务模式/刷机
- bionz-x-research / ZVE10-Astra — CXD90045 平台研究（见各自仓库）

## 许可证
原创内容版权 © 2026 3D6P-awa（A7R3A Research Contributors），采用《A7R3A 研究非商业许可 v1.0》（见 [LICENSE](LICENSE)）：仅限个人学习、非商业研究与非营利教学等非商业用途。**未经书面许可，禁止商用、倒卖、转售、付费再分发、付费墙/会员分发及打包销售**（商业授权请联系 GitHub @3D6P-awa）。上游项目各自遵循其许可证。
