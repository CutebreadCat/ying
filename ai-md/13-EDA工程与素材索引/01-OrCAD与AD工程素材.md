# OrCAD 与 AD 工程素材

> [!NOTE]
> **位置**：[知识库首页](../README.md) › [13-EDA工程与素材索引](README.md) › 本页
> **素材来源**：`D:/ying/收费课件/课件` 下 `34.素材转换`／`45.AD软件使用素材`／`49.ORCAD最简库文件素材`／`1.第一讲素材`／`41.素材转为PDF`／`36.最新素材更新` 六个目录，讲义《硬件电路设计方法技巧》／手册《finished-module.pdf》。
> **本页范围**：六个素材目录里的 OrCAD 与 Altium Designer 工程文件、封装库、转换成果和打开顺序，只做索引，不写电路原理推导。

---

六个目录合计 282 个文件，主体是 OrCAD 原理图工程和转成 Altium Designer 的 47 个模块。下表按目录列规模，相对路径都能拼到 `D:\ying\收费课件\课件\<相对路径>` 回查。

| 素材目录 | 文件数 | 主要扩展名 | 放的是什么 |
| :--- | ---: | :--- | :--- |
| `34.素材转换/AD-PRO/` | 51 | .SchDoc ×47 / .PrjPcb / .SchLib / .LOG | 转换后的 AD 工程，47 个模块原理图 |
| `45.AD软件使用素材/AD-PRO/` | 208 | .SchDoc ×47 / .zip ×157 / .PrjPcb / .SchLib | 同一套 AD 工程，附 History 版本备份 |
| `49.ORCAD最简库文件素材/` | 14 | .pad ×4 / .dra ×2 / .psm ×2 / .OLB / .brd / .DSN | OrCAD 与 Allegro 最简封装库、示例板 |
| `1.第一讲素材/` | 6 | .DSN ×2 / .DBK / .opj / .doc / .txt | 第一讲的 OrCAD 原始工程与讲义 |
| `41.素材转为PDF/` | 1 | .pdf | 整模块原理图导出的 PDF |
| `36.最新素材更新/` | 2 | .DSN / .DBK | 更新版整模块原理图与备份 |

```mermaid
flowchart LR
  S["收费课件原素材目录"] --> O["OrCAD 工程与库"]
  S --> A["Altium Designer 工程"]
  O --> O1["1.第一讲素材 / 36.最新素材更新<br/>.DSN .DBK .opj"]
  O --> O2["49.ORCAD最简库文件素材<br/>.OLB .brd .dra .psm .pad"]
  O --> T["素材转换"]
  T --> A1["34.素材转换/AD-PRO<br/>47 张 .SchDoc 加 .PrjPcb .SchLib"]
  A1 --> A2["45.AD软件使用素材/AD-PRO<br/>同套 .SchDoc 加 157 个 History 备份"]
  O --> P["41.素材转为PDF/finished-module.pdf"]
  A1 --> P
```

## 文件类型对照

两种 EDA 工具的文件是一一配对的：`.opj` 对应 `.PrjPcb`（项目入口），`.DSN` 对应拆开后的多张 `.SchDoc`，`.OLB` 对应 `.SchLib`，Allegro 的 `.brd` 对应 `.PcbDoc`，`.pad / .dra / .psm` 这一组封装文件对应 `.PcbLib`。`.DBK` 是 `.DSN` 的备份，AD 侧对应的是 `45.AD软件使用素材/AD-PRO/History/` 下的版本备份。

| 工具 | 扩展名 | 对应什么 | 本库里的实例 |
| :--- | :--- | :--- | :--- |
| OrCAD Capture | `.opj` | 项目文件，登记 `.DSN` 与库路径 | `1.第一讲素材/material/material.opj` |
| OrCAD Capture | `.DSN` | 原理图设计数据库，可含多页原理图 | `1.第一讲素材/Finished-module.DSN` |
| OrCAD Capture | `.DBK` | `.DSN` 的自动备份，改名回 `.DSN` 可恢复 | `1.第一讲素材/material/MATERIAL_0.DBK` |
| OrCAD Capture | `.OLB` | 原理图符号库 | `49.ORCAD最简库文件素材/LIBRARY1.OLB` |
| Allegro PCB Editor | `.brd` | PCB 板文件 | `49.ORCAD最简库文件素材/STM32F103ZET6-MODULE.brd` |
| Altium Designer | `.PrjPcb` | 项目文件，汇总 `.SchDoc` 与 `.PcbDoc` | `34.素材转换/AD-PRO/FINISHED-MODULE.PrjPcb` |
| Altium Designer | `.SchDoc` | 单张原理图文档 | `34.素材转换/AD-PRO/01-STM32F103ZET6.SchDoc` |
| Altium Designer | `.PcbDoc` | PCB 文档 | `55.实战一c8t6核心板/stm32f103c8t6-2.PcbDoc` |
| Altium Designer | `.SchLib` | 原理图符号库 | `34.素材转换/AD-PRO/FINISHED-MODULE_Library.SchLib` |
| Altium Designer | `.PcbLib` | PCB 封装库 | `52.4G电路全解/参考原理图/PCB封装.PcbLib` |

> [!NOTE]
> 上面的扩展名释义与配对关系为补充整理，课程讲义没有逐条说明这些文件格式（原素材未给出）。补充判断以器件手册和实测为准，并核对所用 EDA 软件版本的帮助文档。

## 34 与 45 两套 AD 工程

`34.素材转换/AD-PRO/` 的 51 个文件里，47 张是 `.SchDoc`，另外 4 个是 `FINISHED-MODULE.PrjPcb`／`FINISHED-MODULE.PrjPcbStructure`／`FINISHED-MODULE.LOG`／`FINISHED-MODULE_Library.SchLib`。`45.AD软件使用素材/AD-PRO/` 的 208 个文件含同样 47 张 `.SchDoc` 和这 4 个工程／库文件，多出的是 `History/` 下 157 个 `*.~(n).SchDoc.Zip` 版本备份。

按文件名逐个比对，两套的 47 张 `.SchDoc` 集合完全一致，没有只出现在其中一套的原理图；差异全在 45 独有的备份上。把 34 看作转换后的干净成果、45 看作带操作历史的同一套教学工程，这层分工属于补充判断，课程讲义未明说（原素材未给出）。逐条差异见 [02-原理图模块清单](02-原理图模块清单.md)。

## OrCAD 最简库的封装文件

`49.ORCAD最简库文件素材/LIB-LS/` 有 11 个文件，其中封装相关的三类这样分工：

- `.pad` 是焊盘堆叠定义，写焊盘形状、尺寸与钻孔，目录内有 4 个，例如 `pth_c866slot551x551s40.pad` 与 `pth_s866slot551x551s40.pad`。
- `.dra` 是封装绘图源文件，在 Allegro 里可编辑，例如 `LQFP-144_L20_0-W20_0-P0_50-LS22_0-BL.dra` 与 `conn-th_5p-p3_81_wj15edgrc-3_81-5p.dra`。
- `.psm` 是由 `.dra` 生成的封装符号，布局时实际调用，与 `.dra` 同名成对：`lqfp-144_l20_0-w20_0-p0_50-ls22_0-bl.psm`、`conn-th_5p-p3_81_wj15edgrc-3_81-5p.psm`。

根目录另有 `LIBRARY1.OLB`（符号库）、`STM32F103ZET6.DSN`（原理图）、`STM32F103ZET6-MODULE.brd`（板文件），加上 `LIB-LS/` 就是一套能打开的最小 OrCAD／Allegro 工程。同名 `.dra/.psm` 一个大写一个小写，属文件名原样保留。

## 素材转 PDF 的成果

`41.素材转为PDF/finished-module.pdf` 是整模块原理图导出的 PDF，中间稿 `.workbuddy/extract/course/pdf/P865_finished-module.pdf.txt` 抽了 30065 字文字层。看某一个模块的连线不用装 OrCAD 或 AD，翻这份 PDF 就行。

## 怎么打开这些工程

```mermaid
flowchart TD
  T1["先找工程入口文件"] --> T2{"有哪种软件"}
  T2 -->|"OrCAD / Allegro"| T3["打开 .opj 或 .DSN"]
  T2 -->|"Altium Designer"| T4["打开 .PrjPcb"]
  T2 -->|"都没有"| T5["打开 finished-module.pdf"]
  T3 --> T6["展开原理图 或 用 .brd 看板图"]
  T4 --> T7["展开 47 张 .SchDoc"]
  T5 --> T8["只读查模块连线"]
```

| 步骤 | 用什么 | 打开哪个文件 | 得到什么 |
| :--- | :--- | :--- | :--- |
| 1 | OrCAD Capture | `1.第一讲素材/material/material.opj` | 展开 `MATERIAL.DSN` 看第一讲原理图 |
| 2 | OrCAD Capture | `1.第一讲素材/Finished-module.DSN` | 整模块原理图；`36.最新素材更新/FINISHED-MODULE.DSN` 是更新版 |
| 3 | 文件管理器 | `1.第一讲素材/material/MATERIAL_0.DBK` | 需要恢复时把后缀改回 `.DSN` |
| 4 | Allegro PCB Editor | `49.ORCAD最简库文件素材/STM32F103ZET6-MODULE.brd` | 看最简库对应的 PCB 板图 |
| 5 | Allegro Package / Pad Designer | `49.ORCAD最简库文件素材/LIB-LS/` 下的 `.dra` 与 `.pad` | 编辑封装图形与焊盘 |
| 6 | Altium Designer | `34.素材转换/AD-PRO/FINISHED-MODULE.PrjPcb` | 展开 47 张模块 `.SchDoc`，符号库用同目录 `.SchLib` |
| 7 | Altium Designer | `45.AD软件使用素材/AD-PRO/History/` | 查每张原理图的历次改版备份 |
| 8 | 任意 PDF 阅读器 | `41.素材转为PDF/finished-module.pdf` | 不装 EDA 软件只读查看 |

---

[← 返回分类](README.md)　·　[↑ 知识库首页](../README.md)
