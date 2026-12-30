# A7R3A 20fps 电子快门可行性与实现路线

> 2026-11-26 · 整合工作区会话资产（17 分区固件 dump、CP/AP 逆向、安装器移植评估、GitHub 调研）+ 今日新增扫描与 GitHub 在线核验
> 证据等级：【实证】=本机固件/扫描直接证实；【外部】=公开工程离线分析或实机验证（注明）；【推断】=需进一步验证

---

## 0. 一句话结论

| 形态 | 可行性 | 说明 |
|---|---|---|
| **全像素 42MP × 20fps 电子快门** | ❌ 不可行 | 传感器读出/ISP 编码/存储写入三重物理瓶颈，固件改不了物理；社区无先例，同代无供体代码 |
| **降像素（1/3 subsample ≈4.7MP）× 20fps 电子快门** | ⚠️ 传感器级可行（已测表）· 管线适配研究级 | 读出表实测存在 48–50ms 行（≈20–20.8fps，含恰好 50.0ms=20.00fps 行）；需把该读出模式接入静态连拍管线 |
| **2×2 binning ≈10.6MP × 20fps** | ❌ 实测否定 | IMX251 的 binning 是慢路径：134–136ms ≈ 7.4fps（今日测表修正先前假设） |
| **零修改替代：4K 30p 抽帧** | ✅ 现在就有 | 30fps × 8.3MP 静音电子快门；S&Q 1080 120fps = 120fps × 2MP |

20fps 全像素是 **A9/A1 堆栈传感器**的硬件能力，不是固件功能。你的 A7R3A（IMX251，非堆栈）跨不过这个代差。

---

## 1. 全像素 20fps 为什么不可行

1. **传感器读出**【外部·离线实证 + 推断】
   - 同平台（CXD90045）a6400 的 IMX284 模式表实测：24MP 全像素 12-bit 连拍模式仅 **10.44fps @36MHz**（3,446,988 clocks/帧）；14-bit 更慢（5.9–6.9fps）。见 bionz-x-research E0578/E0620。
   - A7R3A 的 IMX251 为 42MP（≈24MP 的 1.76 倍像素）。20fps 要求 ≤50ms/帧，即约 **3.5 倍于 a6400 全像素连拍的像素吞吐**——超出非堆栈传感器 ADC/通道能力。本机静音连拍明显慢于机械 10fps、果冻效应显著，正是全像素读出 ~百毫秒量级的表现。
2. **ISP/编码**【外部】：a6400 的 `SA_JPEG_ENC` 在连拍模式下编码 6000×4000 也就 ~10fps（E0620）。42MP×20fps ≈ 840MP/s，数倍于该引擎能力；BIONZ X 的 DRAM 带宽 likewise 不够。
3. **存储**【推断】：42MP RAW 每帧 ~40–80MB ×20fps = 0.8–1.6GB/s；SD UHS-II 峰值 ~300MB/s，机内缓冲只够秒级。

固件门控（菜单目录里 `DriveMode`、`SilentShutter`、`ContShootRemain` 节点确实存在【实证】）只能**解锁已有模式**，不能创造硬件读不出的模式。A7R4 对比（前端 LSI dfe_app.bin 字节级相同【实证】）也是 10fps——**同代代码里没有 20fps 供体**。

---

## 2. 降像素 20fps 为什么"理论可行"

- **传感器本就有高速读出模式**【外部·离线实证】：a6400 IMX284 mode 10（1/3  subsample，1996×1332）**29.97fps @36MHz、59.94fps @72MHz**；16:9 2H 读出 24/25fps（E0578）。A7R3A 的 4K 30p 视频同理必须用 binning/跳过读出（否则 30fps 不成立）【推断】。
- **本机 CP 固件存在同构结构**【实证·今日扫描】`n3_extracted/av-cam.bin`：
  | 文件偏移 | 符号 |
  |---|---|
  | 0x00940818 | `IMX25119C_ImagerCtrl_IMX251E`（ImagerCtrl_IMX251 类，与 a6400 `IMX28419C_ImagerCtrl_IMX284E` 同命名法） |
  | 0x009316AA / 0x00954CD3 | `ImagerDriveMode` / `ImagerDriveModeInit` |
  | 0x00961FA7 | `ImagerMode` |
  | 0x009C540F | `ImagerFrameSize` |
  → 与 a6400 同类的 **模式表 + 时序表** 就在本机固件里，bionz-x 的 `map_sensor_tables` 方法可直接移植解析。
- 因此"20fps 电子快门"唯一可成立的形态：**1/3 subsample ≈4.7MP 的 JPEG 连拍**，借 LiveView 高速读出 + JPEG 编码链。代价：像素数、画质（subsample 非 binning）、无 RAW 或 RAW 受限。

### 2.1 Phase 0 测表结果（今日完成，a7_sensor_final.py，Unicorn 读回交叉 46/46 一致）

读出表锚点 `av-cam.bin` VA **0x63e2b550**，stride 0x20；+0x14 float = 每模式读出时间 ms【推断·交叉验证：全像素 2ch=100.0ms ↔ 标称 10fps；量级与 a6400 实测一致】。关键行：

| 模式 (h/v div) | 输出分辨率 | bit/通道 | 读出 ms | fps |
|---|---|---|---|---|
| 1/1 | 7952×5304 (42.2MP) | 12/1ch | 117.0 | 8.55 |
| 1/1 | 42.2MP | 11/2ch | 100.0 | **10.00（标称连拍）** |
| 2/2 binning | 3976×2652 (10.5MP) | 11/2ch | 134–136 | 7.4（慢路径！） |
| 3/3 subsample | 2651×1768 (4.7MP) | 11/1ch | 48.0 / 50.0 / 52.0 | **20.83 / 20.00 / 19.23** |
| 3/5、6/5 | 2.8MP / 1.4MP | 11/1ch | 47.0 | 21.28 |
| 3/9、6/9 | 1.6MP / 0.8MP | 11/1ch | 46.0 | 21.74 |

判定：**20fps 全像素无解（最好 100ms）；20fps @4.7MP 传感器级有解（48–50ms 行现成）**。flagA=0/2 语义待 Phase 1 判读（疑似静态/LiveView 读出路）。
吞吐预算转好：4.7MP×20fps ≈ 94MP/s，低于 a6400 SA_JPEG_ENC 已实证的 24MP×10fps≈240MP/s；JPEG ~2–3MB×20 = 40–60MB/s，UHS-II 可承受。**瓶颈只剩"把 subsample 读出接入静态连拍管线"这一固件工程。**

---

## 3. GitHub 工程清单（今日在线核验 + 工作区交叉验证）

**没有任何工程在非堆栈传感器上做出 20fps。** 最接近的是 bionz-x 的传感器时序表工作（a6400，离线+Unicorn 验证，非实机）。

| 工程 | 平台 | 对 20fps 想法的用途 | 核验 |
|---|---|---|---|
| [ivica00/bionz-x-research](https://github.com/ivica00/bionz-x-research) | CXD90045 · 13 机身 | **核心方法论**：传感器模式表逆向（E0578/E0620/E0621）、Unicorn/QEMU、Mod Loader | 本地 ref-bionzx + API（86★，11-26 活跃） |
| [nolan2628/ZVE10-Astra-Public](https://github.com/nolan2628/ZVE10-Astra-Public) | Gen4 Astra | 跨代移植、QEMU `-M zve10`、差量刷写/救砖 | 本地 |
| [robinshie/Sony_A7M3](https://github.com/robinshie/Sony_A7M3) | **同代 BIONZ X** | 裸写 /usr 512B 扇区 + QEMU，免索尼签名 DAT | 今日 README |
| [chocotan/zve10-qemu](https://github.com/chocotan/zve10-qemu) / [a7c2-qemu](https://github.com/chocotan/a7c2-qemu) | Astra | QEMU 机器模型模板 | 工作区交叉 |
| [ma1co/Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE) / [fwtool.py](https://github.com/ma1co/fwtool.py) | 通用 | senser 服务通道、解包/重打包 | 本地 pmca-src |
| [masterflai/pmca-re-reloaded](https://github.com/masterflai/pmca-re-reloaded) | 通用 | PMCA-RE Rust 跨平台重写（103★） | 今日 API |
| [nolan2628/Sony-ZVE-10-Camtool](https://github.com/nolan2628/Sony-ZVE-10-Camtool) / [dino2048/zv-e10-toolkit](https://github.com/dino2048/zv-e10-toolkit) | Astra | Jiritsu/MSC 通道；fastboot 刷写/救砖 | 工作区交叉 |
| [Himpq/Pilot](https://github.com/Himpq/Pilot) | BIONZ **XR** aarch64 | 模块化运行时 AP/CP 补丁框架（Magisk 式）；架构参考，需移植 ARMv7 | 今日 README |
| [xyzhangxin/sony-a6700-powerful](https://github.com/xyzhangxin/sony-a6700-powerful) | XR | CP 单字节电子快门声 + 十槽自定义声（声音线参考） | 工作区交叉 |
| [Erlla/sony-a7m4-custom-firmware](https://github.com/Erlla/sony-a7m4-custom-firmware) | XR | 自定义 LUT/声音；**明确声明不承诺 FPS/连拍提升** → 侧面印证 fps 硬件边界无人跨过 | 本地 ref-a7m4 |
| 其他 | — | QAQLeonard/a7c2-tools、YuuLuo/a7c2-camera-tools、SONY-FW/a7c2-re、DavidBuchanan314/ILCE-7M4-RE、Hearts-Ace/sony-a7r5-custom-firmware、751K/sony-look-bridge、Lost-week-1025/CXD90045-FPSU、Peetz0r/a7hacks、ma1co/OpenMemories-CI | 混合 |

---

## 4. 实现路线（离线优先；相机 11-24 软砖送修未返，实机步骤全部后置）

**Phase 0 · 离线测表 —— ✅ 已完成（今日）**
`a7_sensor_tables.py`（发现式扫描）→ `a7_sensor_probe.py`（邻区 dump 定布局）→ `a7_sensor_final.py`（提取 46 条目 + Unicorn Thumb 读回交叉 46/46）。结果见 §2.1 与 `a7_sensor_results.txt`。判定：20fps 全像素无解；20fps @4.7MP 传感器级有解。

**Phase 1 · 离线管线测绘（下一步）**
- 判读 flagA=0/2 语义（静态 vs LiveView 读出路）：找引用读出表 0x63e2b550 的 `ImagerDriveMode`/`ImagerDriveModeInit` 代码（符号锚点 0x9316AA/0x954CD3 附近 xref）；
- 静态连拍入口：`ModelStillRec`/DriveMode 门控（已有 stillrec-decomp.txt、capture-timing.txt、dispC 0xa3628c 等锚点），确认能否选 idx21/22（48ms）或 idx32（50ms）模式做静态连拍；
- 编码能力：`SA_JPEG_ENC`/ZIMA DVENC sabin 边界（E0620 方法）；DMM 缓冲表（a6400 0x63ddf414 的同构表）；
- 目标：确认"subsample 高速读出 → JPEG 连拍"链路上每一环的接受点与门控位。

**Phase 2 · 离线验证**
Unicorn Thumb 仿真 `ImagerCtrl_IMX251` vtable/时序（a7emu.py 基础 + bionz-x Unicorn 机器）；QEMU 机器模型以 zve10-qemu 为模板。**先仿真后实机**（变砖复盘铁律）。

**Phase 3 · 实机（维修返回后）**
仅 RAM 注入：`a7_M1_inject.py` 已验证通道，/tmp_bt tmpfs，**零闪存写入，拔电池=回滚**；测试矩阵：单张/连拍/录像/菜单不误触发；每步读回校验。如需固化，严格按《A7R3A固化刷机操作守则v1.1》（不选 `_init` 洞、开机路径动态验证、分步写、回滚通道在线）。

**Phase 4 · 兜底**
若模式表判定无 20fps 可用模式 → 零修改方案：4K 30p 抽帧（30fps 8.3MP）或 S&Q 120fps 2MP；或保留 10fps 机械 + 电子快门声修改的组合成果。

---

## 5. 风险与合规

- 改传感器时钟/blanking 属超规格操作：画质损坏、硬件应力风险，**备用机先试**；
- 降像素 20fps 即使做成也是 JPEG 连拍，非 42MP RAW——预期管理；
- 仅操作本人合法持有设备；只发布补丁配方/工具，不发布索尼固件本体；全量备份永不上传公开网络。

## 6. 证据索引

- 今日扫描：`n3_extracted/av-cam.bin` 偏移 0x940818/0x9316AA/0x954CD3/0x961FA7/0x9C540F（IMX251 ImagerCtrl/DriveMode/Mode/FrameSize）；读出表 VA 0x63e2b550（46 条目）
- 今日工具：`a7_sensor_tables.py` / `a7_sensor_probe.py` / `a7_sensor_final.py` / `a7_sensor_results.txt`（Unicorn 读回 46/46）
- VM 参考：另一会话 `a7_vm_dynamic.py` / `a7_vm_gate.py` / `a7_unicorn_init_trace.py`（Thumb + 基址映射 + hook stub + STOP 哨兵风格）
- 本地资产：修改可行性路线图.md、GitHub调研与路线对比.md、installer-analysis 评估、capture-timing.txt、menu-feature-catalog.txt、a7_M1_inject.py、操作守则 v1.1
- 外部：bionz-x E0578/E0620/E0621（**离线分析 + Unicorn 验证，非实机**）；robinshie/Sony_A7M3 README；Himpq/Pilot README；GitHub API（ivica00、masterflai 等）