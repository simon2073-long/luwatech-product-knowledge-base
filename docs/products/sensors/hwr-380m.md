---
model: hwr-380m
name_zh: HWR-380M 阻抗谱油品状况传感器
name_en: HWR-380M Impedance Spectrum Oil Condition Sensor
category: 传感器
family: sensors
status: refined
published: 2026-12-03
updated: 2026-12-06
source_files:
  - { name: "HWR-380M阻抗谱油品状况传感器V1.0 -罗湾.pdf", size_mb: 0.5 }
  - { name: "HWR-380M 油品特性传感器用户手册 v1.0.1.pdf", size_mb: 1.0 }
  - { name: "HWR-380M 油品特性传感器用户手册 v1.0.1 - EN.pdf", size_mb: 0.6 }
  - { name: "HWR-380M阻抗谱油品状况传感器V1.0 -罗湾 - EN.pdf", size_mb: 0.4 }
---

# HWR-380M 阻抗谱油品状况传感器

> HWR-380M 是上海罗湾实业有限公司（LUWATECH）的阻抗谱（EIS，Electrochemical Impedance Spectroscopy）油品状况传感器，在线测量油中介质损耗 tanδ 并输出 TND 0…1000 油况指标与温度（-40…100℃）：探头为内外电极同轴电容，与电感组成 LC 谐振回路，测量反馈电压并经温度补偿后与 tanδ 对应，实时反映油品劣化与污染（进水、氧化剂失效、酸值变化、粘度变化、混油、积碳、磨损颗粒等）。输出 RS485 Modbus RTU（默认），可选配两路 4-20mA 三线制模拟输出（与 RS485 同时输出）与 4G 云端。

## 常见问题速查

### HWR-380M 测什么？工作原理是什么？

HWR-380M 采用 EIS 阻抗谱测量技术连续监测、测量和报告实际油况，检测内容：氧化剂、水、杂质、酸值、碱值、磨损颗粒、粘度变化与油温。原理：同时监测介电常数的实部（电容变化）与虚部（介质损耗），计算介质损耗 tanδ = 虚部/实部，比常规只监测实部的介电常数传感器灵敏度高约 2 个数量级（约 100 倍）。探头为具有内外电极的同轴电容，嵌入油中测量电极间油的 tanδ 变化；通过高精密及稳定的振荡电路将电感与探头组成 LC 谐振回路，测量回路中的反馈电压输出，经温度补偿后反馈电压与 tanδ 有特定对应关系。

### TND 油况指标怎么判断油品好坏？

HWR-380M 输出 TND 0…1000 油况指标，反映油品状况的劣化程度与劣化趋势。产品页给出的区间判断如下（0…200 区间产品页未给出判断标准）：

| TND 区间 | 油况判断 |
|---|---|
| 800…1000 | 新油 |
| 400…800 | 正常可用旧油 |
| 200…400 | 已严重劣化或污染，需要立即更换油品或进行过滤处理 |

### 精度和灵敏度如何？

TND 油况精度 ±1% FS max.，温度精度 ±1℃。产品页宣称：实时状态分析精度 0.001%、分辨率「10-15」（原文如此，含义不明，照录）。灵敏度示例（产品页）：实验室分析某新矿物油 tanδ 为 0.001，人工添加大量杂质的旧油样品 tanδ 变为 0.1（变化率 100 倍）；而市场常见的介电常数传感器（实部）仅由 2.25 变化到 2.45（变化率 1.09 倍）。

### 通讯协议和 Modbus 寄存器是怎样的？

标准 RS485 接口，Modbus RTU 协议（GB/T19582-2008），主控设备为主机、HWR-380M 为从机，每次通信握手由主机发出访问请求、从机响应。串口参数：9600/8 位/无校验/1 位。功能码 04（0x04）读输入寄存器、06（0x06）写单个寄存器、16（0x10）写多个寄存器。CRC 校验为 CRC-16/MODBUS（多项式 x16+x15+x2+1），从地址码到数据结束；数据帧 10 位（起始位"0"有效、D0-D7 信息位、停止位"1"有效）。float 为 IEEE754 单精度、ABCD 字节序。出厂默认地址 1，范围 1~100，0 为广播地址。注意：中英两版手册寄存器表不一致——中文手册 5 寄存器（酸值/电阻率/介损电压/温度），英文手册 3 寄存器（温度/油况），两版并列见「技术参数」。

### 4-20mA 模拟输出怎么接线和换算？

按中文手册 §3.5：两路 4-20mA 三线制输出，Ch1 温度（℃）、Ch2 酸值（mgKOH/g），量程可按订单灵活选择。接线：红（1 脚）接 DC24V，黑（3 脚）接 GND，黄（5 脚）接采样模块输入正端（温度），橙（6 脚）接另一路采样模块输入正端（酸值），两回路输出负端接回黑色 GND。负载电阻需 ≥100Ω 且 ≤500Ω（建议 500Ω 高精度低温漂），此时 22V-28V DC 外部电源下可正常工作；切不可不带任何负载直接串联电流表测量。换算公式：T = (Iout-4)×(120.0-(-40.0))/(20-4) - 40.0；A = (Iout-4)×(1.0-0.0)/(20-4) + 0.0。可选配 LWDDU 智能显示仪表（自带 +24VDC 电源输出 P+、P- 端子，电源地 P- 与模拟输入信号地 C 端子不共地，需用屏蔽线短接）。注意：产品页对 5/6 脚的定义为 5=油况、6=温度，英文手册写作 NC，三处不一致矛盾照录（见「接口定义」）。

### 使用前和使用时有哪些注意事项？

测试或正常使用时，探头必须完全浸没油液，探头气孔位置不能有气泡，否则测量结果不能表征油样当前状况。使用前必须清洗：用石油醚清洗探头至表面无明显油渍，并用仪表气源吹干。实验室测试用 25mL 或更大容量量杯取油样，液面以刚好浸没安装管螺纹为宜。上电约 3 秒后可正常读取测量结果。完整测试步骤（5 步）见「技术参数」。

### 输出接口和供电如何？

默认信号接口 RS485（数字输出），可选配 4-20mA 三线制输出（模拟量+数字量同时输出）与 4G 云端。工作电源 DC9V-30V（选择 4-20mA 输出时电压最低 DC20V），工作电流 <20mA + 负载电流。信号传输方式为 RS485、4-20mA、4G 等（产品页原理节写作「RS845」，疑为 RS485 排版笔误，矛盾照录）。

### 结构、材质和防护如何？

机械接口 G1/2" BSP，ED 氟胶密封圈 23.9×18.5×1.5mm，扭矩 25…30N·m；壳体 316 不锈钢，防护等级 IP65，重量约 260 克；电气接口 M8*1 6 芯公端，连接电缆 6 芯 2 米 UL20866 6*22AWG（弯头、直头可选）；容许工作压力 <10bar；工作温度 -40…85℃，探头油温 -40…120℃。

### 适用哪些油品和应用场合？

适用油品：润滑油、液压油、齿轮箱油、发动机油、燃油、透平油、变压器油（适用于大多数矿物质油、合成和半合成油）。应用场合：电力能源、矿山钢铁冶金、船舶铁路、制造行业液压润滑设备、石油化工。

## 技术参数

### 测量指标（产品页参数表）

| 项目 | 数值 |
|---|---|
| TND 油况测量范围 | 0…1000 |
| TND 油况精度 | ±1% FS max. |
| 温度测量范围 | -40…100℃ |
| 温度精度 | ±1℃ |
| 实时状态分析精度 | 0.001%（产品页宣称，未经独立验证） |
| 分辨率 | 「10-15」（产品页原文如此，含义不明，照录） |

### 输出与供电

| 项目 | 数值 |
|---|---|
| 数字输出 | RS485（Modbus RTU，默认） |
| 模拟输出 | 2 路 4-20mA 三线制（选配，与 RS485 同时输出） |
| 云端输出 | 4G（选配） |
| 工作电源 | DC9V-30V（选择 4-20mA 输出时最低 DC20V） |
| 工作电流 | <20mA + 负载电流 |
| 串口参数 | 9600、8 位、无校验、1 位停止 |
| 功能码 | 04（读输入寄存器）、06（写单个寄存器）、16（写多个寄存器） |
| CRC | CRC-16/MODBUS（x16+x15+x2+1），从地址码到数据结束 |
| 地址 | 出厂默认 1，范围 1~100，0 为广播地址 |
| 数据帧 | 10 位：起始位（"0"有效）+ D0-D7 信息位 + 停止位（"1"有效） |

### 机械与环境

| 项目 | 数值 |
|---|---|
| 适用油品 | 润滑油、液压油、齿轮箱油、发动机油、燃油、透平油、变压器油（大多数矿物质油、合成和半合成油） |
| 检测内容 | 氧化剂、水、杂质、酸值、碱值、磨损颗粒、粘度变化、油温 |
| 应用行业 | 电力能源、矿山钢铁冶金、船舶铁路、制造行业液压润滑设备、石油化工 |
| 容许工作压力 | <10bar（更大压力请咨询厂商） |
| 工作温度 | -40…85℃ |
| 探头油温 | -40…120℃ |
| 机械接口 | G1/2" BSP |
| 密封材料 | ED 氟胶密封圈 23.9×18.5×1.5mm |
| 扭矩 | 25…30N·m |
| 电气接口 | M8*1 6 芯公端 |
| 连接电缆 | 6 芯 2 米 UL20866 6*22AWG（弯头、直头可选） |
| 壳体材料 | 316 不锈钢 |
| 防护等级 | IP65 |
| 重量 | 约 260 克 |
| 电磁兼容 | 参数表：EN 61000-6-4、EN 61000-6-2（特点页写 EN61326-1、EN61000-6-4，矛盾照录） |

### 接口定义（M8 公端，六芯）

三处来源对 5/6 脚定义不一致，并列照录（不判定）：

| 针脚 | 线色 | 中英产品页 | 中文手册 §3.5.3 / §4.1 | 英文手册 §4.1 |
|---|---|---|---|---|
| 1 | 红色 | +24VDC | +24VDC | +24VDC |
| 2 | 白色 | RS485+/A | RS485+/A | RS485+/A |
| 3 | 黑色 | 24VGND | GND | 24VGND |
| 4 | 绿色 | RS485-/B | RS485-/B | RS485-/B |
| 5 | 黄色 | 4-20mA 油况（选配） | 4-20mA ch1 温度 | NC |
| 6 | 橙色 | 4-20mA 温度（选配） | 4-20mA ch2 酸值 | NC |

### MODBUS 寄存器表（中英手册并列）

中文手册（v1.0.1）表 3：

| 参量 | 起始地址 | 功能码 | 字长 | 数据类型 |
|---|---|---|---|---|
| 酸值 | 0x0000 | 0x04 | 2 | float ABCD（IEEE754），单位 mgKOH/g |
| 电阻率 | 0x0002 | 0x04 | 2 | float ABCD（IEEE754），单位 10^9 Ω·cm |
| 介损电压 | 0x0004 | 0x04 | 2 | float ABCD（IEEE754），单位 V |
| 温度 | 0x0006 | 0x04 | 2 | float ABCD（IEEE754），单位 ℃ |
| 地址 | 0x9000 | 0x06 | 1 | unsigned int |

英文手册（v1.0.1）表 3：

| 参量 | 起始地址 | 功能码 | 字长 | 数据类型 |
|---|---|---|---|---|
| 温度 | 0x0000 | 0x04 | 2 | float ABCD（IEEE754），单位 ℃ |
| 油况 | 0x0002 | 0x04 | 2 | float ABCD（IEEE754），无量纲 |
| 地址 | 0x9000 | 0x06 | 1 | unsigned int |

注：两版手册同为 v1.0.1，寄存器数量与内容不一致（中文 5 寄存器、英文 3 寄存器），矛盾照录，不判定。

### 读写报文示例（手册表 4-6）

| 操作 | 请求帧（十六进制） | 响应帧（十六进制） |
|---|---|---|
| 读取全部测量值（英文手册） | `01 04 00 00 00 04 F1 C9` | `01 04 08 41 F0 C4 04 44 56 D1 E5 99 81` |
| 读取全部测量值（中文手册） | `01 04 00 00 00 08 F1 CC` | `01 04 10 3E 6A CC 78 45 8D AE F2 3F C4 92 95 41 E7 4A E4 E3 9E` |
| 查询地址（广播地址 0） | `00 04 90 00 00 01 45 30` | `00 04 02 00 01 1D 1B` |
| 修改地址（地址 1→2） | `01 06 90 00 00 02 25 0B` | `01 06 90 00 00 02 25 0B`（原样回显） |

英文手册响应示例对应测量值：温度 30.09571℃、油况 859.2796（`41 F0 C4 04` / `44 56 D1 E5`）。中文手册响应示例对应测量值：酸值 0.2292956 mgKOH/g、电阻率 4533.868×10^9 Ω·cm、介损电压 1.535723 V、温度 28.91157℃（`3E 6A CC 78` / `45 8D AE F2` / `3F C4 92 95` / `41 E7 4A E4`）。

### 4-20mA 输出定义与换算（中文手册 §3.5）

| 通道 | 指标 | 4mA | 12mA | 20mA | 换算公式 |
|---|---|---|---|---|---|
| Ch1 | 温度 | -40.0℃ | 40.0℃ | 120.0℃ | T = (Iout-4)×(120.0-(-40.0))/(20-4) - 40.0 |
| Ch2 | 酸值 | 0.0 mgKOH/g | 0.5 mgKOH/g | 1.0 mgKOH/g | A = (Iout-4)×(1.0-0.0)/(20-4) + 0.0 |

注：上表量程为手册示例，Ch1/Ch2 量程可根据订单灵活选择。负载电阻 RL1/RL2 需 ≥100Ω 且 ≤500Ω，建议 500Ω 高精度低温漂采样电阻，此时 22V-28V DC 外部电源下正常工作；切不可不带任何负载直接串联电流表测 4-20mA 电流值。可选配 LWDDU 智能显示仪表（自带 +24VDC 电源输出 P+、P- 端子；电源地 P- 与模拟输入信号地 C 端子不共地，需用屏蔽线短接；接线前务必校验接线顺序，否则可能因短路、过电压损坏仪器）。

### 测试步骤（手册 §4.2）

1. 按手册图 6 连接好测试线路。
2. 设置通讯软件，测试整个线路通讯连接是否正常；正常则执行步骤 3，不正常则仔细检查线路连接、排除故障。
3. 用石油醚清洗 HWR-380M 探头，直到探头表面无明显油渍，并用仪表气源吹干（使用前必须执行此步骤）。
4. 用 25mL 或更大容量量杯取适量油样，液面以刚好浸没 HWR-380M 安装管螺纹为宜，探头气孔部位不能有明显气泡。
5. 连接好 HWR-380M，上电测试（约 3 秒后可正常读取测量结果）。

## 数据说明

- 本文档整理自 4 份 PDF（2026-12-06 精修）：中文产品页《HWR-380M 阻抗谱油品状况传感器 V1.0》、中文用户手册 v1.0.1（编制时间 2023-05-28）、英文用户手册 v1.0.1、英文产品页。手册依据 GB/T19582-2008。
- 机器提取文本由 pdftotext（UTF-8）逐字节完整转档，未删改任何内容；旧 draft 页面的机器文本块因早期提取设置不完整（存在截断），本次已全部替换为完整转档。
- 源文件内部矛盾照录（不判定）：① 寄存器表版本差异：中文手册 5 寄存器（0x0000 酸值 mgKOH/g、0x0002 电阻率 10^9 Ω·cm、0x0004 介损电压 V、0x0006 温度、0x9000 地址）vs 英文手册 3 寄存器（0x0000 温度、0x0002 油况、0x9000 地址），两手册同为 v1.0.1，响应字节数亦不同（10 vs 08）；② 5/6 脚定义三处不一致：中英产品页 5=4-20mA 油况（选配）、6=4-20mA 温度（选配）vs 中文手册 §3.5.3/§4.1 黄(5)=温度 ch1、橙(6)=酸值 ch2 vs 英文手册 §4.1 5/6=NC；③ 产品页原理节「RS845」应为 RS485 排版笔误（中英产品页均出现）；④ 电磁兼容标准两处不一致：特点页 EN61326-1、EN61000-6-4 vs 参数表 EN 61000-6-4、EN 61000-6-2；⑤ 英文产品页电话 139173371469 为 12 位（中文页为 13917337146），疑排版误；⑥ 中文手册寄存器表在提取文本中序号/地址/字长/内容混排交错，本文已按手册排版还原。
- 产品页宣称的「10-15 Resolution」「0.001% 细微变化可靠识别」「精度比常见介电常数传感器提升 100 倍」等指标未经独立验证，照录。
- 产品页与手册尾页 NAP 为旧地址「浦东新区康桥东路 333 号 5 栋南门 2 楼」（英文页 2F, South Gate, Building 5, No. 333 Kangqiao East Road），属过时印刷信息；公司现行地址见 company.md。
- TND 区间 0…200 的判断标准产品页未给出，照录不推测。
- 英文手册 Fig.5 显示示例：温度 27.3879℃、油况 865.407（oil in good condition）；中文手册 Fig.5 显示示例：酸值 0.228815 mgKOH/g、电阻率 4536.77×10^9 Ω·cm、介损电压 1.53529 V、温度 28.2722℃。

## 原始文档

- `HWR-380M阻抗谱油品状况传感器V1.0 -罗湾.pdf`（0.5 MiB，官网托管）
- `HWR-380M 油品特性传感器用户手册 v1.0.1.pdf`（1.0 MiB，官网托管）
- `HWR-380M 油品特性传感器用户手册 v1.0.1 - EN.pdf`（0.6 MiB，官网托管）
- `HWR-380M阻抗谱油品状况传感器V1.0 -罗湾 - EN.pdf`（0.4 MiB，官网托管）
## 机器提取文本

### 来源文件：HWR-380M阻抗谱油品状况传感器V1.0 -罗湾.pdf

```text
上海罗湾实业有限公司
HWR-380M 阻抗谱油品状况传感器
概述
HWR-380M 油 品 状 况 传 感 器 ， 采 用 EIS （Electrochemical Impedance Spectroscopy）阻抗谱 测量技术连续监测、测量和报告实际油况。相对 于传统市面常见的介电常数测量技术，EIS 阻抗谱 技术在数据检测精度上提升 2 个数量等级。
HWR-380M 易于安装，简单的即插即用数据 接口可以连接到现场的显示和监控系统， HWR-380M 适用于任何类型的成品油、矿物油及 合成油，可以安装到任何发动机、变速箱、液压 或电力变压器系统。
HWR-380M 油况监测技术可以确保实时检测、测量和报告任何磨损或污染，实时状态分 析精度为 0.001%。通过简单的安装和使用，HWR-380M 实时洞察您的设备状况，帮助避免 潜在的故障，消除不必要的维护，降低您的运营成本。
特点
⚫ EIS 阻抗谱测量技术
捕捉所有油况变化---磨损和污染物（包括进水、氧化剂失效、酸值变化、粘度变化、 混油、积碳和颗粒等）
⚫ 升级的精度和灵敏度保障
10-15 分辨率，0.001%细微变化可靠识别，比常见介电常数传感器精度提升 100 倍
⚫ 可靠、坚固
才用新的接地技术，可用于最极端的工业环境
⚫ 全球商业及技术标准认证
EN61326-1、EN61000-6-4 电磁兼容认证
1/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商

上海罗湾实业有限公司
益处
⚫ 724h 监测油况，深入地了解设备的真实状态 ⚫ 实现有效的设备管理，提高可靠性、效率和利润 ⚫ 通过精确识别油的使用寿命，降低维护成本 ⚫ 可靠预测最佳维护计划，消除不必要的维护和停机 ⚫ 确保最佳油况和在磨损颗粒出现和损坏发生之前预警，减少故
障和损坏，提高效率并延长设备寿命 ⚫ 减少油品取样和消耗，减少实验室分析 ⚫ 减少碳排放，为保护环境贡献力量

应用
电力、能源 矿山、钢铁、冶金 船舶、铁路 制造行业液压、润滑设备 石油、化工

适用油品：
润滑油、液压油 齿轮箱油 发动机油、燃油 透平油 变压器油

原理
HWR-380M 通过测量介质损耗 tanδ 来表征油品状况的变化，通过输出一个 TND 0…1000 油况指标，反应油品状况的劣化程度和劣化趋势分析。
TND 800…1000 区间表示新油；
TND 400…800 区间表示正常可用旧油；
TND 200…400 区间代表油品已严重劣化或污染，需要立即更换油品或进行过滤处理。
HWR-380M 可以同时监测介电常数的实部（电容变化）和介电常数的虚部（介质损耗）， 通过计算虚部/实部，获得介质损耗 tanδ。由此，得到了比常规只监测实部更高的灵敏度。 经验证，灵敏度高了 2 个数量级（约 100 倍）。举例：实验室分析某矿物质油新油，介质损 耗 tanδ 为 0.001，人工添加大量杂质的旧油样品介质损耗 tanδ 变为 0.1（变化率 100 倍）； 而对应的市场常见的介电常数传感器（实部）仅由 2.25 变化到 2.45（变化率 1.09 倍）；
HWR-380M 探头为具有内外电极的同轴电容，将其嵌入油中，测量电极之间的油的介质 损耗 tanδ 变化。通过高精密及稳定性的振荡电路，将电感与传感器探头组成 LC 谐振回路， 并测量回路中的反馈电压输出。经过温度补偿后，反馈电压与介质损耗 tanδ 有特定对应关 系，从而对油况进行判断和在线监测。并通过 RS845、4-20mA、4G 等多种信号传输方式， 将油况分析实时发送。当油况发生突变后，及时预警到平台监控系统，为客户节省宝贵抢修 时间，提高设备寿命，提升生产效率，降低故障几率。
2/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商

上海罗湾实业有限公司

参数
测量范围： TND 油况 温度 测量精度： TND 油况 温度 其他参数 适用油品 检测内容 输出 工作电源 工作电流 容许工作压力 工作温度 探头油温 机械接口 密封材料 扭矩 电气接口 连接电缆 壳体材料 防护等级 重量 电磁兼容标准
外形尺寸（mm）

0…1000 -40…100 ℃
±1% FS max. ±1 ℃
适用于大多数矿物质油、合成和半合成油 氧化剂、水、杂质、酸值、碱值、磨损颗粒、粘度变化，油温 RS485 数字输出，可选配（4-20mA 模拟输出、4G 云端） DC9V-30V（如选择 4-20mA 输出，电压最低 DC20V） <20mA+负载电流 <10bar（更大压力请咨询 021-58073569） -40…85℃ -40…120℃ G1/2” BSP ED 氟胶密封圈 23.9*18.5*1.5mm 25…30Nm M8*1 6 芯 6 芯 2 米 UL20866 6*22AWG （弯头、直头可选） 316 不锈钢 IP65 约 260 克 EN 61000-6-4 EN 61000-6-2

3/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商

接线（M8 公端）

上海罗湾实业有限公司

1）红色 2）白色 3）黑色 4）绿色 5）黄色 6）橙色

+24V DC RS485+/A GND RS485-/B 4-20mA 油况（选配） 4-20mA 温度（选配）

注：传感器默认信号接口 RS485，可选配 4-20mA 三线制输出+RS485 接口（模拟量+数字量 同时输出）。

上海罗湾实业有限公司 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋南门 2 楼 TEL：13917337146 微信 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com 油品检测仪器专业供应商
4/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商


```

### 来源文件：HWR-380M 油品特性传感器用户手册 v1.0.1.pdf

```text
HWR-380M 油品特性传感器用户手册
HWR-380M 油品特性传感器
用户手册
（v1.0.1）

1

www.luwatech.com

HWR-380M 油品特性传感器用户手册
编制单位：上海罗湾实业有限公司 编制时间：2023 年 05 月 28 日 文件版本：1.0.1
欢迎访问我公司网站：www.luwatech.com
声明
未经上海罗湾实业有限公司书面许可，任何人不得以任何形式或手段对本手 册的任何部分进行复制，也不得将本手册内容传达给第三方。
本手册对 HWR-380M 油品特性传感器(以下均称为 HWR-380M)有关使用方 法进行说明，包括以下四个部分： 1. 测试工具； 2. 配置连接； 3. 通讯规约； 4. 测试说明。

2

www.luwatech.com

HWR-380M 油品特性传感器用户手册
1 测试工具
1.1 硬件工具 ① 带有 USB 接口的 PC 机； ② HWR-380M 传感器； ③ 测试油样； ④ M8 6 芯电缆； ⑤ USB-RS485 转换器； ⑥ +24V 直流稳压电源。
1.2 软件工具 ① USB-RS485 转换器驱动
PL2303_Prolific_DriverInstaller_v110.rar
② 串口通讯软件
ModbusPoll6.3.rar
用户若有需要，相关软件可向我公司技术人员索取。

3

www.luwatech.com

HWR-380M 油品特性传感器用户手册
2 配置连接
2.1 安装串口驱动和串口通讯软件 建议在安装软件前关闭电脑上的杀毒软件，否则会报错或丢失文件，导致安
装失败。
2.1.1 安装串口驱动 用户根据所用串口通讯软件，安装对应的驱动程序。驱动安装后，可在计算
机->管理->设备管理器->端口目录下查看安装结果，安装成功后的界面如图 1 所示：

图 1 串口驱动安装成功界面

4

www.luwatech.com

HWR-380M 油品特性传感器用户手册
2.1.2 安装串口通讯软件 按照 Modbus Poll 软件提示安装并设置。

图 2 Modbus Poll 软件串口设置

5

www.luwatech.com

HWR-380M 油品特性传感器用户手册

图 3 Modbus Poll 软件读/写设置

6

www.luwatech.com

HWR-380M 油品特性传感器用户手册

图 4 Modbus Poll 软件数据显示设置

7

www.luwatech.com

HWR-380M 油品特性传感器用户手册

图 5 Modbus Poll 软件通讯界面
图 5 显示数据表示：酸值 0.228815 mgKOH/g，电阻率 4536.77×109 Ω·cm，介损 电压 1.53529 V，温度 28.2722 ℃。

8

www.luwatech.com

HWR-380M 油品特性传感器用户手册
2.2 通讯线路连接
按照图 6 所示连接好通讯线路。接通电源后 3 秒左右可以正常读取测量结果。 特别注意的是，测试或正常使用情况下务必使 HWR-380M 探头部分完全浸没油 液（探头气孔位置不能有气泡），否则测量结果不能表征油样的当前状况。

图 6 通讯线路连接示意图

9

www.luwatech.com

HWR-380M 油品特性传感器用户手册
3 通讯规约
HWR-380M 对外提供标准的 RS485 通讯接口，采用 Modbus RTU 通讯协议 与主机进行通讯。在一个完整的在线监测系统中，主控设备作为主机，HWR-380M 作为从机。每一次通信握手总是由主机发出访问请求，从机响应。
使用规范标准：《GB/T19582-2008 基于 Modbus 协议的工业自动化网络规范》。

3.1 数据格式

3.1.1 数据帧格式 HWR-380M 发送的每个字节（帧）格式完全遵循 GB/T19582-2008 标准的
MODBUS 通讯协议，功能码支持读、写、批量写等。其中 CRC 校验： （CRC-16/MODBUS x16+x15+x2+1）从“地址码”开始到“数据”结束。数据 帧包含起始位、信息位以及停止位，共 10 个位，如图 7 所示。

帧格式（10 位）：

起始位 D0

D1

D2

D3

D4

D5

D6

D7 停止位

图 7 数据帧格式

具体定义如下：

第 1 位：起始位（“0”有效）；

第 2～9 位：信息位；

第 10 位：停止位（“1”有效）；

3.1.2 报文格式
系统接收和发送的每个报文格式如下：
——地址 ——功能码 ——数据数量 ——数据 1 ——... ——数据 n ——CRC16 校验

10

www.luwatech.com

HWR-380M 油品特性传感器用户手册
3.2 通讯参数

3.2.1 串口设置

波特率 数据位 奇偶校验 停止位

参数

9600 8位 无校验 1位
表 1 串口设置

属性

3.2.2 Modbus 功能码

功能码 04（0x04） 06（0x06） 16（0x10）

定义 读输入寄存器 写单个寄存器 写多个寄存器
表 2 Modbus 功能码

3.2.3 Modbus 可操作寄存器

序号 起始地址 功能码 字长

存储内容

说明

1

0x0000

2 酸值

数据类型：float ABCD ; 单位：mgKOH/g

2

0x0002

04

3

0x0004

2 电阻率 2 介损电压

数据类型：float ABCD ; 单位：109Ω·cm 数据类型：float ABCD ; 单位：V

4

0x0006

2 温度

数据类型：float ABCD ; 单位：℃

0x04

5

0x9000

0x06

1 地址

数据类型：unsigned int

注：float 单精度浮点型数据，符合 IEEE754 标准

表 3 Modbus 可操作寄存器

11

www.luwatech.com

HWR-380M 油品特性传感器用户手册

3.3 数据读取

读取 HWR-380M 数据报文示例[ HWR-380M 地址为 1， 酸值 0.2292956

mgKOH/g，电阻率 4533.868×109 Ω·cm，介损电压 1.535723 V，温度 28.91157 ℃。]

请求

响应

域名

（十六进制）

域名

（十六进制）

地址

01

地址

01

功能码

04

功能码

04

数据起始地址 Hi

00

数据字节数

10

数据起始地址 Lo

00

3E

数据字个数 Hi

00

酸值

6A

数据字个数 Lo

08

CC

CRC16 Lo

F1

78

CRC16 Hi

CC

45

电阻率

8D

AE

F2

3F

介损电压

C4

92

95

41

温度

E7

4A

E4

CRC16 Lo

E3

CRC16 Hi

9E

表 4 读取 HWR-380M 数据报文示例

12

www.luwatech.com

HWR-380M 油品特性传感器用户手册
3.4 地址设置 HWR-380M 出厂默认地址为 1，地址设置范围为 1～100, 0 为广播地址。

3.4.1 查询地址

查询地址报文示例[ HWR-380M 当前地址为 1。]

域名

请求 （十六进制）

域名

广播地址 功能码 起始地址 Hi 起始地址 Lo 数据字个数 Hi 数据字个数 Lo CRC16 Lo CRC16 Hi

00

广播地址

04

功能码

90

数据字节个数

00

当前地址 Hi

00

当前地址 Lo

01

CRC16 Lo

1D

CRC16 Hi

1B

表 5 查询 HWR-380M 地址报文示例

响应 （十六进制） 00 04 02 00 01 45 30

3.4.2 修改地址

修改地址报文示例[ HWR-380M 地址由 1 改为 2。]

域名 当前地址 功能码 数据起始地址 Hi 数据起始地址 Lo 设置地址 Hi 设置地址 Lo CRC16 Lo CRC16 Hi

请求

（十六进制）

域名

01

当前地址

06

功能码

90

数据起始地址 Hi

00

数据起始地址 Lo

00

设置地址 Hi

02

设置地址 Lo

25

CRC16 Lo

0B

CRC16 Hi

表 6 修改 HWR-380M 地址报文示例

响应

（十六进制） 01 06 90 00 00 02 25 0B

13

www.luwatech.com

HWR-380M 油品特性传感器用户手册
3.5 4-20mA 模拟输出
3.5.1 4-20mA 输出通道定义 Ch1 为温度（℃） Ch2 为酸值（mgKOH/g）

3.5.2 4-20mA 量程定义

Iout

4mA

12mA

Ch1（℃）

-40.0

40.0

Ch2（mgKOH/g）

0.0

0.5

注：根据用户订单，ch1 和 ch2 量程可以灵活选择，上表为示例

表 7 4-20mA 量程定义

20mA
120.0 1.0

3.5.3 4-20mA 输出连接 HWR-380M 采用三线制 4-20mA 电流环模拟输出方式，接线示意如下:

图 8 4-20mA 电流环连接示意图

注意： 1） 红色线（对应 M8 接头 1 脚）接 DC24V； 2） 黑色线（对应 M8 接头 3 脚）接 GND; 3） HWR-380M 具有两路 4-20mA 三线制模拟量输出，通道 1 代表温度，通道 2 代表酸值（或
按订单需求）； 4） 黄色线（对应 M8 接头 5 脚）接用户的 4-20mA 采样模块输入正端子；同时该回路输出
负端子接回至黑色线 GND，构成 4-20mA 电流环路；此通道代表温度； 5） 橙色线（对应 M8 接头 6 脚）接用户的另外一路 4-20mA 采样模块输入正端子；同时该
回路输出负端子接回至黑色线 GND，构成 4-20mA 电流环路；此通道代表酸值；

14

www.luwatech.com

HWR-380M 油品特性传感器用户手册
6） 特别注意：用户需要确认 4-20mA 回路负载电阻 RL1 和 RL2 是否已包含在用户方的 4-20mA 采集模块内部，或者 PLC 4-20mA 输入通道内部，切不可不带任何负载直接在 该回路串联电流表测 4-20mA 电流值；
7） 负载电阻（RL1，RL2） 为达到 HWR-380M 额定工作特性，负载电阻 RL1 和 RL2 需≤500Ω且≥100Ω，我们建 议用户选用 500Ω高精度、低温漂采样电阻。此时，HWR-380M 可以在 22V-28V DC 外 部电源下正常工作。

3.5.4 4-20mA 输出换算公式

指标

量程范围

公式

温度 -40.0 … 120.0 ℃

T = ( Iout – 4 ) * (120.0-(-40.0)) / ( 20 – 4 ) - 40.0

酸值

0.0 … 1.0 mgKOH/g A = ( Iout – 4 ) * (1.0-0.0) / ( 20 – 4 ) + 0.0

注：以上测量范围为方便客户理解而作的示例，需根据订单约定进行修改。

表 8 4-20mA 换算公式

15

www.luwatech.com

HWR-380M 油品特性传感器用户手册
3.5.5 LWDDU 智能仪表 为方便用户现场使用，HWR-380M 可选配 LWDDU 智能显示仪表。

图 9 LWDDU 智能仪表
仪表自带+24VDC 电源输出（P+、P-端子），HWR-380M 无需再外接电源。 电源地（P-端子）与模拟输入信号地（C 端子）不共地，需要用一根屏蔽线短接。

图 10 仪表端子与 HWR-380M 电缆连接图
警告：请务必检验以上接线顺序正确，谨慎操作，否则将可能接线错误而引起
短路、过电压等原因损坏仪器，造成无法通讯。

16

www.luwatech.com

HWR-380M 油品特性传感器用户手册
4 测试说明
4.1 接线定义 HWR-380M 尾部具有一个 M8 1*6 连接器（公端），其接口定义如下：

图 11 连接器接口定义

1— 红色 +24VDC 2— 白色 RS485+ / A 3— 黑色 24VGND 4— 绿色 RS485- / B 5— 黄色 4-20mA ch1 6— 橙色 4-20mA ch2

4.2 测试步骤

步骤 1：按照图 6 连接好测试线路。 步骤 2：设置通讯软件，测试整个线路通讯连接是否正常。正常，则执行步骤 3；
不正常，则仔细检查线路连接，排除故障。 步骤 3：用石油醚清洗 HWR-380M 探头，直到探头表面无明显油渍，并用仪表
气源吹干。HWR-380M 使用前必须执行此步骤操作。 步骤 4：用 25mL 或更大容量的量杯取适量油样，油液液面高度以刚好浸没
HWR-380M 安装管螺纹为宜，探头气孔部位不能有明显气泡。 步骤 5：连接好 HWR-380M，上电测试。

上海罗湾实业有限公司 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋南门 2 楼 TEL：13917337146 微信 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com 油品检测仪器专业供应商

17

www.luwatech.com


```

### 来源文件：HWR-380M 油品特性传感器用户手册 v1.0.1 - EN.pdf

```text
HWR-380MOil Characterisation Sensor User Manual
HWR-380MOil Characterisation Sensor
user manual
（v1.0.1）

1

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
Preparation unit: ShangHai LUWATECH Industrial Co.,Ltd. Preparation time: 2023.05.28 File Version: 1.0.1
Welcome to visit our website: www.luwatech.com
Representations
No part of this manual may be reproduced in any form or by any means or communicated to a third party without the written permission of ShangHai LUWATECH Industrial Co.,Ltd.
This manual explains the instructions related to the use of the HWR-380M Oil Characterisation Sensor (hereinafter all referred to as the HWR-380M) and consists of the following four sections: 1. test tools; 2. configuration connections; 3. communication protocols; 4. test instructions.

2

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
1 Test Tools
1.1 Hardware Tools ① PC with USB interface; ② HWR-380M sensor; ③ Test oil sample; ④ M8 6-core cable; ⑤ USB-RS485 converter; ⑥ +24V DC regulated power supply.
1.2 Software tool ① USB-RS485 Converter Driver
PL2303_Prolific_DriverInstaller_v110.rar
② serial communications software
ModbusPoll6.3.rar
If users need, related software can be obtained from our technical staff.

3

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
2 Configuring Connections
2.1 Installation of serial drivers and serial communication software It is recommended that you close the antivirus software on your
computer before installing the software, otherwise it may report errors or lose files and cause the installation to fail.
2.1.1 Installing the serial port driver Users should install the corresponding driver according to the serial
port communication software used. After the driver is installed, you can check the installation result under Computer->Management->Device Manager->Port Directory, and the interface after successful installation is shown in Figure 1:

Figure 1 Serial Driver Installation Successful Interface

4

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
2.1.2 Installation of serial communication software Follow the Modbus Poll software prompts for installation and setup.

Figure 2 Modbus Poll Software Serial Port Settings

5

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual

Figure 3 Modbus Poll Software Read/Write Settings

6

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual

Figure 4 Modbus Poll Software Data Display Settings

7

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual

Figure 5 Modbus Poll Software Communication Interface
Fig. 5 shows the data that the temperature is 27.3879 °C, the oil condition is 865.407, the oil is in good condition.

8

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
2.2 Communication line connection
Connect the communication lines as shown in Figure 6. Measurement results can be read normally about 3 seconds after the power is turned on. Special attention should be paid to the fact that the HWR-380M probe must be completely submerged in the oil (no air bubbles at the probe's air holes) during testing or normal use, otherwise the measurement results will not be able to characterise the current condition of the oil sample.

Figure 6 Schematic diagram of communication line connection

9

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
3 Communication protocol
HWR-380M provides standard RS485 communication interface externally and uses Modbus RTU communication protocol to communicate with the host. In a complete online monitoring system, the master control device acts as the host and HWR-380M acts as the slave. Each communication handshake is always an access request from the host and a response from the slave.
Use specification standard: ‘GB/T19582-2008 Industrial Automation Network Specification Based on Modbus Protocol’.

3.1 Data format

3.1.1 Data frame format HWR-30M sends each byte (frame) format fully comply with the
GB/T19582-2008 standard MODBUS communication protocol, function code support read, write, batch write and so on. The CRC check: (CRC-16/MODBUS x16+x15+x2+1) starts from ‘address code’ to ‘data’. The data frame contains start bit, information bit and stop bit, a total of 10 bits, as shown in Figure 7.

Frame format (10-bit):

start bit D0

D1

D2

D3

D4

D5

D6

D7 stop bit

Figure 7 Data frame format The specific definitions are as follows: Bit 1: start bit (‘0’ is valid); Bits 2 to 9: information bits; Bit 10: stop bit (‘1’ valid);

3.1.2 Message format

The format of each message received and sent by the system is as follows：
——address ——Function code ——Data number ——Data 1 ——... ——Data n ——CRC16 calibration

10

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
3.2 Communication parameters

3.2.1 Serial port settings

parametric

causality

baud

9600

data bit

8 place

parity check

uncalibrated

stop bit

1 place

Table 1 Serial Port Settings

3.2.2 Modbus function code

function code

define

04（0x04）

Read Input Register

06（0x06）

Write Single Register

16（0x10）

Write multiple registers

Table 2 Modbus function codes

3.2.3 Modbus operable register

No. starting functio word address n code length

Stored content

clarification

1

0x0000

04

2

0x0002

2

temp

data type ：float ABCD ; unit：℃

2

oil condition data type ：float ABCD ; unit：-

0x04

3

0x9000

1

address

0x06

data type ：unsigned int

Note: float single-precision floating-point data, compliant with IEEE754 standard

Table 3 Modbus operable registers

11

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual

3.3 Data retrieval

Example of reading HWR-380M data message [ HWR-380M address is 1, temperature

30.09571°C, oil condition 859.2796].

request

responsive

domain name (hexadecimal)

domain name (hexadecimal)

address

01

address

01

function code

04

function code

04

data home address Hi

00

Number of data bytes

08

data home address Lo

00

41

Number of data words

00

F0

Hi

temp

Number of data words

04

C4

Lo

CRC16 Lo

F1

04

CRC16 Hi

C9

44

56

oil condition

D1

E5

CRC16 Lo

99

CRC16 Hi

81

Table 4 Example of reading HWR-380M data message

12

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
3.4 Address Settings The factory default address of HWR-380M is 1. The address setting range is 1 to
100, and 0 is the broadcast address.

3.4.1 Enquiry Address

Example of a query address message [ HWR-380M current address is 1.]

request

domain name

(hexadecimal)

responsive

domain name

(hexadecimal)

broadcast address

00

broadcast address

00

function code start address Hi

04

function code

04

90

Number of data

02

bytes

start address Lo Number of data words Hi

00

current address Hi

00

00

current address Lo

01

Number of data

01

CRC16 Lo

45

words Lo

CRC16 Lo

1D

CRC16 Hi

30

CRC16 Hi

1B

Table 5 Example of query HWR-380M address message

3.4.2 Change address

Example of a Modify Address Message [ HWR-380M address changed from

1 to 2.]

request

responsive

domain name

(hexadecimal)

domain name

(hexadecimal)

current address

01

current address

01

function code

06

function code

06

data home address Hi

90

data home address Hi

90

data home address Lo

00

data home address Lo

00

Setting the address Hi

00

Setting the address Hi

00

Setting the address Lo

02

Setting the address Lo

02

CRC16 Lo

25

CRC16 Lo

25

CRC16 Hi

0B

CRC16 Hi

0B

Table 6 Example of Modifying the HWR-380M Address Message

13

www.luwatech.com

HWR-380MOil Characterisation Sensor User Manual
4 Test Description
4.1 Wiring Definitions
The HWR-380M has an M8 1*6 connector (male) on the end with the following interface definition:
1— Red +24VDC 2— White RS485+ / A 3— Black 24VGND 4— Green RS485- / B 5— Yellow NC 6— Orange NC
Figure 11 Connector Interface Definition
4.2 Test step
Step 1: Connect the test line according to Figure 6. Step 2: Set up the communication software and test whether the whole line communication connection is normal. If it is normal, perform step 3; If not normal, double-check the line connection and troubleshoot the problem. Step 3: Clean the HWR-380M probe with petroleum ether until there are no visible oil stains on the probe surface, and blow it dry with the instrument air source. this step must be performed before the HWR-380M is used. Step 4: Use a 25mL or larger capacity measuring cup to take an appropriate amount of oil samples, the oil level to just submerge the HWR-380M mounting pipe threads as appropriate, the probe air hole parts can not have obvious air bubbles. Step 5: Connect the HWR-380M, power on the test.

14

www.luwatech.com


```

### 来源文件：HWR-380M阻抗谱油品状况传感器V1.0 -罗湾 - EN.pdf

```text
ShangHai LUWATECH Industrial Co.,Ltd.
HWR-380M Impedance Spectrum Oil Condition Sensor
Outlined
The HWR-380M Oil Condition Sensor uses EIS (Electrochemical Impedance Spectroscopy) technology to continuously monitor, measure and report actual oil conditions. EIS impedance spectroscopy provides two orders of magnitude improvement in data detection accuracy over traditional commercially available dielectric constant measurement techniques.
Easy to install, with a simple plug-and-play data interface to a field display and monitoring system, the HWR-380M is suitable for use with any type of refined, mineral or synthetic oil and can be installed in any engine, transmission, hydraulic or power transformer system.
The HWR-380M oil condition monitoring technology ensures that any wear or contamination is detected, measured and reported in real time, with a real-time condition analysis accuracy of 0.001%. Through simple installation and use, the HWR-380M provides real-time insight into the condition of your equipment, helping to avoid potential breakdowns, eliminate unnecessary maintenance and reduce your operating costs.
Specificities
⚫ EIS impedance spectrometry techniques
Captures all changes in oil conditions - wear and contaminants (including water ingress, oxidant failure, acid value changes, viscosity changes, oil mixing, carbon and particles, etc.)
⚫ Upgraded Accuracy and Sensitivity Guarantee
10-15 Resolution, 0.001% subtle changes reliably identified, 100 times more accurate than common dielectric constant sensors
⚫ Reliable and robust
New grounding technology for use in the most extreme industrial environments
⚫ Global Business and Technology Standards Certification
EN61326-1, EN61000-6-4 EMC certification

1/4

ShangHai LUWATECH Industrial Co.,Ltd

Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL（FAX）: +86 021 58073569

E-mail：maorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier

ShangHai LUWATECH Industrial Co.,Ltd.
Benefit
⚫ 724hmonitoring of oil conditions provides insight into the true state of equipment
⚫ Enables effective equipment management, improving reliability, efficiency and profitability
⚫ Reduce maintenance costs by accurately identifying oil service life
⚫ Reliably predict optimal maintenance schedules, eliminating unnecessary maintenance and downtime
⚫ Ensure optimal oil condition and early warning of wear particles and damage before they occur, reducing breakdowns and damage, improving efficiency and extending equipment life
⚫ Reduce oil sampling and consumption, reducing laboratory analyses
⚫ Reduce carbon emissions and help protect the environment

Appliance

Applicable oils:

Power, Energy Mining, steel, metallurgy Shipbuilding, railway Manufacturing industry hydraulic, lubrication equipment Petroleum, chemical industry
Theory

Lubricants, Hydraulic Fluids Gearbox oil Engine oils, fuels Turbine oil Transformer oil

HWR-380M characterises the change of oil condition by measuring the medium loss tanδ, and reacts to the degree of deterioration of oil condition and analysis of deterioration trend by outputting a TND 0...1000 oil condition indicator.

The TND 800...1000 interval indicates new oil;

The interval TND 400...800 indicates normal usable old oil;

The TND 200...400 interval indicates that the oil has been seriously deteriorated or contaminated, and needs to be replaced or filtered immediately.

HWR-380M can simultaneously monitor the real part of the dielectric constant (capacitance change) and the imaginary part of the dielectric constant (dielectric loss), and obtain the dielectric loss tanδ by calculating the imaginary/real part, thus obtaining a higher sensitivity than the conventional monitoring of the real part only. The sensitivity is verified to be 2 orders of magnitude (about 100 times) higher. For example, when the laboratory analyses a new mineral

2/4

ShangHai LUWATECH Industrial Co.,Ltd

Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL（FAX）: +86 021 58073569

E-mail：maorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier

ShangHai LUWATECH Industrial Co.,Ltd.
oil, the dielectric loss tanδ is 0.001, while the dielectric loss tanδ of an old oil sample with a large number of impurities added artificially becomes 0.1 (a change of 100 times); while the corresponding dielectric constant sensor (the real part), which is commonly used in the market, only changes from 2.25 to 2.45 (a change of 1.09 times);
The HWR-380M probe is a coaxial capacitor with inner and outer electrodes, which is embedded in oil and measures the change in dielectric loss tanδ of the oil between the electrodes. Through the high precision and stability of the oscillation circuit, the inductor and the sensor probe form an LC resonant circuit, and measure the feedback voltage output in the circuit. After temperature compensation, the feedback voltage has a specific correspondence with the dielectric loss tanδ, so as to judge the oil condition and online monitoring. And through RS845, 4-20mA, 4G and other signal transmission methods, the oil condition analysis is sent in real time. When the oil condition changes suddenly, it will warn to the platform monitoring system in time, which saves valuable repair time for customers, improves the life of the equipment, enhances the production efficiency, and reduces the chance of failure.
Parametric

Measurement range: TND oil condition temp Measurement accuracy: TND oil condition temp Other parameters Applicable oils Test content
exports
Operating power Operating current Allowance for work stress operating temperature Probe oil temperature mechanical interface sealing material torsion electrical interface connection cable Shell material protection class weight 电磁兼容标准

0…1000 -40…100 ℃
±1% FS max. ±1 ℃
Suitable for most mineral, synthetic and semi-synthetic oils Oxidants, water, impurities, acid value, alkali value, wear particles, viscosity change, oil temperature RS485 digital output, optional (4-20mA analogue output, 4G cloud) DC9V-30V(Minimum DC20V if 4-20mA output is selected) <20mA+ Load current <10bar(Please enquire for more pressure) -40…85℃ -40…120℃ G1/2” BSP ED fluoroelastomer sealing ring 23.9*18.5*1.5mm 25…30Nm M8*1 6-pole 6 pole 2m UL20866 6*22AWG (elbow, straight optional) 316 stainless steels IP65 Approx. 260 g EN 61000-6-4 EN 61000-6-2

3/4

ShangHai LUWATECH Industrial Co.,Ltd

Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL（FAX）: +86 021 58073569

E-mail：maorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier

ShangHai LUWATECH Industrial Co.,Ltd. Overall dimensions (mm)

Wiring (M8 male)

1）red

+24V DC

2）white RS485+/A

3）black GND

4）green RS485-/B

5）yellow 4-20mA Oil condition (optional)
6）orange 4-20mA Temperature (optional)
Note: The sensor default signal interface RS485, optional 4-20mA three-wire output + RS485 interface (analogue + digital output at the same time).

ShangHai LUWATECH Industrial Co.,Ltd. Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road, Pudong New Area, Shanghai TEL：139173371469 (VX) 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com.cn Particle Counter Specialist Supplier

4/4

ShangHai LUWATECH Industrial Co.,Ltd

Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL（FAX）: +86 021 58073569

E-mail：maorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier


```
