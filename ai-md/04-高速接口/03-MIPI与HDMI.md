# MIPI 与 HDMI

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [高速接口](README.md) › 本页
> **本页范围**：五、MIPI ／ 六、HDMI

---

## 五、MIPI

MIPI 与主控直连，原理图里黄色框内的信号线属于本板，框外是外部 MIPI 设备的需求，不用管。参考图里 MIPI 分成两组 $2\times2lane$，因此配了两组时钟。这部分没有外部器件，也没有独立的布局要求，布线差分阻抗按 $100Ω$ 控制，其余参考 USB3.0 和 Type-C。

| 项目 | 取值 |
|:---|:---|
| 分组 | 2 组，每组 2lane |
| 时钟 | 2 组 |
| 差分阻抗 | $100Ω$ |
| 外部器件 | 无 |

---

## 六、HDMI

### 原理图

| 电路 | 设计 |
|:---|:---|
| DDC | 3588 一侧 $3V3$ 电平，Sink 端 $5V$ 电平，中间加电平转换，两个二极管防倒灌 |
| HPD | Sink 端 $5V$ 电平，接入 Sink 后 HPD 变高，经两颗三极管给 3588 输出高电平，3588 据此判断 Sink 已接入并开始传数据 |
| CEC | 大部分产品用不到，用 MOS 做隔离防倒灌 |
| ESD | 原理同 USB3.0，注意结电容要求 |
| 耦合 | HDMI2.1 直流耦合、交流耦合都可以；3588 端采用 AC 耦合加下拉电阻端接，为兼容 HDMI2.0 |

HPD 的上报过程：

```mermaid
sequenceDiagram
    participant SINK as HDMI Sink
    participant HPD as HPD 网络
    participant Q as 两颗三极管
    participant SOC as RK3588
    SINK->>HPD: 接入后 HPD 置 5V 高电平
    HPD->>Q: 驱动三极管隔离
    Q->>SOC: 输出 3588 侧高电平
    SOC->>SINK: 识别到 Sink 并开始传递数据
```

### PCB 布局布线

参考 USB3.0、Type-C。

---

---

[← 返回高速接口](README.md)　·　[↑ 知识库首页](../README.md)
