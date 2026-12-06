---
model: hwr-580m
name_zh: HWR-580M 酸值电阻率传感器
name_en: HWR-580M Acid Value & Resistivity Sensor
category: 传感器
family: sensors
status: refined
published: 2026-12-03
updated: 2026-12-06
source_files:
  - { name: "HWR-580M酸值电阻率传感器V1.2 -罗湾.pdf", size_mb: 0.5 }
  - { name: "HWR-580M 油品特性传感器用户手册 v1.0.1.pdf", size_mb: 1.0 }
  - { name: "HWR-580M 油品特性传感器用户手册 v1.0.1 - EN.pdf", size_mb: 0.9 }
  - { name: "HWR-580M酸值电阻率传感器V1.2 -罗湾 - EN.pdf", size_mb: 0.4 }
---

# HWR-580M 酸值电阻率传感器

> HWR-580M 是上海罗湾实业有限公司（LUWATECH）的酸值电阻率传感器，采用 EIS（Electrochemical Impedance Spectroscopy）阻抗谱测量技术连续监测、测量和报告油液酸值，同时监测油液电阻率与油温：相比传统市面常见的介电常数测量技术，数据检测精度提升 2 个数量级，并可实时、在线测量各类润滑油、液压油、压缩机油、汽油、柴油、煤油等石油产品变化。输出 RS485 Modbus RTU（默认），可选配两路 4-20mA 三线制模拟输出（模拟量+数字量同时输出）与 4G 云端。

## 常见问题速查

### HWR-580M 测什么？工作原理是什么？

HWR-580M 采用 EIS 阻抗谱测量技术连续监测、测量和报告油液酸值，同时监测油液电阻率和油温，检测/反馈内容 8 项：氧化剂、水、杂质、酸值、碱值、磨损颗粒、粘度变化、油温。产品页给出的技术性描述为：EIS 技术捕捉油液的酸值变化；电阻率监测可快速了解油品的静电安全性、电气绝缘性、纯净性等性能；采用新的接地技术，可用于最极端的工业环境；获 EN61326-1、EN61000-6-4 电磁兼容认证；相对传统介电常数测量技术数据检测精度提升 2 个数量等级。HWR-580M 易于安装，简单的即插即用数据接口可连接到现场的显示和监控系统。

### 酸值、电阻率、温度的测量范围和精度如何？

酸值测量范围 0.000…1.000 mgKOH/g（分辨率 0.001 mgKOH/g，准确度典型值 10% 或 0.05 mgKOH/g 二者取大者）；电阻率 6×10^9~6000×10^9 Ω·cm（分辨率 0.1×10^9 Ω·cm，准确度典型值 10% 或 1×10^9 Ω·cm 二者取大者）；温度 -40…85℃（分辨率 0.1℃，准确度典型值 0.5℃）。注意区分：参数表的「温度测量范围 -40…85℃」与工作温度一致，而探头油温与 4-20mA 温度量程为 -40…120℃（油温），两处易混。产品页另宣称「10-15 分辨率，0.001% 细微变化可靠识别，比常见介电常数传感器精度提升 100 倍」（原文如此，含义不明，照录）。

### 通讯协议和 Modbus 寄存器是怎样的？

标准 RS485 接口，Modbus RTU 协议（GB/T19582-2008），主控设备为主机、HWR-580M 为从机，每次通信握手由主机发出访问请求、从机响应。串口参数：9600/8 位/无校验/1 位。功能码 04（0x04）读输入寄存器、06（0x06）写单个寄存器、16（0x10）写多个寄存器。CRC 校验为 CRC-16/MODBUS（多项式 x16+x15+x2+1），从地址码到数据结束；数据帧 10 位（起始位"0"有效、D0-D7 信息位、停止位"1"有效）。寄存器 5 个：0x0000 酸值、0x0002 电阻率、0x0004 介损电压、0x0006 温度（均 float ABCD 2 字、IEEE754 单精度）与 0x9000 地址（unsigned int 1 字，功能码 0x06）。出厂默认地址 1，范围 1~100，0 为广播地址。中英两版手册（同为 v1.0.1）寄存器表一致，见「技术参数」。

### 4-20mA 模拟输出怎么接线和换算？

按手册 §3.5：两路 4-20mA 三线制电流环模拟输出，Ch1 温度（℃）、Ch2 酸值（mgKOH/g），量程可按订单灵活选择（示例：4mA 对应 -40.0℃/0.0，12mA 对应 40.0℃/0.5，20mA 对应 120.0℃/1.0）。接线：红（1 脚）接 DC24V，黑（3 脚）接 GND，黄（5 脚）接用户 4-20mA 采样模块输入正端（该通道代表温度），橙（6 脚）接另一路采样模块输入正端（该通道代表酸值），两回路输出负端接回黑色 GND。负载电阻 RL1/RL2 需 ≤500Ω 且 ≥100Ω（建议 500Ω 高精度低温漂），此时 22V-28V DC 外部电源下可正常工作；切不可不带任何负载直接串联电流表测量。换算公式：T = (Iout-4)×(120.0-(-40.0))/(20-4) - 40.0；A = (Iout-4)×(1.0-0.0)/(20-4) + 0.0。可选配 LWDDU 智能显示仪表（自带 +24VDC 电源输出 P+、P- 端子，电源地 P- 与模拟输入信号地 C 端子不共地，需用屏蔽线短接）。注意：产品页对 5/6 脚定义为 5=4-20mA 油况（选配）、6=4-20mA 温度（选配），与手册 5=温度 ch1、6=酸值 ch2 不一致，矛盾照录（见「接口定义」）。

### 使用前和使用时有哪些注意事项？

测试或正常使用时，探头必须完全浸没油液，探头气孔位置不能有明显气泡，否则测量结果不能表征油样当前状况。使用前必须清洗：用石油醚清洗探头至表面无明显油渍，并用仪表气源吹干。实验室测试用 25mL 或更大容量量杯取油样，液面以刚好浸没安装管螺纹为宜。上电约 3 秒后可正常读取测量结果。完整测试步骤（5 步）见「技术参数」。

### 输出接口和供电如何？

默认信号接口 RS485（数字输出），可选配 4-20mA 三线制输出+RS485 接口（模拟量+数字量同时输出）与 4G 云端。工作电源 DC9V-30V（选择 4-20mA 输出时电压最低 DC20V），工作电流 <20mA + 负载电流。注意：手册对 4-20mA 回路给出「配 500Ω 负载时 22V-28V DC 下正常工作」的表述，与产品页「最低 DC20V」不一致，矛盾照录。

### 结构、材质和防护如何？

机械接口 G1/2" BSP，ED 氟胶密封圈 23.9×18.5×1.5mm，扭矩 25…30N·m；壳体 316 不锈钢，防护等级 IP65，重量约 260 克；电气接口 M8*1 6 芯公端，连接电缆 6 芯 2 米 UL20866 6*22AWG（弯头、直头可选）；容许工作压力 <10bar（更大压力请咨询 021-58073569）；工作温度 -40…85℃，探头油温 -40…120℃。

### 适用哪些油品和应用场合？

适用油品：润滑油、液压油、齿轮箱油、发动机油、燃油、透平油、变压器油（适用于大多数矿物质油、合成和半合成油）；概述另提及可实时、在线测量汽油、柴油、煤油等石油产品变化。应用场合：电力能源、矿山钢铁冶金、船舶铁路、制造行业液压润滑设备、石油化工。

## 技术参数

### 测量指标（产品页参数表）

| 项目 | 数值 |
|---|---|
| 酸值测量范围 | 0.000…1.000 mgKOH/g |
| 酸值分辨率 | 0.001 mgKOH/g |
| 酸值准确度（典型值） | 10% 或 0.05 mgKOH/g 二者取大者 |
| 电阻率测量范围 | 6×10^9~6000×10^9 Ω·cm |
| 电阻率分辨率 | 0.1×10^9 Ω·cm |
| 电阻率准确度（典型值） | 10% 或 1×10^9 Ω·cm 二者取大者 |
| 温度测量范围 | -40…85℃（与工作温度一致） |
| 温度分辨率 | 0.1℃ |
| 温度准确度（典型值） | 0.5℃ |
| 精度宣称 | 「10-15 分辨率、0.001%、比介电常数传感器精度提升 100 倍」（产品页宣称，未经独立验证） |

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
| 检测/反馈内容 | 氧化剂、水、杂质、酸值、碱值、磨损颗粒、粘度变化、油温 |
| 应用行业 | 电力能源、矿山钢铁冶金、船舶铁路、制造行业液压润滑设备、石油化工 |
| 容许工作压力 | <10bar（更大压力请咨询 021-58073569） |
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

两处来源对 5/6 脚定义不一致，并列照录（不判定）：

| 针脚 | 线色 | 中英产品页 | 中英手册 §3.5.3 / §4.1 |
|---|---|---|---|
| 1 | 红色 | +24V DC | +24VDC |
| 2 | 白色 | RS485+/A | RS485+/A |
| 3 | 黑色 | GND | GND（英文手册作 24VGND） |
| 4 | 绿色 | RS485-/B | RS485-/B |
| 5 | 黄色 | 4-20mA 油况（选配） | 4-20mA ch1 温度 |
| 6 | 橙色 | 4-20mA 温度（选配） | 4-20mA ch2 酸值 |

注：温度通道所在引脚两处冲突（产品页 6 脚 vs 手册 5 脚），且产品页「油况」与手册「酸值」命名不一，照录不判定。

### MODBUS 寄存器表（中英手册一致）

| 参量 | 起始地址 | 功能码 | 字长 | 数据类型 |
|---|---|---|---|---|
| 酸值 | 0x0000 | 0x04 | 2 | float ABCD（IEEE754），单位 mgKOH/g |
| 电阻率 | 0x0002 | 0x04 | 2 | float ABCD（IEEE754），单位 10^9 Ω·cm |
| 介损电压 | 0x0004 | 0x04 | 2 | float ABCD（IEEE754），单位 V |
| 温度 | 0x0006 | 0x04 | 2 | float ABCD（IEEE754），单位 ℃ |
| 地址 | 0x9000 | 0x06 | 1 | unsigned int |

注：中英两版手册（同为 v1.0.1）寄存器表一致；英文手册表 3 在提取文本中序号/地址/字长/内容混排交错，本文已按手册排版还原。

### 读写报文示例（手册表 4-6）

| 操作 | 请求帧（十六进制） | 响应帧（十六进制） |
|---|---|---|
| 读取全部测量值（中英手册） | `01 04 00 00 00 08 F1 CC` | `01 04 10 3E 6A CC 78 45 8D AE F2 3F C4 92 95 41 E7 4A E4 E3 9E` |
| 查询地址（广播地址 0） | `00 04 90 00 00 01 1D 1B` | `00 04 02 00 01 45 30` |
| 修改地址（地址 1→2） | `01 06 90 00 00 02 25 0B` | `01 06 90 00 00 02 25 0B`（原样回显） |

表 4 响应示例对应测量值：酸值 0.2292956 mgKOH/g、电阻率 4533.868×10^9 Ω·cm、介损电压 1.535723 V、温度 28.91157℃（`3E 6A CC 78` / `45 8D AE F2` / `3F C4 92 95` / `41 E7 4A E4`）。

### 4-20mA 输出定义与换算（手册 §3.5）

| 通道 | 指标 | 4mA | 12mA | 20mA | 换算公式 |
|---|---|---|---|---|---|
| Ch1 | 温度 | -40.0℃ | 40.0℃ | 120.0℃ | T = (Iout-4)×(120.0-(-40.0))/(20-4) - 40.0 |
| Ch2 | 酸值 | 0.0 mgKOH/g | 0.5 mgKOH/g | 1.0 mgKOH/g | A = (Iout-4)×(1.0-0.0)/(20-4) + 0.0 |

注：上表量程为手册示例，Ch1/Ch2 量程可根据订单灵活选择。负载电阻 RL1/RL2 需 ≤500Ω 且 ≥100Ω，建议 500Ω 高精度低温漂采样电阻，此时 22V-28V DC 外部电源下正常工作；切不可不带任何负载直接串联电流表测 4-20mA 电流值。可选配 LWDDU 智能显示仪表（自带 +24VDC 电源输出 P+、P- 端子；电源地 P- 与模拟输入信号地 C 端子不共地，需用屏蔽线短接；接线前务必校验接线顺序，否则可能因短路、过电压损坏仪器）。

### 测试步骤（手册 §4.2）

1. 按手册图 6 连接好测试线路。
2. 设置通讯软件，测试整个线路通讯连接是否正常；正常则执行步骤 3，不正常则仔细检查线路连接、排除故障。
3. 用石油醚清洗 HWR-580M 探头，直到探头表面无明显油渍，并用仪表气源吹干（使用前必须执行此步骤）。
4. 用 25mL 或更大容量量杯取适量油样，液面以刚好浸没 HWR-580M 安装管螺纹为宜，探头气孔部位不能有明显气泡。
5. 连接好 HWR-580M，上电测试（约 3 秒后可正常读取测量结果）。

## 数据说明

- 本文档整理自 4 份 PDF（2026-12-06 精修）：中文产品页《HWR-580M 酸值电阻率传感器 V1.2》、中文用户手册 v1.0.1（编制时间 2023-05-28）、英文用户手册 v1.0.1、英文产品页。手册依据 GB/T19582-2008。
- 机器提取文本由 pdftotext（UTF-8）逐字节完整转档，未删改任何内容；旧 draft 页面的机器文本块因早期提取设置不完整（存在截断与漏字），本次已全部替换为完整转档。
- 源文件内部矛盾照录（不判定）：① 5/6 脚定义两处不一致：中英产品页 5=4-20mA 油况（选配）、6=4-20mA 温度（选配）vs 中英手册 §3.5.3/§4.1 黄(5)=4-20mA ch1 温度、橙(6)=ch2 酸值——温度通道所在引脚冲突，且「油况」与「酸值」命名不一；② 电磁兼容标准两处不一致：特点页 EN61326-1、EN61000-6-4 vs 参数表 EN 61000-6-4、EN 61000-6-2；③ 温度范围表述易混：参数表「温度测量范围 -40…85℃」与工作温度一致，而探头油温与 4-20mA 温度量程为 -40…120℃（油温），两处需区分；④ 英文产品页翻译错误多处：「HWR-580MAcid」缺空格、「paraffin」（中文页为「煤油」，误译为石蜡）、「Specificities」（应为 Features）、「Appliance」（应为 Applications）、「Representations」（声明）、表 1「causality/uncalibrated/8 place/1 place」（参数/无校验/8 位/1 位）、表 8「norm」（指标）等机翻残留；⑤ 英文产品页 p4 电话「139173371469」为 12 位（中文页 13917337146 为 11 位），疑排版误；⑥ 英文产品页页脚网址 www.luwatech.com.cn，与手册及中文产品页的 www.luwatech.com 不一致；⑦ 产品页尾页 NAP 为旧地址「浦东新区康桥东路 333 号 5 栋南门 2 楼」（英文页 2F, South Gate, Building 5, No. 333 Kangqiao East Road），属过时印刷信息，公司现行地址见 company.md；⑧ 供电表述：产品页「选择 4-20mA 输出，电压最低 DC20V」vs 手册「配 500Ω 负载时 22V-28V DC 下正常工作」。
- 产品页宣称的「10-15 分辨率」「0.001% 细微变化可靠识别」「精度比常见介电常数传感器提升 100 倍」「数据检测精度提升 2 个数量等级」等指标未经独立验证，照录。
- 手册 Fig.5 界面示例（中英一致）：酸值 0.228815 mgKOH/g、电阻率 4536.77×10^9 Ω·cm、介损电压 1.53529 V、温度 28.2722℃；表 4 报文示例对应值：酸值 0.2292956、电阻率 4533.868×10^9、介损电压 1.535723 V、温度 28.91157℃（两组为手册内不同示例数据）。
- 英文手册表 3 寄存器表在提取文本中序号/地址/字长/内容混排交错，本文已按手册排版还原。

## 原始文档

- `HWR-580M酸值电阻率传感器V1.2 -罗湾.pdf`（0.5 MiB，官网托管）
- `HWR-580M 油品特性传感器用户手册 v1.0.1.pdf`（1.0 MiB，官网托管）
- `HWR-580M 油品特性传感器用户手册 v1.0.1 - EN.pdf`（0.9 MiB，官网托管）
- `HWR-580M酸值电阻率传感器V1.2 -罗湾 - EN.pdf`（0.4 MiB，官网托管）
## 机器提取文本

### 来源文件：HWR-580M酸值电阻率传感器V1.2 -罗湾.pdf

```text
上海罗湾实业有限公司
HWR-580M 酸值电阻率传感器
概述
HWR-580M 酸 值 电 阻 率 传 感 器 ， 采 用 EIS （Electrochemical Impedance Spectroscopy）阻抗谱 测量技术连续监测、测量和报告油液酸值，同时也 监测油液的电阻率和油温。相对于传统市面常见 的介电常数测量技术，EIS 阻抗谱技术在数据检测 精度上提升 2 个数量等级。HWR-580M 也能实时、 在线测量各类润滑油、液压油、压缩机油、汽油、 柴油、煤油等石油产品变化。
HWR-580M 易于安装，简单的即插即用数据 接口可以连接到现场的显示和监控系统。
通过简单的安装和使用，HWR-580M 实时洞察您的设备状况，帮助避免潜在的故障，消 除不必要的维护，降低您的运营成本。
特点
⚫ EIS 阻抗谱测量技术
捕捉油液的酸值变化
⚫ 电阻率监测
通过实时监测快速了解油品的静电安全性、电气绝缘性、纯净性等性能
⚫ 升级的精度和灵敏度保障
10-15 分辨率，0.001%细微变化可靠识别，比常见介电常数传感器精度提升 100 倍
⚫ 可靠、坚固
采用新的接地技术，可用于最极端的工业环境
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

参数

酸值指标： 酸值测量范围 酸值分辨率 酸值准确度（典型值） 电阻率指标： 电阻率测量范围 电阻率分辨率 电阻率准确度（典型值） 温度指标： 温度测量范围 温度分辨率 温度准确度（典型值） 其他参数 适用油品 反馈内容 输出 工作电源 工作电流

0.000…1.000 mgKOH/g 0.001 mgKOH/g 10% 或 0.05 mgKOH/g 二者取大者
6×109~6000×109Ω·cm 0.1×109Ω·cm 10%或 1×109Ω·cm 二者取大者
-40…85℃ 0.1℃ 0.5℃
适用于大多数矿物质油、合成和半合成油 氧化剂、水、杂质、酸值、碱值、磨损颗粒、粘度变化，油温 RS485 数字输出，可选配（4-20mA 模拟输出、4G 云端） DC9V-30V（如选择 4-20mA 输出，电压最低 DC20V） <20mA+负载电流

2/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商

容许工作压力 工作温度 探头油温 机械接口 密封材料 扭矩 电气接口 连接电缆 壳体材料 防护等级 重量 电磁兼容标准
外形尺寸（mm）

上海罗湾实业有限公司
<10bar（更大压力请咨询 021-58073569） -40…85℃ -40…120℃ G1/2” BSP ED 氟胶密封圈 23.9*18.5*1.5mm 25…30Nm M8*1 6 芯 6 芯 2 米 UL20866 6*22AWG （弯头、直头可选） 316 不锈钢 IP65 约 260 克 EN 61000-6-4 EN 61000-6-2

接线（M8 公端）

1）红色 2）白色 3）黑色 4）绿色 5）黄色 6）橙色

+24V DC RS485+/A GND RS485-/B 4-20mA 油况（选配） 4-20mA 温度（选配）

注：传感器默认信号接口 RS485，可选配 4-20mA 三线制输出+RS485 接口（模拟量+数字量 同时输出）。
3/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商

上海罗湾实业有限公司
上海罗湾实业有限公司 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋南门 2 楼 TEL：13917337146 微信 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com 油品检测仪器专业供应商
4/4 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路 333 号 5 栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com
http://www.luwatech.com 油品分析仪器专业供应商


```

### 来源文件：HWR-580M 油品特性传感器用户手册 v1.0.1.pdf

```text
HWR-580M 油品特性传感器用户手册
HWR-580M 油品特性传感器
用户手册
（v1.0.1）

1

www.luwatech.com

HWR-580M 油品特性传感器用户手册
编制单位：上海罗湾实业有限公司 编制时间：2023 年 05 月 28 日 文件版本：1.0.1
欢迎访问我公司网站：www.luwatech.com
声明
未经上海罗湾实业有限公司书面许可，任何人不得以任何形式或手段对本手 册的任何部分进行复制，也不得将本手册内容传达给第三方。
本手册对 HWR-580M 油品特性传感器(以下均称为 HWR-580M)有关使用方 法进行说明，包括以下四个部分： 1. 测试工具； 2. 配置连接； 3. 通讯规约； 4. 测试说明。

2

www.luwatech.com

HWR-580M 油品特性传感器用户手册
1 测试工具
1.1 硬件工具 ① 带有 USB 接口的 PC 机； ② HWR-580M 传感器； ③ 测试油样； ④ M8 6 芯电缆； ⑤ USB-RS485 转换器； ⑥ +24V 直流稳压电源。
1.2 软件工具 ① USB-RS485 转换器驱动
PL2303_Prolific_DriverInstaller_v110.rar
② 串口通讯软件
ModbusPoll6.3.rar
用户若有需要，相关软件可向我公司技术人员索取。

3

www.luwatech.com

HWR-580M 油品特性传感器用户手册
2 配置连接
2.1 安装串口驱动和串口通讯软件 建议在安装软件前关闭电脑上的杀毒软件，否则会报错或丢失文件，导致安
装失败。
2.1.1 安装串口驱动 用户根据所用串口通讯软件，安装对应的驱动程序。驱动安装后，可在计算
机->管理->设备管理器->端口目录下查看安装结果，安装成功后的界面如图 1 所示：

图 1 串口驱动安装成功界面

4

www.luwatech.com

HWR-580M 油品特性传感器用户手册
2.1.2 安装串口通讯软件 按照 Modbus Poll 软件提示安装并设置。

图 2 Modbus Poll 软件串口设置

5

www.luwatech.com

HWR-580M 油品特性传感器用户手册

图 3 Modbus Poll 软件读/写设置

6

www.luwatech.com

HWR-580M 油品特性传感器用户手册

图 4 Modbus Poll 软件数据显示设置

7

www.luwatech.com

HWR-580M 油品特性传感器用户手册

图 5 Modbus Poll 软件通讯界面
图 5 显示数据表示：酸值 0.228815 mgKOH/g，电阻率 4536.77×109 Ω·cm，介损 电压 1.53529 V，温度 28.2722 ℃。

8

www.luwatech.com

HWR-580M 油品特性传感器用户手册
2.2 通讯线路连接
按照图 6 所示连接好通讯线路。接通电源后 3 秒左右可以正常读取测量结果。 特别注意的是，测试或正常使用情况下务必使 HWR-580M 探头部分完全浸没油 液（探头气孔位置不能有气泡），否则测量结果不能表征油样的当前状况。

图 6 通讯线路连接示意图

9

www.luwatech.com

HWR-580M 油品特性传感器用户手册
3 通讯规约
HWR-580M 对外提供标准的 RS485 通讯接口，采用 Modbus RTU 通讯协议 与主机进行通讯。在一个完整的在线监测系统中，主控设备作为主机，HWR-580M 作为从机。每一次通信握手总是由主机发出访问请求，从机响应。
使用规范标准：《GB/T19582-2008 基于 Modbus 协议的工业自动化网络规范》。

3.1 数据格式

3.1.1 数据帧格式 HWR-580M 发送的每个字节（帧）格式完全遵循 GB/T19582-2008 标准的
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

HWR-580M 油品特性传感器用户手册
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

HWR-580M 油品特性传感器用户手册

3.3 数据读取

读取 HWR-580M 数据报文示例[ HWR-580M 地址为 1， 酸值 0.2292956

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

表 4 读取 HWR-580M 数据报文示例

12

www.luwatech.com

HWR-580M 油品特性传感器用户手册
3.4 地址设置 HWR-580M 出厂默认地址为 1，地址设置范围为 1～100, 0 为广播地址。

3.4.1 查询地址

查询地址报文示例[ HWR-580M 当前地址为 1。]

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

表 5 查询 HWR-580M 地址报文示例

响应 （十六进制） 00 04 02 00 01 45 30

3.4.2 修改地址

修改地址报文示例[ HWR-580M 地址由 1 改为 2。]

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

表 6 修改 HWR-580M 地址报文示例

响应

（十六进制） 01 06 90 00 00 02 25 0B

13

www.luwatech.com

HWR-580M 油品特性传感器用户手册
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

3.5.3 4-20mA 输出连接 HWR-580M 采用三线制 4-20mA 电流环模拟输出方式，接线示意如下:

图 8 4-20mA 电流环连接示意图

注意： 1） 红色线（对应 M8 接头 1 脚）接 DC24V； 2） 黑色线（对应 M8 接头 3 脚）接 GND; 3） HWR-580M 具有两路 4-20mA 三线制模拟量输出，通道 1 代表温度，通道 2 代表酸值（或
按订单需求）； 4） 黄色线（对应 M8 接头 5 脚）接用户的 4-20mA 采样模块输入正端子；同时该回路输出
负端子接回至黑色线 GND，构成 4-20mA 电流环路；此通道代表温度； 5） 橙色线（对应 M8 接头 6 脚）接用户的另外一路 4-20mA 采样模块输入正端子；同时该
回路输出负端子接回至黑色线 GND，构成 4-20mA 电流环路；此通道代表酸值；

14

www.luwatech.com

HWR-580M 油品特性传感器用户手册
6） 特别注意：用户需要确认 4-20mA 回路负载电阻 RL1 和 RL2 是否已包含在用户方的 4-20mA 采集模块内部，或者 PLC 4-20mA 输入通道内部，切不可不带任何负载直接在 该回路串联电流表测 4-20mA 电流值；
7） 负载电阻（RL1，RL2） 为达到 HWR-580M 额定工作特性，负载电阻 RL1 和 RL2 需≤500Ω且≥100Ω，我们建 议用户选用 500Ω高精度、低温漂采样电阻。此时，HWR-580M 可以在 22V-28V DC 外 部电源下正常工作。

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

HWR-580M 油品特性传感器用户手册
3.5.5 LWDDU 智能仪表 为方便用户现场使用，HWR-580M 可选配 LWDDU 智能显示仪表。

图 9 LWDDU 智能仪表
仪表自带+24VDC 电源输出（P+、P-端子），HWR-580M 无需再外接电源。 电源地（P-端子）与模拟输入信号地（C 端子）不共地，需要用一根屏蔽线短接。

图 10 仪表端子与 HWR-580M 电缆连接图
警告：请务必检验以上接线顺序正确，谨慎操作，否则将可能接线错误而引起
短路、过电压等原因损坏仪器，造成无法通讯。

16

www.luwatech.com

HWR-580M 油品特性传感器用户手册
4 测试说明
4.1 接线定义 HWR-580M 尾部具有一个 M8 1*6 连接器（公端），其接口定义如下：

图 11 连接器接口定义

1— 红色 +24VDC 2— 白色 RS485+ / A 3— 黑色 24VGND 4— 绿色 RS485- / B 5— 黄色 4-20mA ch1 6— 橙色 4-20mA ch2

4.2 测试步骤
步骤 1：按照图 6 连接好测试线路。 步骤 2：设置通讯软件，测试整个线路通讯连接是否正常。正常，则执行步骤 3；
不正常，则仔细检查线路连接，排除故障。 步骤 3：用石油醚清洗 HWR-580M 探头，直到探头表面无明显油渍，并用仪表
气源吹干。HWR-580M 使用前必须执行此步骤操作。 步骤 4：用 25mL 或更大容量的量杯取适量油样，油液液面高度以刚好浸没
HWR-580M 安装管螺纹为宜，探头气孔部位不能有明显气泡。 步骤 5：连接好 HWR-580M，上电测试。

17

www.luwatech.com


```

### 来源文件：HWR-580M 油品特性传感器用户手册 v1.0.1 - EN.pdf

```text
HWR-580MOil Characterisation Sensor User Manual
HWR-580MOil Characterisation Sensor
user manual
（v1.0.1）

1

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
Preparation unit: ShangHai LUWATECH Industrial Co.,Ltd. Preparation time: 2023.05.28 File Version: 1.0.1
Welcome to visit our website: www.luwatech.com
Representations
No part of this manual may be reproduced in any form or by any means or communicated to a third party without the written permission of ShangHai LUWATECH Industrial Co.,Ltd.
This manual explains how to use the HWR-580M Oil Characteristics Sensor (hereinafter referred to as the HWR-580M), and consists of the following four sections: 1. testing tools; 2. configuration connections; 3. communication protocols; 4. test instructions.

2

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
1 Test Tools
1.1 Hardware Tools ① PC with USB interface; ② HWR-580M sensor; ③ Test oil sample; ④ M8 6-core cable; ⑤ USB-RS485 converter; ⑥ +24V DC regulated power supply.
1.2 Software tool ① USB-RS485 Converter Driver
PL2303_Prolific_DriverInstaller_v110.rar
② serial communications software
ModbusPoll6.3.rar
If users need, related software can be obtained from our technical staff.

3

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
2 Configuring Connections
2.1 Installation of serial drivers and serial communication software It is recommended that you close the antivirus software on your
computer before installing the software, otherwise it may report errors or lose files and cause the installation to fail.
2.1.1 Installing the serial port driver Users should install the corresponding driver according to the serial
port communication software used. After the driver is installed, you can check the installation result under Computer->Management->Device Manager->Port Directory, and the interface after successful installation is shown in Figure 1:

Figure 1 Serial Driver Installation Successful Interface

4

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
2.1.2 Installation of serial communication software Follow the Modbus Poll software prompts for installation and setup.

Figure 2 Modbus Poll Software Serial Port Settings

5

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual

Figure 3 Modbus Poll Software Read/Write Settings

6

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual

Figure 4 Modbus Poll Software Data Display Settings

7

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual

Figure 5 Modbus Poll Software Communication Interface
Fig. 5 shows data indicating: acid value 0.228815 mgKOH/g, resistivity 4536.77 × 109 Ω-cm, dielectric loss voltage 1.53529 V, and temperature 28.2722 ℃.

8

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
2.2 Communication line connection
Connect the communication lines as shown in Figure 6. Measurement results can be read normally about 3 seconds after the power is turned on. Special attention should be paid to the fact that the HWR-580M probe must be completely submerged in the oil (no air bubbles at the probe's air holes) during testing or normal use, otherwise the measurement results will not be able to characterise the current condition of the oil sample.

Figure 6 Schematic diagram of communication line connection

9

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
3 Communication protocol
HWR-580M provides standard RS485 communication interface externally and uses Modbus RTU communication protocol to communicate with the host. In a complete online monitoring system, the master control device acts as the host and HWR-580M acts as the slave. Each communication handshake is always an access request from the host and a response from the slave.
Use specification standard: ‘GB/T19582-2008 Industrial Automation Network Specification Based on Modbus Protocol’.

3.1 Data format

3.1.1 Data frame format HWR-580M sends each byte (frame) format fully comply with the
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

HWR-580MOil Characterisation Sensor User Manual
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

3.2.3 Modbusoperable register

No. starting function word Stored content

clarification

address code length

0x0000 1

2

0x0002

04

0x0004

3

4

0x0006

acid value 2

data type ：float ABCD ; unit ： mgKOH/g

2 resistivity

data type ：float ABCD ; unit ：109Ω·cm

2 Dielectric Loss data type ：float ABCD ; unit ：V

Voltage

2 temp

data type ：float ABCD ; unit ：℃

0x04

5

0x9000

0x06

1 address

data type ：unsigned int

Note: float single-precision floating-point data, compliant with IEEE754 standard

Table 3 Modbus operable registers

11

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual

3.3 Data retrieval

Example of reading HWR-580M data message [ HWR-580Maddress is 1， acid

value 0.2292956 mgKOH/g，resistivity 4533.868×109 Ω·cm，Dielectric Loss Voltage 1.535723

V，temp 28.91157 ℃。]

request

responsive

domain name

(hexadecimal)

domain name

(hexadecimal)

address

01

address

01

function code

04

function code

04

data home address

00

Number of data

10

Hi

bytes

data home address

00

3E

Lo

Number of data

00

6A

words Hi

acid value

Number of data

08

CC

words Lo

CRC16 Lo

F1

78

CRC16 Hi

CC

45

8D resistivity
AE

F2

3F

Dielectric Loss

C4

Voltage

92

95

41

E7 temp
4A

E4

CRC16 Lo

E3

CRC16 Hi

9E

Table 4 Example of reading HWR-580M data message

12

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
3.4 Address Settings The factory default address of HWR-580M is 1. The address setting range is 1 to
100, and 0 is the broadcast address.

3.4.1 Enquiry Address

Example of a query address message [ HWR-580M current address is 1.]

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

function code

04

function code

04

start address Hi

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

Table 5 Example of query HWR-580M address message

3.4.2 Change address

Example of a Modify Address Message [ HWR-580M address changed from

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

Table 6 Example of Modifying the HWR-580M Address Message

13

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
3.5 4-20mA analogue output
3.5.1 4-20mA Output Channel Definition Ch1 is the temperature (°C) Ch2 is the acid value (mgKOH/g)

3.5.2 4-20mA Range Definition

Iout
Ch1（℃） Ch2（mgKOH/g）

4mA
-40.0 0.0

12mA
40.0 0.5

20mA
120.0 1.0

Note: According to the user's order, ch1 and ch2 ranges can be selected flexibly, the above table is an example.

Table 7 4-20mA Range Definitions

3.5.3 4-20mA output connection
HWR-580M adopts 3-wire 4-20mA current loop analogue output, the wiring schematic is as follows.

Figure 8 Schematic diagram of 4-20mA current loop connection

Attention: 1） The red wire (corresponding to pin 1 of M8 connector) is connected to DC24V; 2） Black wire (corresponding to M8 connector 3 pins) connects to GND; 3) HWR-580M has two
4-20mA three-wire analogue outputs. 3） HWR-580M has two 4-20mA 3-wire analogue outputs, channel 1 for temperature and channel
2 for acid value (or as per order); 4） The yellow wire (corresponding to pin 5 of the M8 connector) is connected to the positive

14

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
input terminal of the user's 4-20mA sampling module; at the same time, the negative output terminal of this loop is connected back to the black wire GND, constituting a 4-20mA current loop; this channel represents the temperature; 5） The orange wire (corresponding to M8 connector pin 6) connects to the user's input positive terminal of the other 4-20mA sampling module; at the same time, the output negative terminal of the loop is connected back to the black wire GND, constituting a 4-20mA current loop; this channel represents the acid value; 6） Special Note: Users need to make sure that the 4-20mA circuit load resistors RL1 and RL2 are included in the user's 4-20mA acquisition module, or in the PLC 4-20mA input channel, and should not connect an ammeter in series to the circuit to measure the 4-20mA current value without any load; 7） Load resistance (RL1, RL2) In order to achieve the rated operating characteristics of the HWR-580M, the load resistors RL1 and RL2 need to be ≤500Ω and ≥100Ω, and we recommend that users choose 500Ω high-precision, low-temperature-drift sampling resistors. At this point, HWR-580M can work normally under 22V-28V DC external power supply.

3.5.4 4-20mA Output conversion formula

norm

Measurement range

formulas

temp -40.0 … 120.0 ℃

T = ( Iout – 4 ) * (120.0-(-40.0)) / ( 20 – 4 ) - 40.0

acid value

0.0 … 1.0 mgKOH/g A = ( Iout – 4 ) * (1.0-0.0) / ( 20 – 4 ) + 0.0

Note: The above measurement ranges are examples for the convenience of the customer's understanding and are

subject to modification as agreed in the order.

Table 8 4-20mA Conversion Equation

15

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
3.5.5 LWDDU Smart Meter
For the convenience of users on-site use, HWR-580M can be equipped with LWDDU intelligent display meter.

Figure 9 LWDDU Smart Meter
The instrument comes with +24VDC power output (P+, P- terminals), HWR-580M does not need to be connected to an external power supply. The power supply ground (P- terminal) and analogue input signal ground (C terminal) are not common ground, and need to be shorted with a shielded wire.

Figure 10 Instrument terminal and HWR-580M cable connection diagram

warning：Please make sure to check the above wiring sequence is correct

and operate with caution, otherwise the instrument may be damaged due to short-circuit, over-voltage, etc. caused by wrong wiring, resulting in no communication.

16

www.luwatech.com

HWR-580MOil Characterisation Sensor User Manual
4 Test Description
4.1 Wiring Definitions
The HWR-580M has an M8 1*6 connector (male) on the end with the following interface definition:
1— red +24VDC 2— white RS485+ / A 3— black 24VGND 4— green RS485- / B 5— yellow 4-20mA ch1 6— orange 4-20mA ch2
Figure 11 Connector Interface Definition
4.2 Test step
Step 1: Connect the test line according to Figure 6. Step 2: Set up the communication software and test whether the whole line communication connection is normal. If it is normal, perform step 3; If not normal, double-check the line connection and troubleshoot the problem. Step 3: Clean the HWR-580M probe with petroleum ether until there are no visible oil stains on the probe surface, and blow it dry with the instrument air source. this step must be performed before the HWR-580M is used. Step 4: Use a 25mL or larger capacity measuring cup to take an appropriate amount of oil samples, the oil level to just submerge the HWR-580M mounting pipe threads as appropriate, the probe air hole parts can not have obvious air bubbles. Step 5: Connect the HWR-580M, power on the test.

17

www.luwatech.com


```

### 来源文件：HWR-580M酸值电阻率传感器V1.2 -罗湾 - EN.pdf

```text
ShangHai LUWATECH Industrial Co.,Ltd.

HWR-580MAcid Resistivity Sensor
Overview
The HWR-580M Acid Resistivity Sensor uses EIS (Electrochemical Impedance Spectroscopy) impedance spectroscopy technology to continuously monitor, measure, and report on the acid value of the oil, as well as the resistivity and temperature of the oil. Compared to traditional commercially available dielectric constant measurement technology, EIS impedance spectroscopy technology improves data detection accuracy by two orders of magnitude.HWR-580M is also capable of real-time, on-line measurement of all types of lubricating oils, hydraulic oils, compressor oils, gasoline, diesel fuel, paraffin and other petroleum product changes.
The HWR-580M is easy to install, with a simple plug-and-play data interface to connect to on-site display and monitoring systems.
Through simple installation and use, the HWR-580M provides real-time insight into the condition of your equipment, helping to avoid potential malfunctions, eliminate unnecessary maintenance, and reduce your operating costs.
Specificities
⚫ EIS impedance spectroscopy
Capturing changes in the acid value of fluids
⚫ Resistivity monitoring
Rapidly understand the electrostatic safety, electrical insulation, purity and other properties of the oil through real-time monitoring.
⚫ Upgraded Accuracy and Sensitivity Guarantee
10-15 resolution, 0.001% subtle changes reliably identified, 100 times more accurate than common dielectric constant sensors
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
⚫ 724h monitoring of oil conditions provides insight into the true state of equipment
⚫ Enables effective equipment management, improving reliability, efficiency and profitability
⚫ Reduces maintenance costs by accurately identifying oil service life
⚫ Reliably predicts optimal maintenance schedules, eliminating unnecessary maintenance and downtime
⚫ Ensure optimal oil condition and early warning of wear particles and damage before they occur, reducing breakdowns and damage, improving efficiency and extending equipment life
⚫ Reduce oil sampling and consumption, reducing laboratory analyses
⚫ Reduce carbon emissions and help protect the environment

Appliance

Applicable oils:

Power, Energy Mining, steel, metallurgy Shipbuilding, railway Manufacturing industry hydraulic, lubrication equipment Petroleum, chemical industry
Parameters

Lubricants, Hydraulic Fluids Gearbox oil Engine oils, fuels Turbine oil Transformer oil

Acid value indicator: Acid value measuring range Acid value resolution Acid value accuracy (typical) Resistivity indicators: Resistivity Measuring Range Resistivity Resolution Resistivity accuracy (typical) Temperature indicators: Temperature measuring range Temperature resolution Temperature accuracy (typical) Other parameters Applicable oils

0.000…1.000 mgKOH/g 0.001 mgKOH/g 10% or 0.05 mgKOH/g, whichever is greater.
6×109~6000×109Ω·cm 0.1×109Ω·cm 10% or 1×109Ω·cm, whichever is greater
-40…85℃ 0.1℃ 0.5℃
Suitable for most mineral, synthetic and semi-synthetic oils

2/4

ShangHai LUWATECH Industrial Co.,Ltd

Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL（FAX）: +86 021 58073569

E-mail：maorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier

ShangHai LUWATECH Industrial Co.,Ltd.

Feedback
Export
Operating power Operating current Allowance for work stress Operating temperature Probe oil temperature Mechanical interface Sealing material Torsion Electrical interface Connection cable Shell material Protection class Weight Electromagnetic compatibility standards

Oxidants, water, impurities, acid value, alkali value, wear particles, viscosity change, oil temperature RS485 digital output, optional (4-20mA analogue output, 4G cloud) DC9V-30V (minimum DC20V if 4-20mA output is selected) <20mA+ Load current <10bar(Please enquire for more pressure) -40…85℃ -40…120℃ G1/2” BSP ED fluoroelastomer sealing ring 23.9*18.5*1.5mm 25…30Nm M8*1 6 core 6 pole 2m UL20866 6*22AWG (elbow, straight optional) 316 stainless steels IP65 Approx. 260 g EN 61000-6-4 EN 61000-6-2

Overall Dimension (mm)

3/4

ShangHai LUWATECH Industrial Co.,Ltd

Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL（FAX）: +86 021 58073569

E-mail：maorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier

Wiring (M8 male)

ShangHai LUWATECH Industrial Co.,Ltd.

1）red 2）white 3）black 4）green 5）yellow
6）orange

+24V DC
RS485+/A
GND
RS485-/B
4-20mA Oil condition (optional) 4-20mA Temperature (optional)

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
