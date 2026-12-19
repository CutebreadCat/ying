# DDR / LPDDR4X / LPDDR5

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [RK3588 平台设计](README.md) › 本页
> **本页范围**：DDR / LPDDR4X / LPDDR5

---

## DDR / LPDDR4X / LPDDR5

### 设计要点

- DDR 控制器兼容 LPDDR4 / LPDDR4X / LPDDR5（JEDEC SDRAM 标准接口），64bits 数据总线宽度由 4 个 16bits 通道组成，每通道最大寻址 8GB，4 通道总容量可达 32GB。两个 16bits 组成一个 32bits 通道，CH0 / CH1 不能采用不同容量的颗粒配置（如 4GB+2GB）。支持 Power Down / Self Refresh，具有动态 PVT 补偿的可编程输出和 ODT 阻抗调整。
- 原理图与参考设计图一致，包含电源去耦电容。DQ / CA 顺序全部不支持对调，必须按参考图分配。DDR PHY ZQ 必须接 240Ω 1% 到 VDDQ_DDR_S0 电源；颗粒 ZQ 同样 240Ω 1% 到 VDDQ_DDR_S0；LPDDR4/4x 颗粒 ODT_CA 必须接 10Kohm 5% 到 VDD2_DDR_S3。
- 内置 Retention 功能：DDR 进入自刷新期间，控制器端 DDR_CH_VDDQ_CKE 电源脚需保持供电，其它电源可关闭；DDR 颗粒的 VDDQ 电源在 tCKELCK 关闭 5ns 后也可以关闭，其它电源不能关。
- LPDDR5 引入 WCK 时钟，双工作时钟：CK_t / CK_c 控制命令地址操作，WCK_t / WCK_c 可为 CK 频率的 2 倍或 4 倍；Write 时 WCK 既是时钟也是 Write data strobe，Read 时 WCK 是 DQ 和 RDQS 的时钟，RDQS 为 Read data strobe。RK3588 运行 LPDDR5 时支持 DVFSC Mode，在 VDD2L(0.9V) 与 VDD2H(1.05V) 之间切换，高频用 VDD2H / 低频用 VDD2L。
- 拓扑：LPDDR4/4x 与 LPDDR5 在 2 颗 32bit 时 DQ / CA 均采用点对点拓扑；颗粒 DQ / CLK / CMD / CA 都支持 ODT，全部点对点连接即可。两颗 32 bit 颗粒的点对点拓扑如下：

```mermaid
flowchart LR
    SOC["RK3588 DDR 控制器"] -->|"DQ 32bit + DQS"| P0["颗粒 0"]
    SOC -->|"DQ 32bit + DQS"| P1["颗粒 1"]
    SOC -->|"CA / CLK 点对点"| P0
    SOC -->|"CA / CLK 点对点"| P1
    P0 -->|"ODT"| BUS["片上终端匹配"]
    P1 --> BUS
```

点对点不需要 T 分支，CA 与 DQ 都直连。颗粒侧的 DQ / CLK / CMD / CA 全部支持 ODT，打开即可，不需要外加并联端接电阻。两颗颗粒的 DQ 组要等长；时钟与 DQS 单独包地。
- 兼容模板《RK3588_Template_LP4XD200P232SD10H1_4266MHz》按实际物料选电路：贴 LPDDR4 颗粒时只贴 R3811 / R3808 不贴；贴 LPDDR4x 颗粒时只贴 R3808 / R3811 不贴。兼容模板靠两颗电阻的贴装组合区分颗粒类型：

| 颗粒类型 | 贴装 R3811 | 贴装 R3808 |
| :--- | :--- | :--- |
| LPDDR4 | 贴 | 不贴 |
| LPDDR4X | 不贴 | 贴 |

这两颗电阻选的是不同的电源域。打样前按实际 BOM 确认贴装状态，贴错长度同的板子上电表现是 DDR 训练不过，而且不会报错到具体颗粒，排查很费时间。
- 各类型 DRAM 上电时序参考 JEDEC 标准；DDR 上电顺序按 JEDEC 通用要求整理，具体时间参数查对应颗粒数据书：

```mermaid
sequenceDiagram
    participant P as PMIC
    participant D as DDR 颗粒
    participant C as RK3588
    P->>D: VDD1 先上电
    P->>D: VDD2 随后上电
    P->>D: VDDQ 上电
    Note over D: 各路电源稳定后
    C->>D: 释放 RESET_n
    C->>D: 提供 CKE / CK
    D-->>C: 进入初始化与训练
```

三条硬约束：电源之间不能倒挂（后一级不先于前一级）；RESET_n 必须在所有电源稳定后释放；CKE / CK 在复位释放之后才给。Retention 模式下顺序反过来——颗粒 VDDQ 可以在 CKE 关闭 5 ns 后关掉，其余电源要保留，控制器侧 DDR_CH_VDDQ_CKE 必须一直供电。DDR / eMMC / SPI Flash 支持列表分别见《Rockchip_Support_List_DDR》《RKeMMCSupportList》《RK_SpiNor_and_SLC_Nand_SupportList》，均可在 redmine 平台下载，原文注明「文档暂未完成，发布后附上地址」。
- PCB 设计要求：DDR 接口速率 ≥4266Mbps，10 层 HDI 板性能优于 8 层通孔板，LPDDR5 模板为 10 层 HDI；强烈建议使用 RK 提供的 DDR 模板与对应 DDR 固件，自行设计需仿真优化后再发板。阻抗与等长数值集中在「PCB 叠层与布局布线」章。

### 查表 / 速查表

**DDR PHY 电源电压（表：DDR PHY Power，Typ 值）**

| 电源 | LPDDR4/4x | LPDDR5 |
| :--- | :--- | :--- |
| DDR_CH0/1_PLL_DVDD | 0.75V~0.85V | 0.75V~0.85V |
| DDR_CH0/1_PLL_AVDD1V8 | 1.8V | 1.8V |
| DDR_CH0/1_VDD_MIF | 0.75V~0.85V | 0.75V~0.85V |
| DDR_CH0/1_VDD | 0.75V~0.85V | 0.75V~0.85V |
| DDR_CH0/1_VDDQ | 0.6V | 0.5V |
| DDR_CH0/1_VDDQ_CK | 0.6V | 0.5V |
| DDR_CH0/1_VDDQ_CKE | 1.1V | 1.05V |

**DRAM 颗粒电源电压（Typ 值）**

| 电源 | LPDDR4 | LPDDR4x | LPDDR5 |
| :--- | :--- | :--- | :--- |
| VDD1（Core Power1）| 1.8V | 1.8V | 1.8V |
| VDD2 / VDD2H（Core Power2 与 CA）| VDD2=1.1V | VDD2=1.1V | VDD2H=1.05V |
| VDD2L | / | / | 0.9V |
| VDDQ（I/O Buffer）| 1.1V | 0.6V | 0.5V |

**DDR PHY I/O Map 差异（表 2-5，按 CH0/CH1 的 A/B/C/D 四个 16bit 子通道展开）**

| 信号组 | LPDDR4/4x | LPDDR5 |
| :--- | :--- | :--- |
| DDR_CHx_DQ[15:0] | 同名 | 同名 |
| DDR_CHx_WCK0P/N / WCK1P/N | / （无）| DDR_CHx_WCK0P/N / WCK1P/N |
| DDR_CHx_DQS0/1P/N / DM0/1 | 同名 | 同名 |
| DDR_CHx_A[6:0] / CK / CKB / ZQ / RESET | 同名 | 同名 |
| DDR_CHx_LP4/4X_CS0/CS1 | 有 | / （无）|
| DDR_CHx_LP4/4X_CKE0/1（复用脚）| DDR_CHx_LP4/4X_CKE0/1_A | DDR_CHx_LP5_CS0/1_A |

> [!CAUTION]
> DDR PHY 供电共两个通道 / 每通道各 6 个电源：DDR_CH0/1_PLL_DVDD / DDR_CH0/1_PLL_AVDD1V8 / DDR_CH0/1_VDD_MIF / DDR_CH0/1_VDDQ_CKE / DDR_CH0/1_VDDQ_CK / DDR_CH0/1_VDDQ。LPDDR4/4X 与 LPDDR5 的 VDDQ / VDDQ_CK / VDDQ_CKE 典型值不同，物料变更后必须同步改 PMIC FB 分压电阻。

---

---

[← 返回RK3588 平台设计](README.md)　·　[↑ 知识库首页](../README.md)
