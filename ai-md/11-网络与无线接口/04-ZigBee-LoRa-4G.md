# ZigBee、LoRa 与 4G

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [11-网络与无线接口](README.md) › 本页
> **素材来源**：`D:\ying\收费课件\课件\50.ZIGBEE`、`51.LORA`、`52.4G电路全解`，《CC2530 数据手册》《CC2530 中文数据手册完全版》《ATK-MW1278D 模块用户手册》《Quectel EC20 硬件设计手册》等。
> **本页范围**：CC2530 射频前端与电源、LoRa 模块 SPI 与天线、4G 模块供电峰值电流、SIM 卡 ESD 与走线、MiniPCIe 接口定义、天线阻抗与射频净空。

---

## 1. CC2530 射频前端与电源

`50.ZIGBEE` 下的课程讲义《ti-zigbee设计培训》正文只给出一个 21ic 视频链接，没有电路参数，这一页的量化数值都落在数据手册里。CC2530 是面向 IEEE 802.15.4、ZigBee 与 RF4CE 的 SoC，片内是增强型 8051 MCU 加 2.4 GHz RF 收发器，Flash 有 F32/F64/F128/F256 四档，配 8 KB RAM（《CC2530 数据手册》）。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| 射频 | 2.4 GHz，符合 IEEE 802.15.4 | 《CC2530 数据手册》 |
| 可编程输出功率 | 最高 4.5 dBm | 《CC2530 数据手册》 |
| 供电范围 | 2 V ~ 3.6 V | 《CC2530 数据手册》 |
| RX 电流（CPU 空闲） | 24 mA | 《CC2530 数据手册》 |
| TX 电流（1 dBm，CPU 空闲） | 29 mA | 《CC2530 数据手册》 |
| PM1（4 µs 唤醒） | 0.2 mA | 《CC2530 数据手册》 |
| GPIO 驱动 | 19 × 4 mA 与 2 × 20 mA | 《CC2530 数据手册》 |
| 封装 | 6 mm × 6 mm QFN40 | 《CC2530 数据手册》 |
| 外设 | 12 位 8 通道 ADC、2 个 USART | 《CC2530 数据手册》 |
| 电源管理 | PM0 ~ PM3，上电复位与布朗输出探测器 | 《CC2530 中文数据手册》 |

射频前端在 `tidr231.pdf` 的 CC2530EM Discrete 参考设计里能看到具体网络：RF_P、RF_N 与 CC2530_TX_REDES 组成差分收发与巴伦匹配，晶振用 `X_32.000/10/15/30/16`（32 MHz）与 `X_32.768/20/50/40/12`（32.768 kHz）。

| 参考设计元件 | 数值 / 型号 | 出处 |
| :--- | :--- | :--- |
| 主晶振 | X_32.000/10/15/30/16 | 《tidr231 参考设计》 |
| 睡眠晶振 | X_32.768/20/50/40/12 | 《tidr231 参考设计》 |
| RF 网络 | RF_P / RF_N / CC2530_TX_REDES | 《tidr231 参考设计》 |
| 匹配电容 | C_2P2 / C_18P / C_27P / C_15P / C_1P0 / C_220P，0402 NP0 | 《tidr231 参考设计》 |

模块侧 `cc2530_module.pdf` 给的是 3.3 V 供电，J1/J2 为 2.54 mm 双排针，引出 P0.0~P0.7 与 P1.0~P1.7，包含 ADIN0/1、RXD/TXD/CTS/RTS、LCD 控制脚与 JTAG_VCC；射频部分写「通过 2.4G 频段进行通信，该模块使用棒状天线或陶瓷天线」（《CC2530 模块资料》）。`swru208b.pdf` 本次未抽取文字稿，天线尺寸与匹配数值原素材未给出。

## 2. LoRa 模块的接口与天线

ATK-MW1278D 是正点原子的远距离 LoRa 无线串口模块，射频部分采用 ISM 频段 SX1278 扩频芯片（《ATK-MW1278D 模块用户手册》）。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| 芯片 | SX1278，LoRa 扩频 | 《ATK-MW1278D 模块用户手册》 |
| 工作频率 | 410 MHz ~ 441 MHz，1 MHz 步进 32 信道，默认 433 MHz | 《ATK-MW1278D 模块用户手册》 |
| 发射功率 | 最大 20 dBm（约 100 mW），4 级可调 | 《ATK-MW1278D 模块用户手册》 |
| 接收灵敏度 | -136 dBm @ 0.3 Kbps | 《ATK-MW1278D 模块用户手册》 |
| 距离测试条件 | 晴朗空旷 / 20 dBm / 空中速率 2.4 Kbps / 天线增益 3 dBi | 《ATK-MW1278D 模块用户手册》 |
| 供电 | 3.3 V ~ 5 V，通信电平 3.3 V | 《ATK-MW1278D 模块用户手册》 |
| 发射电流 | 118 mA @ 5 V（20 dBm） | 《ATK-MW1278D 模块用户手册》 |
| 接收电流 | 17 mA @ 5 V，最低 2.3 µA @ 5 V（模式 2 + 2S 唤醒） | 《ATK-MW1278D 模块用户手册》 |
| 天线形式 | SMA 天线 | 《ATK-MW1278D 模块用户手册》 |

模块通过 6 个 2.54 mm 排针对外连接，走的是 UART 而不是直接暴露 SX1278 的 SPI 脚。

| 序号 | 名称 | 说明 | 出处 |
| :--- | :--- | :--- | :--- |
| 1 | MD0 | 运行时高电平进配置模式，上电与 AUX 配合进固件升级，内部下拉 | 《ATK-MW1278D 模块用户手册》 |
| 2 | AUX | 指示工作状态、唤醒外部控制器，内部下拉 | 《ATK-MW1278D 模块用户手册》 |
| 3 / 4 | RXD / TXD | UART 接收 / 发送 | 《ATK-MW1278D 模块用户手册》 |
| 5 / 6 | GND / VCC | 电源地 / 3.3 V ~ 5 V | 《ATK-MW1278D 模块用户手册》 |

参数用 AT 指令配置，指令表里有 `AT`、`AT+MODEL`、`AT+CGMR`、`ATE`、`AT+RESET`、`AT+FLASH`、`AT+DEFAULT`、`AT+ADDR`、`AT+TPOWER`（《ATK-MW1278D 模块用户手册》）。《ATK-MW1278D 模块使用说明 V1.3》列了模块与 MiniSTM32F103、精英 F103、战舰 F103、探索者 F407 开发板 ATK MODULE 接口的接线，VCC 一栏写 3.3V/5V。

> [!NOTE]
> 补充，以器件手册为准：SX1278 这类扩频收发器在芯片级一般由 MCU 经 SPI 配置寄存器，ATK-MW1278D 把这套配置封装成 AT 指令，用户侧只剩 UART、MD0 与 AUX。芯片 SPI 接线、寄存器地址与空中速率配置表在本次抽取的文字稿里原素材未给出，做裸芯片设计时以器件手册为准。

## 3. 4G 模块供电峰值电流

EC20 R2.0 的供电参数分两层：手册给的电压范围，参考设计给的电流能力。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| VBAT 电压范围 | 3.3 V ~ 4.3 V | 《EC20 R2.0 硬件设计手册》 |
| 典型供电电压 | 3.8 V | 《EC20 R2.0 硬件设计手册》 |
| VBAT 额定输出能力 | 需满足 2.0 A | 《EC20 R2.0 参考设计手册》 |
| VBAT 走线 | 星型结构连到 VBAT_BB 与 VBAT_RF | 《EC20 R2.0 参考设计手册》 |
| 输入 > 7 V | DC-DC 转 5 V，再 LDO 生成 3.8 V 与 1.8 V | 《EC20 R2.0 参考设计手册》 |
| 输入 < 5 V | LDO 产 3.8 V，VBAT = (R302/R303+1)×1.24 = 3.88 V | 《EC20 R2.0 参考设计手册》 |
| LDO 负载电流 | 推荐不小于 10 mA | 《EC20 R2.0 参考设计手册》 |
| 电源电容组 | 100 µF / 100 nF / 33 pF / 10 pF / 4.7 µF / 1 µF / 470 µF | 《EC20 R2.0 参考设计手册》 |
| 电源防护 | TVS D301，稳压器 SGM2019-ADJYN5G/TR | 《EC20 R2.0 参考设计手册》 |

2.0 A 对应 LTE 突发发射时的电流抬升，手册里另有「图 7 突发传输电源要求」和「减少电压跌落」小节（《EC20 R2.0 硬件设计手册》）。发射功率按制式分档，GSM900 为 Class 4（33 dBm ± 2 dB），DCS1800 为 Class 1（30 dBm ± 2 dB），LTE-FDD 与 LTE-TDD 都是 Class 3（23 dBm ± 2 dB），LTE 最大支持 non-CA CAT4、1.4 ~ 20 MHz 射频带宽（《EC20 R2.0 硬件设计手册》）。

```mermaid
flowchart TD
  IN["DC 输入"] --> P["DC-DC 转 5 V 或 LDO 直供"]
  P --> LDO38["LDO 3.8 V / 3.88 V"]
  LDO38 --> VBAT["VBAT 星型走线 2.0 A"]
  VBAT --> BBRF["VBAT_BB / VBAT_RF"]
  LDO38 --> MOD["EC20 模块"]
  VBAT --> MOD
```

## 4. SIM 卡 ESD 与走线

USIM 接口支持 1.8 V 与 3 V 卡（《EC20 R2.0 硬件设计手册》），Mini PCIe-C 版本写 1.8 V 和 3.0 V（《EC20 R2.1 Mini PCIe-C 硬件设计手册》）。参考设计里 USIM 的六根信号分别是 USIM_GND（10）、USIM_PRESENCE（13）、USIM_VDD（14）、USIM_DATA（15）、USIM_CLK（16）、USIM_RST（17），复位 RESET_N（20）与开机 PWRKEY（21）另列（《EC20 R2.0 参考设计手册》）。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| SIM 电源 | 1.8 V / 3 V（MiniPCIe 版 1.8 V / 3.0 V） | 《EC20 R2.0 硬件设计手册》 |
| SIM 信号 | USIM_VDD / CLK / DATA / RST / GND / PRESENCE | 《EC20 R2.0 参考设计手册》 |
| 卡座参考电路 | 8-PIN 与 6-PIN 两版（图 17 / 图 18） | 《EC20 R2.0 硬件设计手册》 |
| SIM 侧去耦 | 33 pF / 10 pF / 1 µF / 4.7 µF / 100 nF | 《EC20 R2.0 参考设计手册》 |
| ESD | 表 37 ESD 性能参数，25 ºC / 45 % 湿度 | 《EC20 R2.0 硬件设计手册》 |
| SIM 走线长度 | 原素材未给出 | 《EC20 R2.0 硬件设计手册》 |

> [!TIP]
> 补充，以器件手册为准：SIM 卡座紧靠模块摆放，CLK 与 DATA 上串小电阻并配 pF 级对地电容抑制过冲与 ESD，卡座金属壳接地。《SIM 卡连接器 SMN-303 规格书》与 `MiniPCIe-C_SCH_V2.01.pdf` 本次未抽取文字稿，串联阻值、ESD 器件型号与走线长度约束原素材未给出，以器件手册为准。参考设计另注明管脚 73~84 为内部使用，PCB 该位置做禁铺处理。

## 5. MiniPCIe 接口定义

EC20 R2.1 Mini PCIe-C 用标准 Mini PCI Express 52-pin 接口，外形 (51.0 ± 0.15) mm × (30.0 ± 0.15) mm × (4.9 ± 0.2) mm（《EC20 R2.1 Mini PCIe-C 硬件设计手册》）。

| 引脚号 | 标准名 / 模块名 | I/O | 功能 | 出处 |
| :--- | :--- | :--- | :--- | :--- |
| 2 / 24 | 3.3Vaux / VBAT | PI | 3.3 V ~ 3.6 V 电源输入 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 8 | UIM_PWR / USIM_VDD | PO | (U)SIM 卡供电 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 10 | UIM_DATA / USIM_DATA | IO | (U)SIM 数据 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 11 | REFCLK- / VDD_EXT | PO | 1.8 V 输出电源 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 12 / 14 | UIM_CLK / USIM_CLK、UIM_RESET / USIM_RST | DO | SIM 时钟 / 复位 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 19 | RESERVED / WAKEUP_IN | DI | 低电平允许睡眠，内部下拉 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 20 | W_DISABLE# | DI | 飞行模式，低有效，内部上拉 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 22 | PERST# | DI | 复位，低有效，内部上拉 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |
| 23 / 25 | PERn0 / UART_RXD、PERp0 / UART_RTS | DI / DO | 串口收发 | 《EC20 R2.1 Mini PCIe-C 硬件设计手册》 |

模块 UART 默认波特率 115200 bps，最高 230400 bps；另有 LED_WWAN# 网络状态指示（AT+QCFG="LEDMODE"），3.3 V 电平匹配参考电路，以及 USB_DP/DM/VBUS 与 W_DISABLE_EC20、VBAT_EN 等网络（《EC20 R2.1 Mini PCIe-C 硬件设计手册》《EC20 R2.0 参考设计手册》）。参考设计建议 DEBUG UART 预留测试点，不用 USB 时还能输出 GNSS NMEA 信息。

## 6. 天线阻抗、射频净空与 GPS 语句

CC2530 用棒状或陶瓷天线，LoRa 用 SMA，EC20 R2.1 有主/分集/GNSS 三个射频接口并推荐 U.FL-R-SMT 连接器（《CC2530 模块资料》《ATK-MW1278D 模块用户手册》《EC20 R2.1 Mini PCIe-C 硬件设计手册》）。EC20「表 29 天线要求」的 50 Ω 阻抗、VSWR 与增益定量值原素材未给出。《GPS 相关名词解释》给 NMEA 语句层内容：GPRMC 定位状态 A=有效 / V=无效，GPGGA 17 字段、卫星数 00~12，GPGSA 定位型式 1 / 2 / 3 对应未定位 / 二维 / 三维，UTC 与北京时间差 8 小时。

> [!NOTE]
> 补充，以器件手册为准：射频走线按 50 Ω 控制，天线周围留净空、下方不铺铜；定量值以器件手册为准。

```mermaid
flowchart LR
  MCU["主控 MCU"] --> CC["CC2530 2.4 GHz"]
  MCU --> LORA["ATK-MW1278D UART"]
  MCU --> EC["EC20 MiniPCIe"]
  CC --> RF["射频净空区 50 Ω 走线"]
  LORA --> RF
  EC --> RF
```

---

[← 返回分类](README.md)　·　[↑ 知识库首页](../README.md)
