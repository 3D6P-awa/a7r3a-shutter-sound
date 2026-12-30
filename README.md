# Sony A7R3A (ILCE-7RM3A) — Electronic Shutter Sound Research

**English summary** — Original research on the Sony A7R3A (ILCE-7RM3A) electronic shutter sound mechanism: how the silent shutter suppresses certain sound IDs, the CXD90045 "Astra" / BIONZ X sound paths, the analysis tooling, and a documented brick-and-recovery postmortem. This repository contains methodology, analysis scripts and safety notes only — no Sony firmware. Firmware modification is high-risk; prefer RAM-only experiments. License: non-commercial research only (no commercial use, resale or paid redistribution).

**中文摘要** — 本项目研究 Sony A7R3A（ILCE-7RM3A）电子（静音）快门的声音机制：静音快门为何抑制部分音效、CXD90045 “Astra” / BIONZ X 的发声路径、分析工具，以及一次变砖与恢复的复盘。仓库只包含方法论、分析脚本与安全笔记，不含 Sony 固件。固件修改风险很高，优先做纯 RAM 实验。许可：仅限非商业研究；未经书面许可，禁止商用、倒卖、转售、付费再分发。

> **Copyright & license**: © 2026 3D6P-awa (A7R3A Research Contributors). Original content is under the **A7R3A Research Non-Commercial License v1.0** (see [LICENSE](LICENSE)): non-commercial use only; **commercial use, resale, paid redistribution and paywalled/bundled sales are prohibited without prior written permission** (contact @3D6P-awa on GitHub). Third-party/upstream projects keep their own licenses.

> ⚠️ **High-risk warning**: This project involves camera firmware modification.
> **A wrong flash write will brick the camera (fail to boot) and require professional repair.**
> During this research the author bricked one A7R3A because a flash cave was mis-selected (see `docs/变砖复盘与杜绝指南.md`).
> **Regular users must not attempt any flash writes.** For security research and study only.

## Project goal
Make the Sony A7R3A's electronic (silent) shutter emit a custom sound (similar to the Sony A1 / A7M4 shutter sound),
and study the sound mechanism of the CXD90045 "Astra" BIONZ X platform.

## Legal disclaimer
- This repository contains **only original research scripts, methodology and notes**.
- It contains **no Sony proprietary firmware, firmware dumps, official update packages, proprietary binaries or large decompiled code**.
- Sony firmware is copyrighted by Sony. Users must obtain firmware legally (e.g. official update packages); this repository does not distribute it.
- Reverse engineering is for interoperability and security research only. Comply with your local laws.
- Upstream open-source projects (below) follow their own licenses; this repository does not bundle them.

## Repository layout
```
docs/        research notes, methodology, rules, brick post-mortem, cave analysis conclusions
tools/
  analysis/  multi-reference scans, init-table location, cave evaluation
  injection/ RAM injection (no flash writes; recovers on battery removal)
  audio/     f0 audio format encode / decode
  emulation/ Unicorn initialisation-path emulation
```

## Key findings (details in docs/)
- Sound mechanism: the beeplist registers samples by `kindId`; PIN sounds (kind 1-7) go through CP `SendSysSndPin`;
  silent mode suppresses kind {1,2,3,7}, while kind 4/5/6/8 are not suppressed.
- AP uses the ObjMsg 0x1000 slot value directly as `kindId` (no soundId→kindId lookup table).
- **Brick root cause**: `TsOtOS_2_init` is a `.dynsym`-exported function that is resolved dynamically by `dlsym` by name at boot;
  the static zero-reference scan missed it → mis-selected as a cave → boot crash.
- **libObj.so has no safe code cave**: `.text` is densely packed; zero blocks in `.rodata` are referenced data.

## Safety rules
Before any flash write, you must follow `docs/A7R3A固化刷机操作守则v1.1.md` (section 0 first).
**Prefer RAM injection (nothing written to flash, recovered by battery removal).**

## Upstream projects (obtain them yourself; respect their licenses)
- [Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) — USB service mode / flashing
- bionz-x-research / ZVE10-Astra — CXD90045 platform research (see their repositories)

## License
Original content is under the **A7R3A Research Non-Commercial License v1.0** (see [LICENSE](LICENSE)) — free for personal study and non-commercial research only. **Commercial use, resale, paid redistribution, paywalled/members-only distribution and bundled sales are prohibited without prior written permission** (contact @3D6P-awa on GitHub). Copyright © 2026 3D6P-awa (A7R3A Research Contributors). All rights reserved. Third-party/upstream projects keep their own licenses.
