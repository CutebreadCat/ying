# WiFi 与 ESP8266

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [11-网络与无线接口](README.md) › 本页
> **素材来源**：`D:\ying\收费课件\课件\7.wifi 素材`，课程讲义《ESP8266_WIFI电路怎么做设计》／《ESP8266 硬件设计指南》《ESP8266 数据手册》《ESP-Test Board 原理图》《ESP-Test Board PCB》。
> **本页范围**：ESP8266 电源峰值电流与去耦、CH_PD/EN 与启动配置、GPIO0/GPIO2/GPIO15 启动电平、天线阻抗匹配与净空区、UART 下载电路、晶振与 RF 布局。

---

## 1. 模组定位与主要电气参数

课程讲义《ESP8266_WIFI电路怎么做设计》把 ESP8266 定位成高性能 WiFi 串口模块，做透明传输；主控用 AT 指令经串口或 SPI 控制它，可访问 API 取天气、做网络授时、连云平台，串口速率偏低，传传感器数据够用，传图像视频这类大容量数据不行。AT 指令最早由贺氏公司为拨号调制解调器定义，后来被各类通讯模块沿用下来。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| 处理器 | Tensilica L106 32-bit | 《ESP8266 硬件设计指南》 |
| Wi-Fi 协议 | 802.11 b/g/n，2.4 GHz，HT20，最高 72.2 Mbps | 《ESP8266 数据手册》 |
| 发射功率 | 802.11 b +20 dBm / g +17 dBm / n +14 dBm | 《ESP8266 硬件设计指南》 |
| 接收灵敏度 | b -91 dBm(11 Mbps) / g -75 dBm(54 Mbps) / n -72 dBm(MCS7) | 《ESP8266 硬件设计指南》 |
| 工作电流 | 平均 80 mA | 《ESP8266 硬件设计指南》 |
| 封装 | QFN32-pin | 《ESP8266 硬件设计指南》 |
| 外置 Flash | 32 Mbit，SPI 接口 | 《ESP8266 硬件设计指南》 |
| 集成度 | 天线开关 / 射频 balun / PA / LNA / 滤波器 / 电源管理 | 《ESP8266 数据手册》 |
| 外围规模 | 12 个以内阻容感 + 1 个无源晶振 + 1 个 SPI Flash | 《ESP8266 硬件设计指南》 |

```mermaid
flowchart LR
  V["3.3 V 电源树"] --> CORE["ESP8266EX<br/>QFN32"]
  X["26 MHz 晶振<br/>XIN / XOUT"] --> CORE
  F["SPI Flash<br/>32 Mbit"] --> CORE
  R["12K ±1% 偏置"] --> CORE
  EN["CHIP_EN / CH_EN"] --> CORE
  RST["EXT_RSTB"] --> CORE
  CORE --> MATCH["π 型匹配网络<br/>C1 / L1 / C2"]
  MATCH --> ANT["天线<br/>PCB / IPEX / 陶瓷"]
  CORE --> UART["U0RXD / U0TXD"]
  CFG["GPIO0 / GPIO2 / GPIO15"] --> CORE
```

## 2. 电源峰值电流与去耦

《ESP8266 硬件设计指南》把电源拆成数字与模拟两路。数字电源只有 Pin11 和 Pin17 两个管脚，工作电压 1.8 V ~ 3.3 V，手册明确写数字电源无需额外滤波电容。模拟电源共 5 个管脚，Pin1、Pin3、Pin4 给内置 PA 与 LNA 供电，Pin29、Pin30 给 PLL 供电，电压范围 2.5 V ~ 3.6 V。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| 系统电源 | 3.3 V 统一供电 | 《ESP8266 硬件设计指南》 |
| 数字电源 VDDPST | 1.8 V ~ 3.3 V，Pin11/Pin17，无需滤波电容 | 《ESP8266 硬件设计指南》 |
| 模拟电源 VDDA / VDD3P3 | 2.5 V ~ 3.6 V，5 个管脚 | 《ESP8266 硬件设计指南》 |
| Tx 瞬时电流 | 发射时瞬间电流加大，会引起电源轨道塌陷 | 《ESP8266 硬件设计指南》 |
| 模拟电源去耦 | 10 µF 电容，可与 0.1 µF 搭配 | 《ESP8266 硬件设计指南》 |
| Pin3 / Pin4 LC 滤波 | 电感额定电流最好 500 mA 及以上 | 《ESP8266 硬件设计指南》 |
| 单电源输出能力 | 可达 500 mA 及以上 | 《ESP8266 硬件设计指南》 |
| 电源入口 | 建议加 ESD 管 | 《ESP8266 硬件设计指南》 |
| 电源总线线宽 | > 15 mil | 《ESP8266 硬件设计指南》 |

发射瞬间电流是这页最容易被低估的一项。手册给的对策是模拟电源上并 10 µF 与 0.1 µF，PA 供电脚 Pin3、Pin4 再串 LC 抑制高频谐波，电感额定电流按 500 mA 以上选。ESP-Test Board 原理图里的去耦也能对上：C3 10uF、C19 10uF、C4 0.1uF，晶振侧 C1 10pF、C2 10pF、C6 5.6pF，偏置 R4 12K±1%，π 匹配位 L1、L2 标 NC，串阻位 R14、R15、R85 为 0R，另有 6 处 100R 电阻（《ESP-Test Board 原理图》）。

> [!IMPORTANT]
> 电源选型的硬指标是 500 mA 输出能力，不是平均 80 mA。LDO 或 DC-DC 按平均电流选，Tx 突发时轨压会被拉塌，表现是 WiFi 断连或启动失败（补充，以器件手册为准）。

## 3. CH_PD/EN 与启动配置

使能脚在手册里叫 CHIP_EN（Pin7），ESP-Test Board 原理图标 CH_EN。《ESP8266 硬件设计指南》的核心电路表格给出明确电平：CHIP_EN 为 H 激活芯片、L 禁用芯片，此引脚不能悬空；EXT_RSTB 为 L 重置芯片，可悬空，内部有上拉，低电平有效，建议用 CHIP_EN 做复位与使能。

| 引脚 | 电平与约束 | 出处 |
| :--- | :--- | :--- |
| CHIP_EN / CH_EN (Pin7) | H 激活，L 禁用，不可悬空 | 《ESP8266 硬件设计指南》 |
| CHIP_EN 作复位 | 输入低于 0.6 V 并持续 200 µs 以上时芯片重启 | 《ESP8266 硬件设计指南》 |
| EXT_RSTB (Pin32) | L 重置，可悬空，内部上拉，走线尽量短并加对地电容 | 《ESP8266 硬件设计指南》 |
| 上电时序 | CHIP_EN 上电晚于 3.3 V 系统电源，延时 T 由 RC 参数算得 | 《ESP8266 硬件设计指南》 |
| 推荐做法 | 用 CHIP_EN 作为重置和使能引脚 | 《ESP8266 硬件设计指南》 |
| CH_PD 别名 | 原素材未给出 | 本次文字稿 |

```mermaid
sequenceDiagram
  participant V as 3.3 V 电源
  participant E as CHIP_EN
  participant X as 26 MHz 晶振
  participant C as ESP8266EX
  participant B as SPI Flash
  V->>C: 模拟与数字电源上电
  V->>E: RC 延时后拉高
  E->>C: 使能释放
  X->>C: 晶振起振
  C->>B: 从 Flash 读取启动代码
  C->>C: 按 GPIO0 / GPIO2 / MTDO 选启动模式
```

上电顺序反过来会出问题。CHIP_EN 先于电源拉高，芯片在电源没稳时就被使能。手册给的 RC 延时只写了「由 RC 参数计算而得」，具体 T 数值与 RC 取值指向《ESP-WROOM-02 技术规格书》，本次抽取的文字稿里原素材未给出。

## 4. GPIO0 / GPIO2 / GPIO15 启动电平

《ESP8266 硬件设计指南》原文写：GPIO2、GPIO0 和 MTDO 可配置为 3-bit 复用寄存器，用于选择启动模式和 SDIO 定时模式。MTDO 在引脚表里对应 GPIO15，兼 HSPI_CS 与 UART0_RTS；GPIO0 兼 SPI_CS2；GPIO2 可作烧写 Flash 时 UART1_TX（引脚表）。

| 引脚 | 复用功能 | 启动相关 | 出处 |
| :--- | :--- | :--- | :--- |
| GPIO0 | GPIO0 / SPI_CS2 | 3-bit 启动选择之一 | 《ESP8266 硬件设计指南》 |
| GPIO2 | GPIO2 / UART1_TX(烧写 Flash) | 3-bit 启动选择之一 | 《ESP8266 硬件设计指南》 |
| GPIO15 (MTDO) | GPIO15 / HSPI_CS / UART0_RTS | 3-bit 启动选择之一 | 《ESP8266 硬件设计指南》 |
| 引出排针 | CH_EN、GPIO0、GPIO2、GPIO16、EXT_RSTB、MTDO/MTMS/MTDI/MTCK | 测试板全部引出 | 《ESP-Test Board 原理图》 |

> [!NOTE]
> 补充，以器件手册为准：3-bit 组合里通常有一档对应 UART 下载，做法是把 GPIO0 拉低后复位释放，让芯片进下载态再走 U0RXD/U0TXD 烧写。每个模式对应的 GPIO0/GPIO2/GPIO15 具体电平组合表在本次抽取的文字层里原素材未给出，接线前查手册的启动模式表，以器件手册为准。

## 5. UART 下载电路与晶振

UART 侧是 U0RXD（Pin25）与 U0TXD（Pin26），手册列有 UART Download 与 OTA 两种方式，测试板把这两个脚与 CH_EN、GPIO0、GPIO2 一起引到 2.54 排针上（《ESP-Test Board 原理图》）。《ESP-Launcher 参考设计 README》说明配套工程用 Cadence OrCAD Capture V16.6 打开 `.dsn`、Mentor PADS VX.2 打开 `.pcb`、CAM350 看 Gerber。自动下载常用的 DTR/RTS 三极管组合电路在本次文字稿里原素材未给出。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| 测试板晶振 U1 | 26 MHz，XIN / XOUT | 《ESP-Test Board 原理图》 |
| 晶振频率范围 | 24 MHz ~ 52 MHz（由 26~52 MHz 修订而来） | 《ESP8266 数据手册》 |
| 晶振对地调节电容 C1、C2 | 可不设为固定值 | 《ESP8266 硬件设计指南》 |
| 信号线初始串联电阻 | 200 Ω | 《ESP8266 硬件设计指南》 |
| RES12K (Pin31) | 12K 对地，建议 12K ± 1% | 《ESP8266 硬件设计指南》 |
| IO 电平 | 3.3 V 逻辑，接 5 V CMOS 系统需电平转换 | 《ESP8266 硬件设计指南》 |
| UART 接口 | U0RXD / U0TXD，外接需交叉连接 | 《ESP-Test Board 原理图》 |

## 6. 天线阻抗匹配与净空区

《ESP8266 硬件设计指南》V1.3 修订记录里有一条关键改动：芯片输出阻抗由 50 Ω 改为 39 + j6 Ω。天线接口 LNA_IN 脚描述里同样写「芯片输出阻抗为 39 + j6 Ω，建议保留 π 型匹配网络对天线进行匹配」。核心电路图上 C1、L1、C2 的值取决于实际 PCB 板，R4 初始值为 0 Ω，NC 表示无元件，并标注 50 ohm Impedance Control。

| 项目 | 数值 / 结论 | 出处 |
| :--- | :--- | :--- |
| 芯片 RF 输出阻抗 | 39 + j6 Ω（原 50 Ω） | 《ESP8266 硬件设计指南》 |
| 匹配网络 | π 型 C1 / L1 / C2，值依 PCB 定 | 《ESP8266 硬件设计指南》 |
| RF 走线阻抗 | 50 Ω 控制；12 mil 走线按 50 Ω | 《ESP8266 硬件设计指南》《ESP-Test Board PCB》 |
| 天线选项 | PCB 板载 / 外置 / IPEX 接口 / 陶瓷贴片 | 《ESP8266 硬件设计指南》 |
| 射频与晶振下方 | 不走任何电源或信号线，保证完整地平面 | 《ESP8266 硬件设计指南》 |
| 第二层底层 | 建议不摆件 | 《ESP8266 硬件设计指南》 |
| 天线净空尺寸 | 原素材未给出 | 《ESP8266 硬件设计指南》 |

> [!TIP]
> 补充，以器件手册为准：板载天线的净空区通常在天线周围留出整块无铜区，下方各层也不铺铜，具体尺寸随天线型号和叠层变化。本课件文字稿给出了「下方不走线、完整地平面」，没给出定量净空尺寸，以器件手册为准。

- [ ] 电源按 500 mA 输出能力选，模拟电源并 10 µF 与 0.1 µF
- [ ] Pin3 / Pin4 的 LC 电感额定电流 ≥ 500 mA
- [ ] CHIP_EN 用 RC 延时，确认无悬空
- [ ] 核对 GPIO0 / GPIO2 / GPIO15 的启动电平组合
- [ ] π 型网络预留元件位，RF 走线按 50 Ω 控制

---

[← 返回分类](README.md)　·　[↑ 知识库首页](../README.md)
