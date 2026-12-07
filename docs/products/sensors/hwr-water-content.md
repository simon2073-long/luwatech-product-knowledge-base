---
model: hwr-water-content
name_zh: 含水率传感器（油中水分）
name_en: HWR330B Water Content Oil Characterisation Sensor
category: 传感器
family: sensors
status: refined
published: 2026-12-03
updated: 2026-12-06
source_files:
  - { name: "含水率传感器技术资料 -罗湾luwatech 202305.pdf", size_mb: 8.5 }
  - { name: "HWR330 B油品特性传感器用户手册_v5.0.1.pdf", size_mb: 1.2 }
  - { name: "330B含水率传感器技术资料 -罗湾luwatech 202305 - EN.pdf", size_mb: 0.5 }
  - { name: "HWR330 B油品特性传感器用户手册_v5.0.1 - EN.pdf", size_mb: 0.6 }
---

# 含水率传感器（油中水分）

> HWR330B 是上海罗湾实业有限公司（LUWATECH）的油品含水率在线监测传感器，对油品水分含量的变化极其敏感，可同时检测油中溶解水、游离水及乳化水，7×24 小时实时连续在线监测油品含水率指标。含水率测量范围可选 0-5%/0-10%/0-20%（可定制），准确度 0.3%（典型）/0.5%（最大），分辨率 0.1%；温度测量范围 -40…120℃（准确度 0.3℃ 典型 / 0.5℃ 最大，分辨率 0.1℃）；默认输出 RS485（Modbus RTU），可选配两路 4-20mA 三线制模拟输出（Ch1 温度、Ch2 含水率）。工作电源 DC9V-28V，机械接口 G1/2" BSP，防护等级 IP66，重量 250 克。

## 常见问题速查

### HWR330B 测什么？工作原理是什么？

HWR330B 用于在线测量油品含水率与油温，对油液提供 360° 全方位的实时在线监测。其主要特点：

- 对水分污染极具敏感性
- 同时检测油中溶解水、游离水及乳化水——溶解水即溶解于油中的水分；游离水以水滴形式悬浮或沉积于油中；乳化水与油形成乳状液
- 高达 10-15 测量依据，可在各种苛刻条件下精确测量（原文如此，含义见「数据说明」④）
- 特殊的接地技术，极其可靠、坚固
- 精心设计的探头结构，极易清洗
- 全球商业及技术标准认证；7×24 小时、365 天随时掌握设备油品品质

### 含水率和温度的测量范围与精度如何？

| 指标 | 测量范围 | 准确度 | 分辨率 |
| --- | --- | --- | --- |
| 含水率 | 0-5%、0-10%、0-20%（可定制） | 0.3%（典型）/ 0.5%（最大） | 0.1% |
| 温度 | -40…120℃ | 0.3℃（典型）/ 0.5℃（最大） | 0.1℃ |

注：温度在官方资料中三处并存（测量范围 -40…120℃、工作温度 -40…85℃、耐受油温 -40…120℃），见「数据说明」③。

### 输出接口和供电如何？

- 数字输出：RS485（Modbus RTU 从机；功能码 04 读输入寄存器、06 写单个寄存器、16 写多个寄存器）
- 模拟输出：两路 4-20mA 三线制电流环（选配；Ch1 温度、Ch2 含水率）
- 工作电源：DC9V-28V
- 工作电流：<6mA + 负载电流
- 手册另述：负载电阻 100-500Ω 时可在 22V-28V DC 下正常工作（见「数据说明」②）

### 接线（M8 公端）怎么接？

| 引脚 | 线色 | 定义 |
| --- | --- | --- |
| 1 | 红色 | +24VDC |
| 2 | 白色 | RS485-A |
| 3 | 黑色 | 24VGND |
| 4 | 绿色 | RS485-B |
| 5 | 黄色 | 4-20mA CH1（温度） |
| 6 | 粉色（产品页）/ 橙色（手册；旧款蓝色线） | 4-20mA CH2（含水率） |

### Modbus 通讯参数是什么？有哪些寄存器？

- 波特率 9600，数据位 8，无校验，停止位 1；数据帧 10 位（起始位 + 8 信息位 + 停止位）
- CRC 校验：CRC-16/MODBUS（x16+x15+x2+1），从「地址码」开始到「数据」结束
- 协议标准：GB/T19582-2008（基于 Modbus 协议的工业自动化网络规范）
- 从机地址：出厂默认 1，可设范围 1～100，0 为广播地址

| 起始地址 | 功能码 | 字长 | 存储内容 | 数据类型 / 单位 |
| --- | --- | --- | --- | --- |
| 0x0000 | 04 | 2 | 温度 | float ABCD / ℃ |
| 0x0002 | 04 | 2 | 介电常数 | float ABCD / - |
| 0x0004 | 04 | 2 | 含水率 | float ABCD / % |
| 0x0006 | 04 | 2 | 油品品质 | float ABCD / - |
| 0x0008 | 04 | 2 | 含水指标 | float ABCD / - |
| 0x000A | 04 | 2 | 电容 | float ABCD / pF |
| 0x9000 | 06 | 1 | 地址 | unsigned int |

注：float 为 IEEE754 单精度浮点（ABCD 字节序）。读取 6 个测量值的请求报文示例：`01 04 00 00 00 0C F0 0F`；查询地址（广播）：`00 04 90 00 00 01 1D 1B`；修改地址为 2：`01 06 90 00 00 02 25 0B`。

### 4-20mA 模拟输出如何定义和换算？

- Ch1：温度（℃）；Ch2：含水率（%）——手册另列举介电常数、油品品质、含水指标可作为 Ch2（见「数据说明」⑥）
- 量程示例（可按订单灵活选择）：

| Iout | Ch1 温度 | Ch2 含水率 |
| --- | --- | --- |
| 4mA | -40.0℃ | 0.0% |
| 12mA | 40.0℃ | 5.0% |
| 20mA | 120.0℃ | 10.0% |

- 换算公式（示例量程）：T = (Iout-4)×160/(20-4)-40.0；W = (Iout-4)×10/(20-4)+0.0
- 三线制接线：红（1 脚）接 DC24V，黑（3 脚）接 GND，黄（5 脚）/橙（6 脚）接采样模块输入正端子，回路负端子接回 GND
- 负载电阻 RL 需 ≥100Ω 且 ≤500Ω（建议 500Ω 高精度、低温漂采样电阻）；切勿不带任何负载直接串联电流表测电流

### 结构、材质和防护如何？

| 参数 | 值 |
| --- | --- |
| 机械接口 | G1/2" BSP |
| 电气接口 | M8*1 6 芯 |
| 连接电缆 | 6 芯 2 米，UL20866 6*22AWG |
| 壳体材料 | 316 不锈钢 |
| 防护等级 | IP66 |
| 重量 | 250 克 |
| 容许工作压力 | <100bar |
| 工作温度 | -40…85℃ |
| 耐受油温 | -40…120℃ |
| 电磁兼容标准 | EN 61000-6-4:2007、EN 61000-6-2:2005 |

### 如何安装？

- 通过具有 G1/2" 内螺纹的标准对接法兰，安装在管路或箱壁处
- 信号显示与传输：定制显示器就地显示，或经 RS485 串行通信电缆、4-20mA 模拟输出、开关量报警输出接入远方监控设备
- 探头必须完全浸没油液（气孔位置无气泡），否则测量结果不能表征油样当前状况；上电约 2s 后可正常读取测量结果
- 可选配 DDU 智能显示仪表：仪表自带 +24VDC 电源输出（P+、P- 端子），传感器无需外接电源；电源地（P-）与模拟输入信号地（C）不共地，需用屏蔽线短接

### 适用哪些油品和应用场合？

- 适用油品：润滑油、液压油、齿轮箱油、机油、燃油、绝缘油、透平油、各类轻油、重油等
- 应用场合：油田/炼油；风电/水电/火电/核电/输变电；工程机械车辆；航空/航海；铁路/公路运输；钢铁/冶金；油品存储仓库/油站；工业生产线

### 如何订货？有哪些附件？

订货号示例 HWR330B-A3BCG4：

| 位 | 代码 | 含义 |
| --- | --- | --- |
| 监测指标 | A | 含水率 + 油温 |
| 信号输出 | 3（1=RS485；2=4-20mA；3=RS485+4-20mA） | RS485 + 两路 4-20mA |
| 通道 1 | B | 温度 -40…120℃ |
| 通道 2 | C（D=0…10%；E=0…20%；F=其他） | 含水率 0…5% |
| 接头规格 | G | G 1/2" ISO |
| 电缆长度 | 4 | 2 米 |

| 附件 | 订货编号 |
| --- | --- |
| USB 转 RS485 数据调试线 | LWUR001 |
| 密封垫圈 | LWO001 |
| 离线测量模块 | LWOT001 |
| 连接电缆 2 米，M8 螺纹连接，90°弯头 | LWCB001 |
| 上位机软件 | LWOV600 |
| 显示与控制单元、定制显示器 | LWDP001 |

### 测试前需要做什么准备？

1. 硬件工具：带 USB 接口的笔记本电脑或台式电脑、HWR330B 一只、测试油样一份、2 米 M8 6 芯电缆、USB-RS485 转换器、+24V 直流稳压电源
2. 软件工具：USB-RS485 转换器驱动（PL2303_Prolific_DriverInstaller_v110）、串口通讯软件 Modbus Poll（安装前建议关闭杀毒软件）
3. 步骤 1：按通讯线路连接图连接好测试线路
4. 步骤 2：设置通讯软件，测试整个线路通讯是否正常；不正常则仔细检查线路，排除故障
5. 步骤 3：用石油醚清洗探头至表面无明显油渍，并用仪表气源吹干（使用前必须执行此步骤）
6. 步骤 4：用 25mL 或更大容量量杯量取适量油样，液面高度以刚好浸没安装管螺纹为宜，探头气孔部位不能有明显气泡
7. 步骤 5：连接好传感器，上电测试（约 2s 后正常读取测量结果）

### 在线监测油中水分有什么意义？

- 对润滑油和液压油：水分造成油品品质劣化、添加剂失效、粘度降低、腐蚀锈蚀，降低润滑及承载能力，加剧零部件磨损，缩短系统寿命，甚至引发严重事故
- 对绝缘油：水分破坏油的绝缘特性，威胁电力设备安全
- 对燃油：水分降低燃烧效率，严重时导致发动机熄火
- 电力变压器、汽轮机组、发动机、液压传动系统等贵重工业设备一旦故障，经济损失与安全事故风险并存——实时测量油中水分可主动维护，大幅节省换油费用和废油处理费用，减少碳排放

## 技术参数

### 测量指标（产品页）

| 指标 | 测量范围 | 准确度 | 分辨率 |
| --- | --- | --- | --- |
| 含水率 | 0-5%、0-10%、0-20%（可定制） | 0.3%（典型）/ 0.5%（最大） | 0.1% |
| 温度 | -40…120℃ | 0.3℃（典型）/ 0.5℃（最大） | 0.1℃ |

### 其他参数（产品页）

| 参数 | 值 |
| --- | --- |
| 输出 | RS485 数字输出 |
| 工作电源 | DC9V-28V |
| 工作电流 | <6mA + 负载电流 |
| 容许工作压力 | <100bar |
| 工作温度 | -40…85℃ |
| 耐受油温 | -40…120℃ |
| 机械接口 | G1/2" BSP |
| 电气接口 | M8*1 6 芯 |
| 连接电缆 | 6 芯 2 米，UL20866 6*22AWG |
| 电磁兼容标准 | EN 61000-6-4:2007、EN 61000-6-2:2005 |
| 壳体材料 | 316 不锈钢 |
| 防护等级 | IP66 |
| 重量 | 250 克 |

### Modbus 可操作寄存器（手册表 3）

| 序号 | 起始地址 | 功能码 | 字长 | 存储内容 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1 | 0x0000 | 0x04 | 2 | 温度 | float ABCD；单位 ℃ |
| 2 | 0x0002 | 0x04 | 2 | 介电常数 | float ABCD；单位 - |
| 3 | 0x0004 | 0x04 | 2 | 含水率 | float ABCD；单位 % |
| 4 | 0x0006 | 0x04 | 2 | 油品品质 | float ABCD；单位 - |
| 5 | 0x0008 | 0x04 | 2 | 含水指标 | float ABCD；单位 - |
| 6 | 0x000A | 0x04 | 2 | 电容 | float ABCD；单位 pF |
| 7 | 0x9000 | 0x06 | 1 | 地址 | unsigned int |

注：float 单精度浮点型数据，符合 IEEE754 标准。

### 读取数据报文示例（手册表 4/5/6）

读取 6 个测量值（地址 1，起始地址 0x0000，12 个字）：

- 请求：`01 04 00 00 00 0C F0 0F`
- 响应：`01 04 18 41 E1 67 04 40 1D 52 D2 3D 14 B7 B3 C1 18 09 2D 42 8C 38 A1 41 5D 99 9A 1C C6`

手册图 5 显示数据示例：温度 28.1753 ℃，介电常数 2.45818，含水率 0.036308 %，油品品质 -9.50224，含水指标 70.1106，电容 13.85 pF。

查询地址（广播报文）：

- 请求：`00 04 90 00 00 01 1D 1B`
- 响应：`00 04 02 01 01 44 A0`（当前地址 1 + 备份 1）

修改地址（由 1 改为 2）：

- 请求：`01 06 90 00 00 02 25 0B`
- 响应：`01 06 90 00 00 02 25 0B`

### 4-20mA 量程定义（手册表 7 示例）

| Iout | Ch1 温度 | Ch2 含水率 |
| --- | --- | --- |
| 4mA | -40.0℃ | 0.0% |
| 12mA | 40.0℃ | 5.0% |
| 20mA | 120.0℃ | 10.0% |

- 注：根据用户订单，ch1 和 ch2 量程可以灵活选择，上表为示例
- 换算公式（示例量程）：T = (Iout-4)×160/(20-4)-40.0；W = (Iout-4)×10/(20-4)+0.0
- 负载电阻 RL1、RL2 需 ≤500Ω 且 ≥100Ω，建议选用 500Ω 高精度、低温漂采样电阻；此时 HWR330B 可在 22V-28V DC 外部电源下正常工作

### 接口定义（M8 公端）

| 引脚 | 线色 | 定义 |
| --- | --- | --- |
| 1 | 红色 | +24VDC |
| 2 | 白色 | RS485+ / A |
| 3 | 黑色 | 24VGND |
| 4 | 绿色 | RS485- / B |
| 5 | 黄色 | 4-20mA ch1 |
| 6 | 粉色（产品页）/ 橙色（手册；旧款蓝色线） | 4-20mA ch2 |

## 数据说明

本页依据 4 份 PDF（中文产品页「含水率传感器技术资料 -罗湾luwatech 202305.pdf」8.5 MiB / 7 页、中文用户手册「HWR330 B油品特性传感器用户手册_v5.0.1.pdf」1.2 MiB / 17 页、英文产品页「330B含水率传感器技术资料 -罗湾luwatech 202305 - EN.pdf」0.5 MiB / 7 页、英文用户手册「HWR330 B油品特性传感器用户手册_v5.0.1 - EN.pdf」0.6 MiB / 17 页，均官网托管），经 pdftotext 提取全文后逐字节保留于下方「机器提取文本」。原 PDF 大量内容以图形/表格排版，机器提取出现多处断行、丢字与乱码；以下矛盾与缺口照录，不做推测：

① 引脚 6 线色不一致：中文产品页写「粉色」，中文用户手册写「橙色（旧款为蓝色线）」，英文产品页为「pink」。② 工作电源不一致：产品页写 DC9V-28V；手册 3.5.3 节述负载电阻 100-500Ω 时可在 22V-28V DC 下正常工作。③ 温度三处并存：测量范围 -40…120℃、工作温度 -40…85℃、耐受油温 -40…120℃。④「高达 10-15 测量依据」照录，含义不明（疑为排版丢字，不推测）。⑤ 域名混用：中文手册页眉页脚用 www.luwatech.com.cn，英文手册用 www.luwatech.com，产品页页脚为 www.luwatech.com。⑥ Ch2 定义不一致：手册 3.5.1 写「介电常数（-）或者含水率（%）、油品品质（-）、含水指标（-）」，产品页与接线定义写「含水率」——本页以含水率为准。⑦ 4-20mA 量程示例 Ch2 为 0-10%，订货向导通道 2 可选 0-5%/0-10%/0-20%，两者为不同语境（示例 vs 选型）。⑧ Modbus poll 界面显示 30001-30009（温度/含水率/介电常数/船舶用含水指标/电容值），与寄存器表 0x0000-0x000A 的对应关系及顺序差异原文未说明。⑨ 中文产品页第 7 页页脚自称「颗粒计数器专业供应商」，与本页产品主题不符。⑩ 准确度「0.3%（典型）/0.5%（最大）」的判定条件原文未说明。⑪ 型号为 HWR330B；本页文件名为 hwr-water-content（仓库命名规则，见 docs/methodology.md）。⑫ 机器提取文本中的乱码按字节原样保留。⑬ 中文产品页第 6 页为纯图形页，用户手册图 1-11 无文字层，内容无法提取。⑭ 中文产品页页脚地址「康桥东路333号5栋」为早期印刷信息；现行地址（9栋305室）与电话 021-58073569 见 docs/company.md。

## 原始文档

- `含水率传感器技术资料 -罗湾luwatech 202305.pdf`（8.5 MiB，官网托管）
- `HWR330 B油品特性传感器用户手册_v5.0.1.pdf`（1.2 MiB，官网托管）
- `330B含水率传感器技术资料 -罗湾luwatech 202305 - EN.pdf`（0.5 MiB，官网托管）
- `HWR330 B油品特性传感器用户手册_v5.0.1 - EN.pdf`（0.6 MiB，官网托管）


## 机器提取文本

### 来源文件：含水率传感器技术资料 -罗湾luwatech 202305.pdf

```text
HWR330B 油品含水率传感器
概述
HWR330B 是 一款特别 为在 线测量油 品 含 水率的智能化传感器，其特有的测量技术对 油品水分含量的变化极其敏感，能够实时连续 在线监测油品的含水率指标，对油液提供 360° 全方位的实时在线监测，为您贵重设备的可靠 运行提供有力保障。

特点
对水分污染极具敏感性 同时检测油中溶解水，游离水及乳化水 高达 10‐15 测量依据，各种苛刻条件下精确测量 特殊的接地技术，极其可靠、坚固 精心设计的探头结构，极易清洗 全球商业及技术标准认证 7*24 小时 365 天，随时掌握设备油品品质 可以使您主动对设备进行维护，避免浪费不必要的金钱和时间 大幅节省换油费用和废油处理费用 减少碳排放，在减少浪费用油的同时也为环境贡献力量

意义
已经有无数的案例证明，水分的存在对于大多数油液是有极大破坏力的，比如： 对于润滑油和液压油，水分会造成油品品质劣化，添加剂失效、粘度降低，造成腐蚀和 锈蚀，降低润滑及承载能力，加剧零部件磨损，降低系统使用寿命，甚至引发严重事故。 对于绝缘油，水分会破坏油的绝缘特性，对电力设备的安全构成威胁。 对于燃油，水分将会使油品的燃烧效率降低，严重的会导致发动机熄火，造成交通事故。电力 变压器、汽轮机组、发动机、液压传动系统等贵重工业设备，一旦发生故障或者损 坏，不但经济受到损失，还可能引发重大安全事故。因此，工业生产中对油中水分进行实时测 量具有重要意义。

应用
油田、炼油 风电、水电、火电、核电、输变电 工程机械车辆 航空、航海 铁路、公路运输 钢铁、冶金 油品存储仓库、油站 工业生产线

适用油品：
润滑油 液压油 齿轮箱油 机油 燃油 绝缘油 透平油 各类轻油、重油等

第1页共7页

参数
测量范围 含水率 准确度 分辨率 温度 准确度 分辨率 其他参数 输出 工作电源 工作电流 容许工作压力 工作温度 耐受油温 机械接口 电气接口 连接电缆 电磁兼容标准 壳体材料 防护等级 重量
尺寸

0‐5% 0‐10% 0‐20%（可定制） 0.3%（典型）0.5%（最大） 0.1% ‐40‐120℃ 0.3℃（典型）0.5℃（最大） 0.1℃
RS485 数字输出 DC9V‐28V <6mA+负载电流 <100bar ‐40‐85℃ ‐40‐120℃ G1/2” BSP M8*1 6 芯 6 芯 2 米 UL20866 6*22AWG EN 61000‐6‐4:2007 EN 61000‐6‐2:2005 316 不锈钢 IP66 250 克

接线（M8 公端）

1— 红色 +24VDC 2— 白色 RS485‐A 3— 黑色 24VGND 4— 绿色 RS485‐B 5— 黄色 4‐20mA CH1 6— 粉色 4‐20mA CH2
第2页共7页

安装示意
由于 HWR330B 的极小体积，用户可以通过标准的具有 G1/2”内螺纹的对接法兰，方 便的安装在管路或者箱壁处。含水率信号可以通过定制的显示器，进行就地显示，亦可以通过 RS485 串 行通信电缆、4‐20mA 模拟输出信号传输、开关量报警输出等方式与远方监控 设备连接，实现对油品含水率及温度的实时在线检测。
第3页共7页

订货向导

油品含水率传感器

HWR330B

测量指标

含水率 + 油温

A

信号输出

RS485

1

4-20mA（选配）

2

RS485+4-20mA（选配）

3

通道 1

温度 ‐40 ... 120°C

B

通道 2

含水率 0 … 5%

C

含水率 0 … 10%

D

含水率 0 … 20%

E

其他

F

接头规格

G 1/2” ISO

G

电缆长度

2米

4

订货示例: HWR330B‐A3BCG4 监测指标： 含水率和油温
输出方式： 4‐20mA 2 路+ RS485 1 路 模拟输出 1：温度 ‐40 ... 120°C 模拟输出 2：含水率 0 … 5% 油阀接口： G1/2” ISO 电缆长度： 2 米

选项与附件
附件名称 USB 转 RS485 数据调试线 密封垫圈 离线测量模块 连接电缆 2 米，M8 螺纹连接，90°弯头 上位机软件 LWOV600 显示与控制单元、定制显示器。

订货编号 LWUR001 LWO001 LWOT001 LWCB001 LWOV600 LWDP001

第4页共7页

测试通讯文件
Modbus poll 界面显示

30001 30003 30005 30007 30009

温度 含水率 介电常数 船舶用含水指标 电容值

第5页共7页

第6页共7页

上海罗湾实业有限公司 ShangHai LUWATECH Industrial Co.,Ltd
地址：上海浦东新区康桥东路333号5栋 TEL（FAX）:021-58073569 TEL：13917337146（vx） E-mail：maorong.long@luowansy.com QQ:963916134 https://luwatech.1688.com http://www.luwatech.com 颗粒计数器专业供应商
第7页共7页


```

### 来源文件：HWR330 B油品特性传感器用户手册_v5.0.1.pdf

```text
HWR330B 含水率油品特性传感器用户手册
HWR330B 含水率油品特性传感器
用户手册
（5.0.1 版）

1

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
编制单位：上海罗湾实业有限公司 编制时间：2022 年 03 月 18 日 文件版本：5.0.1
欢迎访问我公司网站：http://www.luwatech.com.cn
声明
未经上海罗湾实业有限公司书面许可，任何人不得以任何形式或手段对本手 册的任何部分进行复制，也不得将本手册内容传达给第三方。
本手册对 HWR330B 含水率油品特性传感器(以下均称为 HWR330B)有关使 用方法进行说明，包括以下四个部分： 1. 测试工具； 2. 配置连接； 3. 通讯规约； 4. 测试说明。

2

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
1 测试工具
1.1 硬件工具 ① 带有 USB 接口的笔记本电脑或台式电脑一台； ② HWR330B 一只； ③ 测试油样一份； ④ 长度为 2 米的 M8 6 芯电缆一根； ⑤ USB-RS485 转换器一个； ⑥ +24V 直流稳压电源一个。
1.2 软件工具 ① USB-RS485 转换器驱动
PL2303_Prolific_DriverInstaller_v110.rar
② 串口通讯软件
ModbusPoll6.3.rar
用户若有需要，相关软件可向我公司技术人员索取。

3

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
2 配置连接
2.1 安装串口驱动和串口通讯软件 建议在安装软件前关闭电脑上的杀毒软件，否则会报错或丢失文件，导致安
装失败。
2.1.1 安装串口驱动 根据所用串口通讯软件，安装对应的驱动程序。驱动安装后，可在计算机->
管理->设备管理器->端口目录下查看安装结果，安装成功后的界面如图 1 所示：

图 1 串口驱动安装成功界面

4

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
2.1.2 安装串口通讯软件 按照 Modbus Poll 软件提示安装并设置。

图 2 Modbus Poll 软件串口参数设置

5

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册

图 3 Modbus Poll 软件读/写设置

6

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册

图 4 Modbus Poll 软件数据显示设置

7

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册

图 5 Modbus Poll 软件通讯界面
图 5 显示数据表示：温度 28.1753 ℃，介电常数 2.45818，含水率 0.036308 %， 油品品质-9.50224，含水指标 70.1106，电容 13.85 pF。

8

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
2.2 通讯线路连接 按照图 6 所示连接好通讯线路。接通电源后 2s 左右可以正常读取测量结果。
特别注意的是，测试或正常使用情况下务必使 HWR330B 探头部分完全浸没油液 （探头气孔位置不能有气泡），否则测量结果不能表征油样的当前状况。

图 6 通讯线路连接示意图

9

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
3 通讯规约
HWR330B 对外提供标准的 RS485 通讯接口，采用 Modbus RTU 通讯协议与 主机进行通讯。在一个完整的在线监测系统中，主控设备作为主机，HWR330B 作为从机。每一次通信握手总是由主机发出访问请求，从机响应。
使用规范标准：《GB/T19582-2008 基于 Modbus 协议的工业自动化网络规范》。

3.1 数据格式

3.1.1 数据帧格式 HWR330B 发送的每个字节（帧）格式完全遵循 GB/T19582-2008 标准的
MODBUS 通讯协议，功能码支持读、写、批量写等。其中 CRC 校验：（CRC-16/MODBUS x16+x15+x2+1）从“地址码”开始到“数据”结束。数据帧包含起始位、信息位 以及停止位，共 10 个位，如图 7 所示。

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

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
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

序号 起始地址 功能码 字长 存储内容

说明

1

0x0000

2 温度

数据类型：float ABCD; 单位：℃

2

0x0002

2 介电常数 数据类型：float ABCD; 单位：-

3

0x0004

2 含水率 数据类型：float ABCD; 单位：%

0x04

4

0x0006

2 油品品质 数据类型：float ABCD; 单位：-

5

0x0008

2 含水指标 数据类型：float ABCD; 单位：-

6

0x000A

2 电容

数据类型：float ABCD; 单位：pF

0x04

7

0x9000

1 地址

0x06

数据类型：unsigned int

注：float 单精度浮点型数据，符合 IEEE754 标准

表 3 Modbus 可操作寄存器

11

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册

3.3 数据读取

读取 HWR330B 数据报文示例[ HWR330B 地址为 1， 温度 28.1753 ℃，

介电常数 2.45818，含水率 0.036308 %，油品品质-9.50224，含水指标 70.1106，

电容 13.85 pF。]

域名 地址 功能码 数据起始地址 Hi 数据起始地址 Lo 数据字个数 Hi 数据字个数 Lo CRC16 Lo CRC16 Hi

请求 （十六进制） 01 04 00 00 00 0C F0 0F

域名 地址 功能码 数据字节数
温度
介电常数

含水率

油品品质

含水指标

电容
CRC16 Lo CRC16 Hi
表 4 读取 HWR330B 数据报文示例

响应 （十六进制） 01 04 18 41 E1 67 04 40 1D 52 D2 3D 14 B7 B3 C1 18 09 2D 42 8C 38 A1 41 5D 99 9A 1C C6

12

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
3.4 地址设置 HWR330B 出厂默认地址为 1，地址设置范围为 1～100，0 为广播地址。

3.4.1 查询地址

查询地址报文示例[ HWR330B 当前地址为 1 ]

域名 广播地址 功能码 起始地址 Hi 起始地址 Lo 数据字个数 Hi 数据字个数 Lo CRC16 Lo CRC16 Hi

请求 （十六进制） 00 04 90 00 00 01 1D 1B

域名 广播地址 功能码 数据字节个数 当前地址 当前地址备份 CRC16 Lo CRC16 Hi

表 5 查询 HWR330B 地址报文示例

响应

（十六进制） 00 04 02 01 01 44 A0

3.4.2 修改地址

修改地址报文示例[ HWR330B 地址由 1 改为 2。]:

域名 当前地址

请求 （十六进制） 01

域名 当前地址

响应 （十六进制） 01

功能码

06

功能码

06

数据起始地址 Hi

90

数据起始地址 Hi

90

数据起始地址 Lo

00

数据起始地址 Lo

00

设置地址 Hi

00

设置地址 Hi

00

设置地址 Lo

02

设置地址 Lo

02

CRC16 Lo

25

CRC16 Lo

25

CRC16 Hi

0B

CRC16 Hi

0B

表 6 修改 HWR330B 地址报文示例

13

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
3.5 4-20mA 模拟输出
3.5.1 4-20mA 输出通道定义 Ch1 为温度（℃） Ch2 为介电常数（-）或者含水率（%）、油品品质（-）、含水指标（-）

3.5.2 4-20mA 量程定义

Iout

4mA

12mA

Ch1

-40.0 ℃

40.0 ℃

Ch2

0.0 %

5.0 %

注：根据用户订单，ch1 和 ch2 量程可以灵活选择，上表为示例

表 7 4-20mA 量程定义

20mA 120.0 ℃ 10.0 %

3.5.3 4-20mA 输出连接 HWR330B 采用三线制 4-20mA 电流环模拟输出方式，接线示意如下:

图 8 4-20mA 电流环连接示意图

注意： 1） 红色线（对应 M8 接头 1 脚）接 DC24V； 2） 黑色线（对应 M8 接头 3 脚）接 GND; 3） HWR330B 具有两路 4-20mA 三线制模拟量输出，通道 1 代表温度，通道 2 代表含水率
（或按订单需求）； 4） 黄色线（对应 M8 接头 5 脚）接用户的 4-20mA 采样模块输入正端子；同时该回路输出
负端子接回至黑色线 GND，构成 4-20mA 电流环路；此通道代表温度； 5） 橙色线（或旧款蓝色线，对应 M8 接头 6 脚）接用户的另外一路 4-20mA 采样模块输入
正端子；同时该回路输出负端子接回至黑色线 GND，构成 4-20mA 电流环路；此通道 代表含水率； 6） 特别注意：用户需要确认 4-20mA 回路负载电阻 RL1 和 RL2 是否已包含在用户方的

14

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
4-20mA 采集模块内部，或者 PLC 4-20mA 输入通道内部，切不可不带任何负载直接在 该回路串联电流表测 4-20mA 电流值； 7） 负载电阻（RL1，RL2） 为达到 HWR330B 额定工作特性，负载电阻 RL1 和 RL2 需≤500Ω且≥100Ω，我们建议 用户选用 500Ω高精度、低温漂采样电阻。此时，HWR330B 可以在 22V-28V DC 外部电 源下正常工作。

3.5.4 4-20mA 输出换算公式

指标

量程范围

公式

温度

-40.0 … 120.0 ℃ T = ( Iout – 4 ) * 160 / ( 20 – 4 ) - 40.0

含水率

0.0 … 10.0 % W = ( Iout – 4 ) * 10 / ( 20 – 4 ) + 0.0

注：以上测量范围为方便客户理解而作的示例，需根据订单约定进行修改。

表 8 4-20mA 换算公式

15

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
3.5.5 DDU 智能仪表 为方便用户现场使用，HWR330B 可选配 DDU 智能显示仪表。

图 9 DDU 智能仪表
仪表自带+24VDC 电源输出（P+、P-端子），HWR330B 无需再外接电源。 电源地（P-端子）与模拟输入信号地（C 端子）不共地，需要用一根屏蔽线短接。

图 10 仪表端子与 HWR330B 电缆连接图
警告：请务必检验以上接线顺序正确，谨慎操作，否则将可能接线错误而引起
短路、过电压等原因损坏仪器，造成无法通讯。

16

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B 含水率油品特性传感器用户手册
4 测试说明
4.1 接线定义 HWR330B 尾部具有一个 M8 1*6 连接器（公端），其接口定义如下：

4.2 测试步骤

1— 红色 +24VDC 2— 白色 RS485+ / A 3— 黑色 24VGND 4— 绿色 RS485- / B 5— 黄色 4-20mA ch1 6— 橙色 4-20mA ch2
图 11 连接器接口定义

步骤 1：按照图 6 连接好测试线路。 步骤 2：设置通讯软件，测试整个线路通讯连接是否正常。正常，则执行步骤 3；
不正常，则仔细检查线路连接，排除故障。 步骤 3：用石油醚清洗 HWR330B 探头，直到探头表面无明显油渍，并用仪表气
源吹干。HWR330B 使用前必须执行此步骤操作。 步骤 4：用 25mL 或更大容量的量杯量取适量油样，油液液面高度以刚好浸没
HWR330B 安装管螺纹为宜，探头气孔部位不能有明显气泡。 步骤 5：连接好 HWR330B，上电测试。

17

上海罗湾实业有限公司 www.luwatech.com.cn


```

### 来源文件：330B含水率传感器技术资料 -罗湾luwatech 202305 - EN.pdf

```text
HWR330B Oil Water Content Sensor Outlined

HWR330B is an intelligent sensor especially designed for online measurement of oil water content, its unique measurement technology is extremely sensitive to changes in the moisture content of the oil, real-time continuous online monitoring of the water content of the oil indicators, the oil to provide 360 °all-round real-time online monitoring for the reliable operation of your valuable equipment to provide a strong guarantee. It provides 360°all-round real-time online monitoring of the oil, which provides a strong guarantee for the reliable operation of your valuable equipment.

Features

⚫ Very sensitive to water contamination

⚫ Simultaneous detection of dissolved, free and emulsified water in oils

⚫ Up to 10-15 measurement basis for accurate measurements under harsh conditions.

⚫

Extremely reliable and robust due to special earthing technology Easy to clean due to well designed probe construction

⚫ Worldwide commercial and technical standard approvals

⚫ 7*24 hours, 365 days a year, to keep track of the quality of your equipment's oil.

⚫

Enables you to be proactive about maintenance, avoiding unnecessary waste of money and time Significant savings on oil changes and waste oil disposal costs

⚫

Reduces carbon emissions and contributes to the environment whilst reducing wasteful use of oil.

Significance

There have been countless cases proving that the presence of moisture is extremely destructive to most fluids, for example:
For lubricants and hydraulic oils, moisture can cause deterioration of oil quality, additive failure, viscosity reduction, corrosion and rust, reduce lubrication and load-bearing capacity, aggravate wear and tear of parts and components, reduce the service life of the system, and even cause serious accidents.
For insulating oil, moisture will destroy the insulating properties of the oil, posing a threat to the safety of power equipment.
For fuel, moisture will reduce the combustion efficiency of the oil, and seriously cause the engine to stall, resulting in traffic accidents. Power transformers, turbine units, engines, hydraulic drive systems and other valuable industrial equipment, once the failure or damage, not only the economy suffers losses, but also
Once failure or damage occurs, not only the economy suffers losses, but also may cause major safety accidents. Therefore, it is of great significance to measure the moisture in oil in real time in industrial production.

Appliance
Oil field, oil refining
Wind power, hydropower, thermal power, nuclear power, power transmission Engineering machinery and vehicles
Aviation, navigation
Railway, road transport Iron and steel, metallurgy
Oil storage warehouses, petrol stations Industrial production lines

Applicable oils:
Lubricants Hydraulic Oil Gearbox oil Motor Oil Fuel oil Insulating oils Turbine oil Various types of light oils, heavy oils, etc.

1/7

Parameters

Measurement range moisture content accuracy resolution temp accuracy resolution Other parameters exports Operating power Operating current Allowance for work stress operating temperature Oil temperature mechanical interface electrical interface connection cable Electromagnetic compatibility standards Shell material protection class weight

0-5% 0-10% 0-20%(customisable) 0.3%(Typical)0.5%(maximum) 0.1% -40-120℃ 0.3℃(Typical)0.5℃(maximum) 0.1℃
RS485 digital output DC9V-28V <6mA+ Load current <100bar
-40-85℃ -40-120℃ G1/2” BSP M8*1 6 pole 6-pole 2 metre UL20866 6*22AWG EN 61000-6-4:2007 EN 61000-6-2:2005
316 stainless steels IP66 250 g

Size

Wiring (M8 male)

1— red +24VDC 2 — white RS485-A 3— black 24VGND 4— green RS485-B 5—yellow 4-20mA CH1 6— pink 4-20mA CH2
2/7

Installation Schematic
Due to the small size of the HWR330B, it can be easily mounted on pipework or tank walls by means of a standard butt flange with a G1/2’ female thread. The water content signal can be displayed locally via a customised display, or connected to a remote monitoring device via an RS485 serial communication cable, 4-20mA analogue output signal, or a switching alarm output to achieve real-time on-line detection of the water content and temperature of the oil product.
3/7

Order Wizard

Oil Water Content Sensor

Measurement

Moisture

indicators

content + oil

temperature

HWR330B A

signal output

channel 1 channel 2

RS485
4-20mA(Optional) RS485+4-20mA(Optional) temp -40 ... 120°C moisture content 0-5% moisture content 0-10% moisture content 0-20% other

1 2 3
B C
D
E F

Connector specification
Cable length

G 1/2” ISO 2m

G 4

Order example. HWR330B-A3BCG4 Monitoring indicators: water content and oil temperature Output mode: 4-20mA 2-way + RS485 1-way Analogue output 1: Temperature -40 ... 120°C Analogue output 2: Water content 0 ... 5 per cent Valve connection: G1/2’ ISO Cable length: 2 metres

Options and Accessories
Name of annex USB to RS485 data debugging cable sealing gasket Offline Measurement Module Connection cable 2 metres, M8 threaded, 90° elbow host computer software LWOV600 Display and control units, customised displays

Order Number LWUR001 LWO001 LWOT001 LWCB001
LWOV600 LWDP001

4/7

Test communication files
Modbus poll interface display
30001 temp 30003 moisture content 30005 dielectric constant 30007 Water content indicators for ships 30009 capacitance value
5/7

6/7

ShangHai LUWATECH Industrial Co.,Ltd. Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road, Pudong New Area, Shanghai TEL：139173371469 (VX) 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com.cn Particle Counter Specialist Supplier
7/ 7


```

### 来源文件：HWR330 B油品特性传感器用户手册_v5.0.1 - EN.pdf

```text
HWR330B Water Content Oil Characterisation Sensor
HWR330B Moisture Content Oil Characterisation Sensor
user manual
（5.0.1）

1

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
Preparation unit: ShangHai LUWATECH Industrial Co.,Ltd. Preparation time: 2022.03.18 File Version: 5.0.1
Welcome to visit our website: www.luwatech.com
Representations
No part of this manual may be reproduced in any form or by any means or communicated to a third party without the written permission of ShangHai LUWATECH Industrial Co.,Ltd.
This manual describes how to use the HWR330B Water Content Oil Characterisation Sensor (hereinafter referred to as the HWR330B) and consists of the following four sections: 1. testing tools; 2. configuration connections; 3. communication protocols; 4. test instructions.

2

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
1 Test Tools
1.1 Hardware Tools ① One laptop or desktop computer with a USB port; ② One HWR330B; ③ One test oil sample; ④ One M8 6-core cable of 2 metres length; ⑤ One USB-RS485 converter; ⑥ One +24V DC regulated power supply.
1.2 software tool ① USB-RS485 Converter Driver
PL2303_Prolific_DriverInstaller_v110.rar
② serial communications software
ModbusPoll6.3.rar
If users need, related software can be obtained from our technical staff.

3

上海罗湾实业有限公司 www.luwatech.com.cn

HWR330B Water Content Oil Characterisation Sensor
2 Configuring Connections
2.1 Installation of serial drivers and serial communication software It is recommended that you turn off any antivirus software on your
computer before installing the software, otherwise the installation may fail due to errors or missing files.
2.1.1 Installing the serial port driver According to the serial communication software, install the
corresponding driver. After the driver is installed, you can check the installation result under Computer -> Management -> Device Manager -> Port Directory, and the interface after successful installation is shown in Figure 1:

Figure 1 Serial Driver Installation Successful Interface

4

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
2.1.2 Installation of serial communication software Follow the Modbus Poll software prompts for installation and setup.

Figure 2 Modbus Poll Software Serial Port Parameter Settings

5

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor

Figure 3 Modbus Poll Software Read/Write Settings

6

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor

Figure 4 Modbus Poll Software Data Display Settings

7

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor

Figure 5 Modbus Poll Software Communication Interface
Figure 5 shows the data for temperature 28.1753 °C, dielectric constant 2.45818, moisture content 0.036308 %, oil quality -9.50224, water content index 70.1106, capacitance 13.85 pF.

8

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
2.2 communication line connection Connect the communication lines as shown in Figure 6. Measurement
results can be read normally about 2s after the power is turned on. It is important that the HWR330B probe is fully immersed in the oil (no air bubbles in the probe air holes) during testing or normal use, otherwise the measurement results will not characterise the current condition of the oil sample.

Fig. 6 Schematic diagram of communication line connection

9

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
3 communication protocol
HWR330B provides a standard RS485 communication interface to communicate with the host using Modbus RTU protocol. In a complete online monitoring system, the master control device acts as the host and HWR330B acts as the slave. Each communication handshake always consists of an access request from the master and a response from the slave.
GB/T19582-2008 Specification for Industrial Automation Network Based on Modbus Protocol.
3.1 data format

3.1.1 data frame format

The format of each byte (frame) sent by HWR330B fully follows the GB/T19582-2008 standard of the

MODBUS communication protocol, function codes support reading, writing, batch writing, etc. The CRC checksum: (CRC-16/MODBUS x16+x15+x2+1) starts from ‘address code’ to ‘data’. The data frame consists of start bit, information bit and stop bit, 10 bits in total, as shown in Figure 7.

Frame format (10-bit):

start bit D0

D1

D2

D3

D4

D5

D6

D7

stop bit

Figure 7 Data frame format

Specific definitions are given below:

Bit 1: Start bit (‘0’ valid);

Bits 2 to 9: Information bits;

Bit 10: Stop bit (‘1’ valid);

3.1.2 message format
The format of each message received and sent by the system is as follows:
——address ——function code ——Amount of data ——Data 1 —— ... ——Data n ——CRC16 calibration

10

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
3.2 Communication parameters

3.2.1 Serial port settings

parametric baud data bit parity check stop bit

causality 9600 8-bit uncalibrated 1-bit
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

Table 2 Modbus Function Codes

3.2.3 Modbus operable register

NO. starting function length of Stored

address code

a

content

character

clarification

1

0x0000

2

Temp

Datatype: float ABCD ; unit：℃

2

0x0002

2

dielectri Datatype: float ABCD ; unit：-

c

0x04

constant

3

0x0004

2

moisture Datatype: float ABCD ; unit：%

content

4

0x0006

2

oil

Datatype: float ABCD ; unit：-

quality

5

0x0008

2

water

Datatype: float ABCD ; unit：-

content

index

6

0x000A

2

capacitors Datatype: float ABCD ; unit：pF

7

0x9000

0x04

1

address Datatype: unsigned int

0x06

Note: float Single-precision floating-point data, compliant with IEEE754 standard.

Table 3 Modbus operable registers

11

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor

3.3 data retrieval

Example of reading HWR330B data message [ HWR330B address is 1, temperature 28.1753 °C, dielectric constant 2.45818, water content 0.036308 %, oil quality -9.50224, water content index 70.1106, capacitance 13.85 pF].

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

18

Hi

bytes

data home address

00

41

Lo

Number of data

00

temp

E1

characters Hi

Number of data

0C

67

characters Lo

CRC16 Lo

F0

04

CRC16 Hi

0F

40

dielectric constant

1D

52

D2

3D

moisture content

14

B7

B3

C1

oil quality

18

09

2D

42

8C water content index
38

A1

41

capacitors

5D

99

9A

CRC16 Lo

1C

CRC16 Hi

C6

Table 4 Example of reading HWR330B data message

12

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
3.4 Address Settings The factory default address of HWR330B is 1. The address setting range is 1 to 100, and 0 is the broadcast address.

3.4.1 Enquiry Address

Example of a query address message [ HWR330B Current address is 1 ]

request

domain name

(hexadecimal)

broadcast address

00

function code

04

starting address Hi

90

starting address Lo

00

Number of data

00

characters Hi

Number of data

01

characters Lo

CRC16 Lo

1D

CRC16 Hi

1B

responsive

domain name

(hexadecimal)

broadcast address

00

function code

04

Number of data

02

bytes

current address

01

Current Address

01

Backup

CRC16 Lo

44

CRC16 Hi

A0

Table 5 Example of query HWR330B address message

3.4.2 Change address

Example of a Modify Address Message [ HWR330B address changed from 1 to 2.].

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

data home address

90

data home address

90

Hi

Hi

data home address

00

data home address

00

Lo

Lo

Setting the address

00

Hi

Setting the address

00

Hi

Setting the address

02

Lo

Setting the address

02

Lo

CRC16 Lo

25

CRC16 Lo

25

CRC16 Hi

0B

CRC16 Hi

0B

Table 6 Example of Modify HWR330B Address Message

13

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
3.5 4-20mA analogue output

3.5.1 4-20mA Output Channel Definition
Ch1 is the temperature (℃) Ch2 is dielectric constant (-) or water content (%), oil quality (-), water content indicator (-)

3.5.2 4-20mA Range Definition

Iout

4mA

12mA

20mA

Ch1

-40.0 ℃

40.0 ℃

120.0 ℃

Ch2

0.0 %

5.0 %

10.0 %

Note: Depending on the customer's order, ch1 and ch2 ranges can be selected flexibly, the above table is an example.

Table 7 4-20mA Range Definitions

3.5.3 4-20mA output connection
The HWR330B uses a 3-wire 4-20mA current loop analogue output, wired as follows.

Figure 8 4-20mA Current Loop Connection Diagram

Attention: 1) The red wire (corresponding to pin 1 of M8 connector) is connected to DC24V;
2) The black wire (corresponding to pin 3 of M8 connector) is connected to GND.
3) HWR330B has two 4-20mA 3-wire analogue outputs, channel 1 for temperature and channel 2 for moisture content (or as per order);
4) The yellow wire (corresponding to pin 5 of M8 connector) is connected to the positive input terminal of the user's 4-20mA sampling module; at the same time, the negative output terminal of the loop is connected back to the black wire GND, forming a 4-20mA current loop; this channel represents temperature;
5) Orange wire (or blue wire of the old model, corresponding to pin 6 of M8 connector) is connected to the positive terminal of the other 4-20mA sampling

15

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
module input of the user; at the same time, the negative terminal of the
output of this circuit is connected back to GND of the black wire to form a
4-20mA current loop; this channel represents the water content;
6）Special note: Users need to make sure that the 4-20mA loop load resistors RL1 and RL2 are included in the user's 4-20mA acquisition module or in the 4-20mA input channel of PLC, and should not connect an ammeter in series to the loop to measure the 4-20mA current value without any load;
7）Load Resistors (RL1, RL2) In order to achieve the rated operating characteristics of the HWR330B, the load resistors RL1 and RL2 should be ≤500Ω and ≥100Ω, and it is recommended that the user choose 500Ω high-precision, low-temperature-drift sampling resistors. In this case, the HWR330B can work normally under 22V-28V DC external power supply.

3.5.4 4-20mA Output conversion formula

norm

Measurement

range

formulas

temp

-40.0 … 120.0 ℃ T = ( Iout – 4 ) * 160 / ( 20 – 4 ) - 40.0

moisture

0.0 … 10.0 % W = ( Iout – 4 ) * 10 / ( 20 – 4 ) + 0.0

content

Note: The above measurement ranges are examples for the convenience of the customer's

understanding and are subject to modification as agreed in the order.

Table 8 4-20mA conversion formula

15

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
3.5.5 DDU smart meter
The HWR330B can be equipped with an optional DDU intelligent display meter for your convenience in the field.

Figure 9 DDU Smart Meter
The instrument comes with +24VDC power output (P+ and P- terminals), HWR330B does not need external power supply. The power supply ground (P- terminal) and analogue input signal ground (C terminal) are not common ground, and need to be shorted with a shielded wire.

Fig. 10 Cable connection between instrument terminal and HWR330B

Δ WARNING：Please make sure to check the above wiring sequence is
correct and operate with caution, otherwise it will be possible to wiring error and causeshort-circuit, over-voltage and other causes of damage to the instrument, resulting in failure to communicate.

16

www.luwatech.com

HWR330B Water Content Oil Characterisation Sensor
4 Test Description
4.1 Wiring Definitions The HWR330B has an M8 1*6 connector (male) on the tail with the following interface definition:

4.2 test step

1—red +24VDC 2—white RS485+ / A 3—black 24VGND 4—green RS485- / B 5—yellow 4-20mA ch1 6—orange 4-20mA ch2
Figure 11 Connector Interface Definitions

Step 1: Connect the test line according to Figure 6.
Step 2: Set up the communication software and test whether the communication connection of the whole line is normal. If it is normal, then perform step 3; if it is not normal, then check the line connection carefully and troubleshoot the problem.
Step 3: Clean the HWR330B probe with petroleum ether until there is no visible oil on the surface of the probe and blow it dry with an instrument air source; this must be done before the HWR330B can be used.
Step 4: Use a 25mL or larger measuring cup to measure a suitable amount of oil sample, with the oil level at a level that will just submerge the HWR330B mounting tube.
The level of oil should be just enough to submerge the threads of the HWR330B mounting pipe, and there should not be any obvious air bubbles in the air holes of the probe. Step 5: Connect the HWR330B and power up for testing.

17

www.luwatech.com


```
