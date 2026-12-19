# USB 与 HUB

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [显示存储与高速](README.md) › 本页
> **素材来源**：`D:\ying\收费课件\课件\28.USB`、`29.USB-HUB`、`30.USB-POWR-P`，手册《USB 3.2相关规范》《ch340》《详解usb》《Elite STM32F1_V1.4_SCH》《Explorer STM32F4_V2.2_SCH》《usb20-hub》《IMX6ULL_ALPHA_V2.4(底板原理图)》《1478586372822（AN_SY6280）》。
> **本页范围**：USB2.0/3.x 差分对与速率识别、VBUS 限流、Type-C CC 与 PD 协商、CH340 串口桥、HUB 上下行端口与供电。

---

## 差分对、速率与编码

《USB 3.2相关规范》数据手册梳理了线路演进：USB 2.0 及以前用 1 对半双工 `D+/D-`，4 条内芯为 D+、D-、Vbus、GND；Mini/Micro 端子多 1 组 ID 脚用于判断 OTG 模式；USB 3.0 保留这 4 条，再加 `SSRX+、SSRX-、SSTX+、SSTX-` 与 `Gnd_Drain`，合计 9 条内芯，主控端用 USB 3.0 Type-A（4 个原接点位置不变、5 个新接点放后方）实现向下兼容。2014 年 8 月完成的 Type-C 规范不分主客端，24 支脚分成 A1–A12、B1–B12 共 12 组，同号脚线点对称，正反插都能连对。

| 版本 / 模式 | 数据传输率 | 编码 | 理论吞吐 | 出处 |
| :--- | ---: | :--- | ---: | :--- |
| USB 1.0 低速 / 全速 | 1.5Mbps / 12Mbps | 原素材未给出 | 原素材未给出 | 《USB 3.2相关规范》数据手册 |
| USB 2.0 | 480Mbps | 原素材未给出 | 实际约 32MB/s | 同上 |
| USB 3.0 / 3.1 Gen1 | 5Gbps | 8b/10b，损耗 20% | 4,096Mbps = 500MB/s | 同上 |
| USB 3.1 Gen2 | 10Gbps | 128b/132b，损耗约 3% | 9,552Mbps = 1,212MB/s | 同上 |
| USB 3.2 双通道 | 20Gbps | 2 条 Gen1/Gen2 通道 | 1,000MB/s 或 2,424MB/s | 同上 |

USB 3.2 于 2017 年 9 月 25 日由 USB 开发者论坛发表，沿用 SuperSpeed 物理层，靠 Type-C 里 2 套 SSTX/SSTR 同时跑双信道把 10Gbps 翻到 20Gbps；速度由链路里最慢的一环决定，要跑满 2,424MB/s 需要主控、设备、认证 USB 3.1 Gen2 Type-C 线材三者齐备（《USB 3.2相关规范》数据手册）。

USB2.0/3.0 差分对走 90Ω 特性阻抗属于通用工程约束，本页 28/29/30 专题的中间稿没有给出这个欧姆数，按「补充」标注，以器件手册和实测为准；知识库里 Quectel EC20 硬件设计手册写过「USB 走线周围需要包地处理，走 90Ω 的阻抗差分线」，可作旁证。D+/D- 用上拉电阻区分全速/低速设备同样是 USB 规范的通用做法，本页讲义未展开；`Elite STM32F1_V1.4_SCH` 原理图网表里能看到 4.7K、10K 上拉和 10R、120R 串联电阻，`Explorer STM32F4_V2.2_SCH` 里有 `220R,2.0A,0.05DCR` 的功率器件，具体哪一颗对应速度识别，原素材未给出。

```mermaid
flowchart LR
  U20["USB2.0 D+ D- 半双工"] --> U30["USB3.0 加 SSRX SSTX 9 芯"]
  U30 --> TC["Type-C 24 脚 12 组 正反插"]
  TC --> U32["USB3.2 双通道 20Gbps"]
  TC --> CC["CC 配置通道 侦测组态"]
  CC --> PD["USB PD 供电协商"]
```

## VBUS、限流与电源开关

《1478586372822（AN_SY6280）》数据手册是 Silergy SY6280 低损耗配电开关的应用笔记，专门给 USB 端口做过流与短路保护：输入 2.4V–5.5V，EN 高有效且不能悬空，限流由 ISET 脚对地电阻设定，`Ilim(A) = 6800 / Rset(ohm)`。

| SY6280 参数 | 数值 | 条件 |
| :--- | :--- | :--- |
| 输入电压 VIN | 2.4V–5.5V | 绝对最大 6V |
| 限流 ILIM | 0.75 / 1 / 1.25A（min/typ/max） | `RSET = 6.8kΩ` |
| 可设范围 ILIM | 0.4A – 2A | min/max 档 |
| 导通电阻 RDS(ON) | 80mΩ | VIN = 5V |
| UVLO 阈值 / 迟滞 | 2.3V / 0.1V | 输入欠压锁定 |
| EN 上升 / 下降阈值 | 2V / 0.8V | 高有效 |
| 开通 / 关断时间 | 120us / 10us | `RL=10Ω`，`CL=1uF` |
| 热关断 / 恢复 | 130°C / 110°C | 迟滞 20°C |
| 输出放电电阻 | 150Ω | 关断时 |
| ESD | 2kV HBM / 200V MM | 数据手册值 |
| 封装 | SOT23-5 | 型号 SY6280AAC |

输出端短路时限流折返 50%，VIN 到 GND 强烈建议放 10uF 陶瓷电容，防止热插拔时输入电压跌落、瞬态超过 6V 打坏内部电路；VBUS 走线尽量短宽、至少 2 盎司铜，输出电容靠近连接器，输入输出电容靠近芯片并接完整地平面（《1478586372822（AN_SY6280）》数据手册）。

## ESD 与共模电感

《usb20-hub》数据手册给的 SL2.1A 端口 ESD 能力是 ±4KV(HBM)。SY6280 是 2kV HBM / 200V MM，两者量级不同，前者是 HUB 数据口、后者是电源开关。`Elite STM32F1_V1.4_SCH` 与 `Explorer STM32F4_V2.2_SCH` 原理图的 USB 口附近有 0R、10R、120R、360R、510R 等串联/防护元件，共模电感的具体型号与阻抗曲线原素材未给出，按「补充」处理，选型以器件手册为准。

## Type-C 的 CC 引脚与 Rp/Rd

Type-C 的 12 组脚里，比 USB 3.0 多出 1 组 Vbus、用于侦测组态的 Configuration Channel（CC）以及 Sideband Use 通道；正向插入时 A1 出现在左上，反向插入时从左上起变成 B1–B12，靠线点对称实现无方向性（《USB 3.2相关规范》数据手册）。CC 上用 Rp（电源端上拉）与 Rd（设备端下拉）分压来判定插入方向、主从角色和供电能力，这套阻值表本页中间稿没有给出，原素材未给出；CC 引脚的具体编号、Rp/Rd 阻值、以及 Ra 的判定门限按「补充」标注，以 USB Type-C 规范和器件手册为准。

## CH340 串口桥

《ch340》数据手册：CH340 是 USB 总线转接芯片，实现 USB 转串口或 USB 转打印口，全速 USB 设备接口、兼容 USB V2.0，硬件全双工串口内置收发缓冲区，支持 50bps–2Mbps 波特率，支持 5V 和 3.3V 电源，提供 MODEM 联络信号 RTS、DTR、DCD、RI、DSR、CTS。加电平转换器件后可转 RS232、RS485、RS422；CH340R 支持 IrDA SIR，2400bps–115200bps。CH340C/N/K/E/X/B 内置时钟无需外部晶振，CH340B 还内置 EEPROM 配序列号。

| 订货型号 | 封装 | 说明 |
| :--- | :--- | :--- |
| CH340G | SOP-16 | 需外部晶振（《ch340》数据手册） |
| CH340C / CH340B | SOP-16 | 内置时钟，B 带 EEPROM |
| CH340N | SOP-8 | 内置时钟 |
| CH340K | ESSOP-10 | 带底板窄距 10 脚 |
| CH340E / CH340X | MSOP-10 | 0.50mm 间距 |
| CH340（SSOP-20） | SSOP-20 | 5.3mm 塑体宽度 |

`Elite STM32F1_V1.4_SCH` 原理图用的是 CH340G，网表里有 `CH340_D+`、`CH340_D-`、10uF、10K、4.7K 等外围元件；`Explorer STM32F4_V2.2_SCH` 里还有 4.7K 与 0.1uF 一类的去耦配置。

## HUB 上行下行端口与供电

《usb20-hub》数据手册是和芯润德 SL2.1A，4 端口 USB 2.0 高速 HUB 控制器，SOP16 封装，单 5V 供电、内部集成 5V 转 3.3V 与 1.8V，外部只需加滤波电容，自带复位电路。支持 USB2.0 高速 480Mbps、全速 12Mbps、低速 1.5Mbps，集成 12MHz 晶体振荡器与 `12MHz-to-480MHz` PLL，采用 Single Transaction Translator（STT）技术，支持自供电到总线供电的自动枚举切换，充电侧支持 BC1.2。

| 引脚 | 编号 | 定义 | 方向 |
| :--- | ---: | :--- | :--- |
| DP1–DP4 / DM1–DM4 | 1–8 | 下行口 1–4 的 USB DM/DP | 双向 |
| DM / DP | 9 / 10 | 上行口 USB DM/DP | 双向 |
| VDD5 | 11 | 5V 输入 | 电源 |
| GND | 12 | 芯片地 | 电源 |
| VDD33 / VDD18 | 13 / 14 | 内部 3.3V / 1.8V | 电源 |
| XOUT / XIN | 15 / 16 | 12MHz 晶振 PAD | 输出 / 输入 |

工作范围 VDD 4.0V / 典型 5.0V / 最大 5.25V，供电电流 IDD 50–120mA、挂起电流 2.5mA，外部晶振 12MHz±0.05%，环境温度 0–70°C，端口 ESD ±4KV(HBM)；手册建议用外部晶振更稳定，用内置晶体时 XI 接地（《usb20-hub》数据手册）。应用电路里 4 个下行口各挂 100uF/16V 电解电容，VDD33/VDD18 侧挂 10uF，晶振 12MHz。

`IMX6ULL_ALPHA_V2.4(底板原理图)` 给出了 HUB 落板的实际接法：上行 `USB_OTG2_DP/DN` 进 HUB，`HUB_DP1`–`HUB_DP4`、`HUB_DM1`–`HUB_DM4` 出 4 个下行 `USB_HOST`，差分线上串 22R 电阻（R99、R100 及每个下行口各一组），每个口配 10uF 电容（《IMX6ULL_ALPHA_V2.4(底板原理图)》数据手册）。22R 串联电阻是这套底板原理图里能直接读出的端接做法。

## USB PD 供电协商

《USB 3.2相关规范》数据手册提到 Power Delivery 规范让传输功率高达 100W，笔记本也能通过 USB 充电；SL2.1A 侧支持 BC1.2 充电协议（《usb20-hub》数据手册）。PD 的电压档位（5V/9V/15V/20V）、CC 上的 Rp 电流通告、以及协议报文时序，本页中间稿没有展开，原素材未给出，按「补充」处理，以 USB PD 规范和器件手册为准。

```mermaid
sequenceDiagram
  participant SRC as 供电端 Source
  participant CC as CC 配置通道
  participant SNK as 受电端 Sink
  SRC->>CC: 通过 Rp 上拉通告默认 5V 能力
  SNK->>CC: Rd 下拉检测到插入与方向
  CC->>SRC: 报告设备接入
  SRC->>SNK: 在 VBUS 输出 5V
  SNK->>CC: 请求更高电压功率档
  CC->>SRC: 转发协商请求
  SRC->>SNK: 调整 VBUS 并确认
```

电源路径上 SY6280 承担限流与短路保护，PD 协商提高电压后仍要靠这颗开关做过流防护（《1478586372822（AN_SY6280）》数据手册）。

---

[← 返回分类](README.md)　·　[↑ 知识库首页](../README.md)
