# 充电 IC 与双向 Buck-Boost（充电宝电源架构）

> 充电宝要"既能被充、又能对外快充"，核心是一颗**双向 buck-boost（升降压）电源芯片**。本篇讲现代充电宝电源架构如何向单芯片高集成方案收敛，以及它对 140W PD3.1 设计的意义。核实日期 2026-09-23。

---

## 1. 双向 Buck-Boost 控制器：以 Richtek RT6190 为例

充电宝的电芯电压（3–8 串，约 11–33V）和 USB-C 输出电压（5–48V）都在变，需要能双向升降压的架构。

- **输入 4.5–36V，输出可编程 3–36V**，双向工作（充电/放电由寄存器切换）。
- I²C 控制：可编程 CV/CC、开关频率 250 kHz–1 MHz、线缆压降补偿。
- 支持 **USB-PD 3.0 SPR 与 3.1 EPR（28V）**；峰值电流模式，CV 步进 12.5 mV、CC 9-bit 分辨率。
- 内置电荷泵可驱动低成本外部 N-MOSFET **以及 GaN FET**；RT6190 + GaN 参考设计做出紧凑 **140W** 方案。
- **不处理 USB-C CC 线**——需外配 TCPC（如 RT1718S）或带 CC 逻辑的 MCU。

依据（来源：[New Buck-Boost Controller Offers Versatile Solutions for USB-PD Fast Charging (AN073)](https://www.richtek.com/Design%20Support/Technical%20Document/AN073?sc_lang=en)，Richtek，无日期标注）。

**启发：** 一颗双向 buck-boost 控制器 + GaN FET 就能做紧凑 140W 双向 PD 充电宝，宽 4.5–36V 输入输出同时覆盖"给电芯充电"和"对外 EPR 输出"；但 **CC 线协商要单独加 TCPC/MCU**，这是电源与协议的分工边界。

---

## 2. 单芯片电源 SOC：BOM 收敛的趋势

充电宝设计正从"多芯片拼装"收敛到"单颗高集成双向 PD SOC"（集充放电管理 + 协议 + 保护于一体）。ChargerLAB 曾横评六款 140W PD3.1 电源 SOC，可见集成度趋势：

- **EPCMicro EPC3020**：双向 PD3.1 + 双 DC/DC + 4 路 PWM，应用效率 **>95%**，支持无限串联电芯（储能用途）。
- **Injoinic IP2366**：同步 buck-boost **仅需单电感**，支持 6 串、140W，I²C 上报充电电压/电流，4 颗指示 LED。
- **MERCHIP M12239**：支持 **3–8 串、3.3–28V** 输出，带 OVP/UVP/过充/过放/OTP；M12269 三口双向 140W，电压精度到 10 mV。
- **iSmartWare SW2505**：内嵌 ARM Cortex-M0（128K flash），12-bit ADC，集成 CV/CC 环 + NMOS 驱动 + OVP/UVP/OCP，支持 PD3.1/QC/UFCS。

依据（来源：[Innovating Power: Exploring Six 140W PD3.1 Power Bank PMICs](https://www.chargerlab.com/innovating-power-exploring-six-140w-pd3-1-power-bank-pmics/)，ChargerLAB，2023-09-14 —— 早于 2025–2026 窗口，但为充电宝专用 PMIC 工程参考，特此标注日期口径）。

**启发：**

- 现代 140W PD3.1 充电宝应优先选**单颗集成双向 buck-boost + 多协议 + 保护 + 显示驱动的电源 SOC**，显著降低 BOM 与板面积。
- 芯片支持的**串联电芯数（3–8S）与集成保护**决定单芯片方案能服务的电芯规模上限；超出就要走多芯片或分区设计。
- 电源效率 >95%（如 EPC3020）与 GaN 高效低热（见 [gan-power-devices.md](gan-power-devices.md)）叠加，是薄型大功率充电宝控温的基础。
