# Power Bank 技术资料库（Research）

> 面向充电宝 / 移动电源产品团队的结构化技术情报。每条资料都标注**来源链接、核心要点**和**对产品的启发**，便于选型、立项和内容营销时直接引用。

本目录汇总近期（2025–2026）全网公开的充电宝相关技术文章，按技术方向组织。所有数据均来自下方标注的公开来源，引用时请回溯原文核实，参数以厂商/标准组织官方口径为准。

## 目录导航

| 文件 | 方向 | 你能拿走什么 |
| --- | --- | --- |
| [battery-and-energy-density.md](battery-and-energy-density.md) | 电池技术 & 能量密度 | 半固态、硅碳负极、NMC/LFP/LTO 化学体系对比与选型逻辑 |
| [fast-charging-protocols.md](fast-charging-protocols.md) | 快充协议 | PD / PPS / AVS / EPR / UFCS / 私有协议全景与充电宝落地建议 |
| [fast-charging-compatibility-matrix.md](fast-charging-compatibility-matrix.md) | 快充实战兼容性 | 主流手机实测功率、充电宝 vs 墙充对比、UFCS 对国产手机的价值 |
| [gan-power-devices.md](gan-power-devices.md) | GaN 氮化镓 | GaN 物理特性、集成控制 IC、小型化高功率方案 |
| [safety-and-thermal.md](safety-and-thermal.md) | 安全 & 热管理 | 热失控防护、BMS、航空携带法规与合规分档 |
| [thermal-runaway-mechanisms.md](thermal-runaway-mechanisms.md) | 热失控机理与抑制 | TR 温度链、正极/负极热源、材料/结构抑制、PCM、预警（工程深度补充航空法规篇） |
| [wireless-charging-tech.md](wireless-charging-tech.md) | 无线充电 | Qi2 / Qi2.2 / MagSafe 技术原理、功率限制、磁吸赛道机会 |
| [emerging-tech-and-regulations.md](emerging-tech-and-regulations.md) | 新兴技术 & 法规 | 半固态量产、石墨烯实测、欧盟 2023/1542 强制合规 |
| [sodium-ion-batteries.md](sodium-ion-batteries.md) | 钠离子电池 | 175 Wh/kg CATL Naxtra、低温与安全优势、与锂电错位互补 |
| [bms-and-cell-balancing.md](bms-and-cell-balancing.md) | BMS 与电芯均衡 | 被动/主动均衡对比、AFE/电量计/保护、Kelvin 布局 |
| [charging-ic-and-buck-boost.md](charging-ic-and-buck-boost.md) | 充电 IC 与双向升降压 | 双向 buck-boost 控制器、单芯片 140W PD SOC、GaN 集成 |
| [sources.md](sources.md) | 来源索引 | 全部文章标题、日期、URL 清单 |

## 方向速览

```text
电池技术      从传统三元锂 → 硅碳负极 → 半固态，能量密度与安全并行演进
快充协议      PD 固定档 → PPS 实时调压 → AVS(PD3.2) 兼顾精度，iPhone 17 首用 AVS
快充实战      手机是瓶颈不是充电宝，190W 充手机不比 65W 快；UFCS 对国产手机关键
GaN 器件      宽禁带半导体，高效低热，是小型化高功率充电产品的核心
能量密度      硅碳负极 + 叠片工艺，以 Wh/L 为核心指标做便携形态下的容量最大化
安全与热管理  热失控是航空管控焦点，<100Wh 免批准，NTC 测温 + BMS 是合规基线
无线充电      Qi2 15W → Qi2.2 25W，磁吸对齐降发热；Talix 可做"磁吸+多口"错位竞争
新兴技术法规  半固态已量产(可穿刺不爆炸)、石墨烯主打低发热、欧盟 2027 强制可拆电芯
```

## 对 Talix 产品线的整体启发

结合 [Talix 全系技术分析](../talix-power-bank-technical-analysis.md)（140W/125W/100W），这批技术情报可支撑三类动作：

- **选型与立项**：高端便携型主攻硅碳负极 + 高集成 GaN 方案，在超薄机身内做大容量；安全长寿命型可评估 LFP。
- **快充能力对标**：以 PD + PPS(5V–21V) 为基线，前瞻性引入 AVS 抢占 iPhone 17 满速充电卖点。亚洲市场考虑 UFCS 支持（国产手机通用 PD 仅 18-27W，UFCS 可达 65W）。
- **营销话术纠偏**：190W 价值在笔记本 + 多口同充，不在"给手机充得更快"（手机是瓶颈，140W 和 65W 充手机速度相同）。
- **合规与安全叙事**：以 <100Wh 免批准阈值做主流 SKU 分档，用 NTC 测温 + BMS + 明确 Wh 标注构建航空场景下的安全信任。

## 维护说明

- 新增文章：在对应方向文件追加条目，并同步更新 [sources.md](sources.md)。
- 所有参数标注来源与日期；平台/标准变化后及时标记过期。
- 最后更新：2026-09-23（新增热失控机理、钠离子电池、BMS 与均衡、充电 IC 四个方向）。
