# 快充协议：PD / PPS / AVS / EPR / UFCS

> 充电宝的"快充能力"不是单一数字，而是一组协议的组合。搞清 USB PD 各档位、PPS 与 AVS 的区别、EPR 对线缆的要求，以及私有协议与融合快充 UFCS 的关系，才能设计出既高速又广兼容的产品。

---

## 1. USB Power Delivery 全景

USB PD 是当前充电宝快充的通用底座，分为标准功率范围（SPR）和扩展功率范围（EPR）。

### 固定 PDO（SPR）

- 固定电压：**5V / 9V / 15V / 20V**
- 最大电流 5A，最大功率 **100W**
- 经 USB CC 数据线协商；握手可在充电过程中重复进行
- 无 PD 的基础 USB-C：仅 5V、0.5–3A，最大 15W

### EPR 扩展功率范围（PD 3.1+）

- 新增固定电压：**28V / 36V / 48V**
- 上限 **48V @ 5A = 240W**
- **必须搭配 EPR 认证线缆**，普通线缆无法承载 >100W
- 主要面向显示器、工作站、工业设备，而非手机

### PPS 可编程电源（PD 3.0+）

- 电压步进 **20mV**，电流步进 **50mA**
- 范围约 **3.3V–21V**（取决于充电器；常见两档：5–16V 和 5–21V）
- **实时**跟踪电池电压/电流，可绕过设备内部稳压 → 减少发热
- 仍限 5A / 100W；为可选特性，非强制

### AVS 可调电压电源（PD 3.1 / 3.2）

- 电压步进 **100mV**（比 PPS 粗）
- SPR 范围 9–20V；EPR 范围最高 48V，最大 **240W**
- 属握手时调整（非实时）
- **PD 3.2 下，SPR 设备请求 ≥27W 时强制支持 AVS**（EPR 设备豁免）
- **iPhone 17 系列是首个采用 AVS 的手机**

### 协商模型与回退链

充电器与设备经 CC 线交换能力数据，设备请求特定电压/电流工作点。回退链为：

```text
AVS / PPS  →  固定 PD PDO（手机常见约 15–18W）
```

来源：[6 things you need to know to untangle the USB Power Delivery charging mess](https://www.androidauthority.com/usb-power-delivery-need-to-know-3602089/)（Android Authority / Robert Triggs，2025-09-30）。

---

## 2. AVS vs PD vs PPS：怎么区分

| 协议 | 调压方式 | 精度 | 定位 |
| --- | --- | --- | --- |
| PD 固定档 | 5V/9V/15V/20V 固定 | 档位跳变 | 通用基线 |
| PPS (PD3.0) | 实时动态调压调流 | 20mV / 50mA | 绕过稳压、降发热 |
| AVS (PD3.2) | 握手时调压 | 100mV | 兼顾精度与效率，iPhone 17 首用 |

要点：

- **AVS 属 USB-IF 官方 PD 3.2 标准，非私有协议**，可跨品牌兼容（区别于小米 HyperCharge / OPPO VOOC / 华为 SuperCharge）。
- iPhone 17 的 40W 充电器是首个主流 AVS 产品，**峰值可达 60W**。
- **PPS 与 AVS 预计长期共存**，而非彼此替代。

来源：[AVS vs. PD vs. PPS: What Charger Buyers Need to Know](https://www.zonsanpower.com/blog/what-is-AVS-and-avs-vs-pd-vs-pps-explained.html)（Zonsan Power，2025-09-20）。

---

## 3. 私有协议与 UFCS 融合快充

- **私有超级快充**：小米 90W 澎湃秒充（HyperCharge）、OPPO VOOC、华为 SuperCharge 等，速度快但跨品牌不兼容。
- **UFCS（融合快充）**：中国主导的开放融合快充标准，解决私有协议互不兼容问题。前述 CUKTECH 产品同时支持 **90W 私有 + 33W UFCS**，是"自家生态 + 跨品牌兼容"的典型双轨做法（见 [电池篇](battery-and-energy-density.md#代表案例cuktech-酷态科-15-号超级电能卡-air)）。

---

## 对产品的启发

- **快充基线能力**：充电宝应至少支持 **PD + PPS(5V–21V)**，覆盖最广的 Android 快充场景。
- **前瞻性引入 AVS**：支持 AVS 可解锁 iPhone 17 系列满速充电，是新品差异化点；当前 AVS 在充电宝中仍少见，普通 PD 应作为稳妥回退，早支持可抢占先机。
- **PPS 优先**：其实时调压可绕过设备内部稳压、减少发热，适合作为快充默认路径。
- **线缆要求要明确**：>100W 输出必须搭配 EPR 认证线缆，产品应明确标注线缆要求或随附合规线（如 240W 线）。
- **双轨兼容**：面向国内生态可同时支持私有超级快充 + 开放 UFCS，兼顾速度与广兼容。
