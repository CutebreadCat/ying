# 引脚修改与 IOMUX 变更记录

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [RK3588 平台设计](README.md) › 本页
> **本页范围**：一、版本与更新记录 ／ 二、变更条目 ／ 踩坑清单

---

## 一、版本与更新记录

### 文档身份

| 项目 | 内容 |
|:---|:---|
| 文档名 | RK_NVR_DEMO1_RK3588_LP4XD200P232SD8_V21_20211228_Modify_Notes_CN |
| 版本 | V2.1 |
| 作者 | Zhangdz |
| 审核 | Reviewer |
| 日期 | 2021-12-28 |
| 厂商 | 瑞芯微电子股份有限公司（Rockchip Electronics Co., Ltd.） |
| 文档类型 | 硬件技术文档，Copyright © 2021 |

### 更新记录

| 版本 | 修改人 | 修改日期 | 修改说明 | 备注 |
|:---|:---|:---|:---|:---|
| V1.0 | Zhangdz | 2021.09.24 | First edition for RK3588 | — |
| V2.0 | Zhangdz | 2021.12.08 | 该版本无效 | 临时发出，请删除 |
| V2.1 | Zhangdz | 2021.12.28 | 具体修改记录见正文 | 最新有效版本 |

> [!IMPORTANT]
> 之前临时发过 V2.0，无效版本请删除；V21_20211228 版本为最新参考图，其它版本一律忽略。

### 原理图版本说明

基于《RK_NVR_DEMO_RK3588_LP4XD200P232SD8_V10_20210924ZDZ.DSN》更新修改，最新版本为《RK_NVR_DEMO1_RK3588_LP4XD200P232SD8_V21_20211228.DSN》。

---

## 二、变更条目

### 2.1 RK3588 / RK806-1 原理图库更新

| 变更项 | 原设计 | 改后 | 影响 | 涉及引脚或网络 |
|:---|:---|:---|:---|:---|
| RK3588、RK806-1 原理图库 | 旧版库 | 更新，主要更新一些信息描述 | — | RK3588, RK806-1 |

### 2.2 DEMO 参考图规格更新

| 变更项 | 原设计 | 改后 | 影响 | 涉及引脚或网络 |
|:---|:---|:---|:---|:---|
| 显示输出规格 | 带 DP 转 VGA 功能 | 增加 MIPI DSI 转 HDMI 功能，删除 DP 转 VGA 功能 | 可实现 4 屏异显 | MIPI DSI, HDMI, DP, VGA |
| USB3.0 OTG0 接口 | USB3.0 OTG0 接口 | 更新为 TYPEC 接口（带 DP 功能） | — | USB3.0 OTG0, TYPEC, DP |

### 2.3 整体电源方案更新

| 变更项 | 原设计 | 改后 | 影响 | 涉及引脚或网络 |
|:---|:---|:---|:---|:---|
| 1 VCC5V0_SYS BUCK | 原 BUCK | 更新为 $3A$ BUCK，DEMO 默认先选 $3A$，实际项目外设 $3A$ 不够用则按外设情况选更大电流 BUCK | 提供给 5V 外设 | VCC5V0_SYS |
| 2 VCC4V0_SYS 电源 | 无（新增） | 增加 VCC4V0_SYS，规格 $8A$ BUCK | 提供给 RK806-1、RK860-2、RK860-3 等除 5V 以外 DCDC、LDO 输入端；请务必更新 | VCC4V0_SYS, RK806-1, RK860-2, RK860-3 |
| 3 RK806-1 默认上电时序 | 原上电时序 | BUCK1、BUCK4 改成默认上电，默认电压 $0.75V$，上电时序均为 Step5 | — | BUCK1, BUCK4, RK806-1 |
| 4 VDD_GPU / VDD_CPU_LIT AVS 调压 | AVS 调压电路 | 删除，改用 SPI 接口调压 | — | VDD_GPU, VDD_CPU_LIT, SPI |
| 5 编号 5（原资料文字层缺失） | 原图为一条改动项 | 原图文字层未保留，无法从上下文推断 | 查原原理图变更表第 5 项 | — |
| 6 VDD_VDENC 电源电容 | 原配置 | 增加一个 $22uF$ 电容 | 提升电源质量 | VDD_VDENC |
| 7 VDD_CPU_BIG1_MEM 供电 | 原供电路径 | 从 VDD_CPU_BIG1 电源取，中间增加一个磁珠隔离 | layout 时磁珠靠近 BUCK 放置 | VDD_CPU_BIG1_MEM, VDD_CPU_BIG1 |
| 8 VDD_CPU_BIG1_MEM 管脚电容 | 无 | 在 RK3588 VDD_CPU_BIG1_MEM 管脚处增加 C1083 电容 | — | C1083, VDD_CPU_BIG1_MEM |
| 9 上电时序控制 | 原时序 | VDD_CPU_BIG0、VDD_CPU_BIG1、VDD_NPU 上电时序改由 VCC_3V3 控制，分压电阻采用 $100K$ 对 $120K$ | — | VDD_CPU_BIG0, VDD_CPU_BIG1, VDD_NPU, VCC_3V3 |
| 10 各路电源去耦 | 原配置 | VDD_CPU_BIG0、VDD_CPU_BIG1、VDD_CPU_LIT、VDD_GPU、VDD_NPU 各增加一个 $22uF$ 电容 | 改善纹波；PCB Layout 尽量靠近 RK3588，电源和地换层过孔各保证 3 个以上 0503 过孔，降低阻抗、最大化电容作用 | VDD_CPU_BIG0, VDD_CPU_BIG1, VDD_CPU_LIT, VDD_GPU, VDD_NPU |
| 11 BUCK 输出电容 | 两个 $22uF$ | VDD_GPU、VDD_NPU 的 BUCK 输出电容更新为 $47uF$ | 提升电源质量 | VDD_GPU, VDD_NPU |
| 12 RK806-1 VCCA 供电 | 经 $2.2ohm$ 电阻供电 | 删除 $2.2ohm$ 电阻，改由 VCC4V0_SYS 直接供电 | — | VCCA, VCC4V0_SYS, RK806-1 |
| 13 RK806-1 输入防护 | 无 TVS | 输入电源增加一个 TVS 管 | 加强抗静电浪涌能力 | RK806-1 |
| 14 NLDO 输出电容 | 原容值 | 更新为 $2.2uF$ | — | NLDO |
| 15 SW1~SW4 预留 RC | 预留 RC 电路 | 删除 | — | SW1, SW2, SW3, SW4 |
| 16 VCC_CPU_BIG0 / BIG1 合并 | 各自独立 | 预留合并 | 只适合低负载应用 | VCC_CPU_BIG0, VCC_CPU_BIG1 |
| 17 L2200 / L2201 / L2202 | 原值 | 更新为 $0.22uH$，封装 322512 | — | L2200, L2201, L2202 |
| 18 VDD_DDR 远端反馈 | 原反馈方式 | 启用远端反馈，R2113 更新为 $100ohm$ 阻值 | — | VDD_DDR, R2113 |
| 19 RK806 LDO 电源分配 | 只适配本参考图所用接口 | 在参考图上增加其它接口功能时，RK806 LDO 分配需重新评估 | 否则新增功能可能超过 LDO 所能提供的最大电流 | RK806 LDO |

电源方案的变更结构：

```mermaid
flowchart LR
    V5["VCC5V0_SYS 3A BUCK"] -->|供给 5V 外设| PERI["5V 外设设备"]
    V4["VCC4V0_SYS 8A BUCK 新增"] --> PMIC["RK806-1 RK860-2 RK860-3"]
    V4 -->|直接供电 删 2.2ohm 电阻| VCCA["RK806-1 VCCA"]
    PMIC --> DECOUP["BIG0 BIG1 LIT GPU NPU 各加 22uF"]
    BIG1["VDD_CPU_BIG1"] -->|磁珠隔离 靠近 BUCK| MEM["VDD_CPU_BIG1_MEM 加 C1083"]
    DDR["VDD_DDR"] -->|R2113 100ohm 远端反馈| FB["BUCK 反馈"]
    SPI["SPI 接口调压"] --> GPU["VDD_GPU VDD_CPU_LIT"]
```

### 2.4 I2C 总线更新

| 变更项 | 原设计 | 改后 | 影响 | 涉及引脚或网络 |
|:---|:---|:---|:---|:---|
| 1 I2C6 M0 总线外设 | 原外设 | 新增加 CC 芯片，即 FUSB302BMPX 设备 | — | I2C6 M0, FUSB302BMPX |
| 2 I2C6 M0 总线外设 | 原外设 | 新增加 MIPI 转 HDMI 芯片 IT6161 设备 | — | I2C6 M0, IT6161 |

### 2.5 GPIO 分配更新

| 变更项 | 原设计 | 改后 | 影响 | 涉及引脚或网络 |
|:---|:---|:---|:---|:---|
| 1 DP0 HPDIN IO 复用 | 分配给 DP0 HPDIN | DP0 转 VGA 功能删除后，该 IO 改分配给 USB CC 芯片当 INT | 该 IO 需要配置成输入上拉 | DP0 HPDIN, USB CC INT |
| 2 SBU 引脚 GPIO | 原分配 | TYPEC0_SBU1_DC、TYPEC0_SBU2_DC 分配两个 GPIO | 两个 GPIO，编号按结构图判断 | TYPEC0_SBU1_DC, TYPEC0_SBU2_DC |
| 3 IT6161 复位/INT GPIO | 新增芯片，未分配 | 复位控制和 INT 分配两个 GPIO | 两个 GPIO，编号按结构图判断 | IT6161, 复位控制, INT |

需要改的 GPIO 分两类。能确定功能的直接改设备树：DP0 HPDIN 让给 USB CC 芯片做 INT，该 IO 要配成输入上拉；FUSB302BMPX 挂 I2C6_M0，IT6161 也挂在同一条总线上。

需要具体编号的两项（TYPEC0 的 SBU 两脚、IT6161 的复位与 INT）原资料只给了图，文字层没保留编号。做法是在原原理图变更表里查到编号，再核对 IOMUX 表确认该脚没有被其它功能占用。GPIO 编号猜错不会报错，表现为功能时好时坏，排查成本很高。

GPIO / IOMUX 的重分配去向：

```mermaid
flowchart LR
    DEL["DP 转 VGA 功能删除"] --> IO["DP0 HPDIN IO"]
    IO -->|改作 USB CC 芯片 INT 需输入上拉| CC["USB CC 芯片"]
    SBU["TYPEC0_SBU1_DC 与 TYPEC0_SBU2_DC"] --> G1["两个 GPIO 编号按结构图判断"]
    IT["IT6161 复位控制 与 INT"] --> G2["两个 GPIO 编号按结构图判断"]
    I2C["I2C6 M0"] --> FUSB["FUSB302BMPX"]
    I2C --> IT6161["IT6161"]
```

### 2.6 其它点更新

| 变更项 | 原设计 | 改后 | 影响 | 涉及引脚或网络 |
|:---|:---|:---|:---|:---|
| 1 C1300 电容 | 原容值 | 更新为 $1uF$ 电容 | 改善 EMMCIO_1V8 纹波 | C1300, EMMCIO_1V8 |
| 2 TYPEC0 接口 | 原接口 | 更新接完整的 TYPE 接口 | 可支持 DP 输出功能 | TYPEC0, DP |
| 3 MIPI DPHY1 TX | 无 | 增加 MIPI DPHY1 TX 输出，转 HDMI | — | MIPI DPHY1 TX, HDMI |
| 4 TYPEC 电路 | 无 | 增加 TYPEC 电路 | — | TYPEC |
| 5 eMMC CLK 电容 | 无 | 在 eMMC 颗粒端 CLK 管脚处增加一个 $10pF$ 电容 | layout 时必须靠近 Pin M6 管脚 | eMMC CLK, Pin M6 |
| 6 HPD 电路 | HDMIO TX HPD、HDMI1 TX HPD 原电路 | 电路更新 | 加强兼容性，请务必修改；具体拓扑按结构图判断 | HDMIO TX HPD, HDMI1 TX HPD |
| 7 IT6563 CEC 管脚 | 原配置 | DP 转 HDMI2.0 芯片 IT6563 的 CEC 管脚更新为上拉 | — | IT6563, CEC |
| 8 DP 转 HDMI 芯片 HPD | 原配置 | 预留转接芯片的 HPD 常拉高，HDMI 接口的 HPD 提供给 RK3588 | — | HPD, HDMI, RK3588 |
| 9 GMAC TXCLK 预留电容 | 无 | GMAC0_TXCLK、GMAC1_TXCLK 在 PHY 管脚增加预留 $3pF$ 电容 | layout 时必须靠近 Pin20 管脚 | GMAC0_TXCLK, GMAC1_TXCLK, Pin20 |
| 10 HW_ID | 原值 | 更新为 AD Value = 3754，版本 V2.1 | — | HW_ID |
| 11 VDD_DDR 采样电阻 | 原值 | Power-test VDD_DDR 采样电阻值更新为 $0.01ohm$ $1\%$ | — | VDD_DDR, Power-test |
| 12 GMAC0 TX 串阻 | 串接 $22ohm$ 电阻 | 更新为 $0ohm$ | — | GMAC0 TX |
| 13 GMAC1 TX 串阻 | 串接 $22ohm$ 电阻 | 更新为 $0ohm$ | — | GMAC1 TX |
| 14 HDMI TX DDC SDA | 原电平转换电路 | HDMI0 / HDMI1 TX DDC 的 SDA 电平转换电路更新 | 改善时序，务必更新；具体电路按结构图判断 | HDMI0 TX DDC SDA, HDMI1 TX DDC SDA |
| 15 RS485 上拉 | 原上拉电阻 | 增加一个二极管 | 防止漏电 | RS485 |
| 16 MIPI 转 HDMI 伴音 | 无 | 需要伴音则增加 I2S 或 SPDIF，因 IO 分配问题这里使用 SPDIF | PCIE30X4_CLKREQn_M1_L 默认先不支持；需要该功能时 SPDIF 要重新分配 | MIPI 转 HDMI, I2S, SPDIF, PCIE30X4_CLKREQn_M1_L |

---

## 踩坑清单

> [!IMPORTANT]
> **版本别用错**：V2.0 无效、请删除；只有 V21_20211228 是最新参考图，其它版本忽略。HW_ID 已改为 AD Value = 3754 / V2.1。

> [!CAUTION]
> **务必更新项**：VCC4V0_SYS $8A$ BUCK；HDMIO TX HPD 与 HDMI1 TX HPD 电路；HDMI0 / HDMI1 TX DDC 的 SDA 电平转换电路。原文都写了"请务必修改 / 务必更新"。

> [!WARNING]
> **Layout 强制位置**：eMMC CLK 的 $10pF$ 电容必须靠近 Pin M6；GMAC0_TXCLK / GMAC1_TXCLK 的 $3pF$ 电容必须靠近 Pin20；各路 $22uF$ 去耦尽量靠近 RK3588 且电源、地换层过孔各 3 个以上 0503；VDD_CPU_BIG1_MEM 的隔离磁珠靠近 BUCK 放。

> [!CAUTION]
> **容量与低负载约束**：VCC5V0_SYS 默认 $3A$，外设不够就换更大电流 BUCK；VCC_CPU_BIG0 / BIG1 预留合并只适合低负载应用；RK806 LDO 分配只适配本参考图接口，加接口前要重评，否则可能超过 LDO 最大电流。

> [!WARNING]
> **IO 冲突**：伴音占用 SPDIF 后，PCIE30X4_CLKREQn_M1_L 默认不支持，要用该功能就得重新分配 SPDIF；DP0 HPDIN 改作 USB CC 芯片 INT 后，该 IO 要配成输入上拉。

> [!TIP]
> **图示缺失处**：2.3 编号 5、2.5 的两组 GPIO 编号、2.6 的 HPD 电路与 SDA 电平转换电路细节都在原 PDF 截图里，抽取文字层没有，改板时回按结构图判断。

---

---

[← 返回RK3588 平台设计](README.md)　·　[↑ 知识库首页](../README.md)
