---
model: lwtx-07
name_zh: LWTX-07 铁屑传感器（型号 ZXA-07）
name_en: LWTX-07 Iron Chip Sensor
category: 传感器
family: sensors
status: refined
published: 2026-12-03
updated: 2026-12-08
source_files:
  - { name: "铁屑传感器 07型 -Modbus协议(1).pdf", size_mb: 0.2 }
  - { name: "铁屑传感器 产品使用说明书 -上海罗湾.pdf", size_mb: 0.5 }
  - { name: "铁屑传感器软件  产品使用说明书-上海罗湾202211.pdf", size_mb: 3.0 }
  - { name: "LWTX-07 Technical data of online monitoring equipment for lubricating oil metal chips.pdf", size_mb: 0.8 }
  - { name: "LWTX-07 铁屑传感器 产品使用说明书 EN 202411.pdf", size_mb: 0.9 }
  - { name: "铁屑传感器 07型 -Modbus协议-EN.pdf", size_mb: 0.5 }
---

# LWTX-07 铁屑传感器（型号 ZXA-07）

> LWTX-07（传感器型号 ZXA-07）是上海罗湾实业有限公司（LUWATECH）生产的滑油金属屑末在线监测器（英文资料称 SOM，Slippery Oil Dust Online Monitor）：以 SAE 法兰连接方式串入润滑系统油路，实时监测齿轮箱等设备磨损产生的金属颗粒数量、尺寸、出现速率，并判定颗粒属性（铁磁性/非铁磁性），为机械设备提供可靠的早期预警和寿命预估。
> 注：「滑油金属屑末在线监测系统」的系统级产品资料已并入 [metal-debris-monitoring-system](metal-debris-monitoring-system.md) 页；本页仅收录 LWTX-07 单型号资料。

## LWTX-07 是什么？

LWTX-07（传感器型号 ZXA-07）是一款通孔 Φ7mm 的滑油金属屑末在线监测器：传感器安装在润滑系统油路上（SAE 法兰连接，法兰规格 3/4"），油液从通孔流过，在线捕获并分析磨损产生的金属颗粒。可检测的最小铁磁颗粒 65µm、最小非铁磁颗粒 300µm，流速范围 0.5~60 L/min。

## 技术参数（型号 ZXA-07）

| 项目 | 规格 |
|---|---|
| 通孔直径 | Φ7 mm |
| 最小铁磁颗粒 | 65 µm |
| 最小非铁磁颗粒 | 300 µm |
| 流速 | 0.5~60 L/min |
| 重量 | 3 kg |
| 外廓尺寸 | 115×125×90 mm（长×宽×高） |
| 流体接头 | SAE 法兰连接，法兰规格 3/4" |
| 油压 | 最大 20 bar（300 psi） |
| 油温 | -40℃ ~ 85℃ |
| 周围环境温度 | -40℃ ~ 70℃ |
| 振动 | 10Hz~50Hz：3mm（位移）；50Hz~300Hz：15g（加速度） |
| 液体兼容性 | 液压/润滑油、合成物/矿物、溶剂/清洁剂 |

## 产品特点

- 在线监测、100% 捕获磨损产生的金属颗粒
- 连续监测齿轮箱的磨损情况，估算齿轮箱剩余寿命
- 机械结构坚固，能够用于恶劣环境，且易于安装
- 信号输出方式为 485 通信方式

## 电气接口怎样接线？

电气接口采用格兰头防护，接线处为航空插头（7 芯），线序如下：

| 线号 | 引出线颜色 | 信号定义 | 类型 | 电气说明 |
|---|---|---|---|---|
| 1 | 红 | 供电电源正 | 输入，直流电压 | 24VDC，最大功耗 10W，416mA@24VDC |
| 2 | 黑 | 电源输入地 | | GND |
| 3 | 绿 | 信号地 RS-485(B-) | 输出，逻辑电平 485 通讯串口 | |
| 4 | 黄 | RS-485(A+) | 输出，逻辑电平 485 通讯串口 | |
| 5 | 蓝 | NC | | |
| 6 | | NC | | |
| 7 | | NC | | |

注意事项：产品已预先连接好各信号线，用户直接将各接插件连接即可使用，无需另外接线；确保接线顺序正确，以免错接造成产品损伤；**请勿热插拔任何连接电缆**。

## 安装注意什么？

1. 传感器安装位置必须稳固可靠，并且远离强磁场、强振动环境。
2. 油管连接时，确保法兰安装的 4 套螺丝、螺母连接可靠。
3. 注意保护密封面处，密封圈完好，以免漏油现象。
4. 注意流液的方向和传感器标识方向一致（传感器上标注的箭头指向为颗粒流动方向）。
5. 通电即可使用。

## 设备维护

1. 在不使用设备的时候应关闭电源。
2. 请勿带电对航插、电源插头进行热插拔操作。
3. 尽量减少航插的装卸次数。
4. 存储状态下，应对传感器上的航插等接口加护套保护，防止插针氧化；并将设备处于常温干燥通风处。
5. 非厂家专业维修人员，请勿打开传感器及设备外壳。

## Modbus 怎么通信？

- 通信方式：485 接口，标准 Modbus 协议，波特率 115200，无校验，8 数据位，1 停止位
- 485 地址：传感器出厂默认 485 地址可从传感器 PN 号查询，例如 PN:20191209001 的默认地址为 01，以此类推
- 共 3 条命令：

### 命令 1 读取全段区间颗粒数据

发送：`01 03 00 00 00 1C 44 06`；传感器响应：`01 03 38` + 56 字节颗粒数信息 + CRC（`8F 02`）。颗粒信息数据表：

| 序号 | 变量名 | 变量类型 | 地址偏移 | 说明 | 范围 (µm) |
|---|---|---|---|---|---|
| 1 | Fe0 | 32 位无符号 | 1 | 铁颗粒第 1 档 | 50~100 |
| 2 | Fe1 | 32 位无符号 | 3 | 铁颗粒第 2 档 | 100~150 |
| 3 | Fe2 | 32 位无符号 | 5 | 铁颗粒第 3 档 | 150~200 |
| 4 | Fe3 | 32 位无符号 | 7 | 铁颗粒第 4 档 | 200~250 |
| 5 | Fe4 | 32 位无符号 | 9 | 铁颗粒第 5 档 | 250~300 |
| 6 | Fe5 | 32 位无符号 | 11 | 铁颗粒第 6 档 | 300~350 |
| 7 | Fe6 | 32 位无符号 | 13 | 铁颗粒第 7 档 | 350~400 |
| 8 | Fe7 | 32 位无符号 | 15 | 铁颗粒第 8 档 | 400~450 |
| 9 | Fe8 | 32 位无符号 | 17 | 铁颗粒第 9 档 | >450 |
| 10 | Fe_V | 单精度浮点 | 19 | 铁颗粒体积 | 体积 |
| 11 | NFe0 | 32 位无符号 | 21 | 非铁颗粒第 1 档 | 300~400 |
| 12 | NFe1 | 32 位无符号 | 23 | 非铁颗粒第 2 档 | 400~500 |
| 13 | NFe2 | 32 位无符号 | 25 | 非铁颗粒第 3 档 | >500 |
| 14 | NFe_V | 单精度浮点 | 27 | 非铁颗粒体积 | 体积 |

### 命令 2 查询单通道颗粒信息

各通道帧（偏移 0x00 起每通道 +2，共 14 通道）：`01 03 00 00 00 02 C4 0B` //FE0、`01 03 00 02 00 02 65 CB` //FE1、`01 03 00 04 00 02 85 CA` //FE2、`01 03 00 06 00 02 24 0A` //FE3、`01 03 00 08 00 02 45 C9` //FE4、`01 03 00 0A 00 02 E4 09` //FE5、`01 03 00 0C 00 02 04 08` //FE6、`01 03 00 0E 00 02 A5 C8` //FE7、`01 03 00 10 00 02 C5 CE` //FE8、`01 03 00 12 00 02 64 0E` //FE_V、`01 03 00 14 00 02 84 0F` //NFE0、`01 03 00 16 00 02 25 CF` //NFE1、`01 03 00 18 00 02 44 0C` //NFE2、`01 03 00 1A 00 02 E5 CC` //NFE_V。

例如发送：`01 03 00 00 00 02 C4 0B`，传感器响应：`01 03 04 00 00 00 00 FA 33`（4 字节颗粒数信息 + CRC）。

### 命令 3 清除累加记录

发送：`01 06 00 00 00 00 89 CA`；无返回值。

## 配套软件 MetalSPEC 怎么用？

- MetalSPEC 1.2（绿色软件包）：双击 MetalSPEC.exe 直接启动；如已安装旧版本请先卸载
- 功能：实时采集及存储、颗粒直径/质量/数量百分比、采样时间实时显示
- 功能模块：通道选择、串口设置（默认波特率 57600 \*）、参数设置（相位角/通道增益/最小颗粒直径/传感器标定系数）、命令操作、铁磁颗粒统计信息、非铁磁颗粒统计信息、自动刷新（每分钟 1 次）、数据操作（数据保存/查看数据/查看命令数据/Excel 保存）
- 阈值设置：铁磁/非铁磁 × 总质量/总质量速率/总颗粒数/总颗粒数速率/最大直径；监测中某通道达到阈值时，上位机弹出「阈值状态」对话框并打开报警开关
- 参数附表示例：设备编号 20160706001（Fe 相位角 298、NFe 相位角 20、Fe 增益 10、NFe 增益 10、最小颗粒直径 Fe 200/NFe 500、标定系数 25.074/0.4051/156.72/0.2594）；20160706002（165/241/10/10/200/500、29.16/0.393/181.61/0.242）
- \* MetalSPEC 软件默认波特率 57600，与 Modbus 协议文档的 115200 不一致，照录不推测（见数据说明①）

## 英文资料对照（系统级）

EN 资料含系统级产品介绍「On line monitoring system of metal dust in lubricating oil」（风电齿轮箱应用：回油管道安装、监测尺寸/质量/属性/累计趋势、早期预警寿命预测；系统组成=传感器+信号调理模块+连接电缆）。其电气接口为 8 芯脉冲输出接口（旧版，与本页 7 芯 RS-485 接口不同）：

| 线号 | 信号 | 电气说明 |
|---|---|---|
| 1 | 电源正 | 18-36vdc，最大功耗 10W，416mA@24VDC |
| 2 | 电源输入地 | |
| 3 | 铁颗粒正输出 | 方波脉冲：脉宽 14ms±1ms、低电平 20ms±1ms、幅值=供电电压、负载>1KΩ |
| 4 | 非铁颗粒正输出 | 同上 |
| 5 | 位输出 | 逻辑电平 |
| 6 | 自检、故障输出 | 低电平，与电源输入地共地 |

备注：检测到颗粒输出 1 脉冲，由主机计数。同页技术参数表含 LWTX 系列三型号对照：

| 型号 | 通孔直径 | 外廓尺寸 (mm) | 铁磁颗粒最小 (µm) | 非铁磁颗粒最小 (µm) | 最小流速 (L/min) |
|---|---|---|---|---|---|
| LWTX-07 | Φ7 | 115×90×125 | ≥65 | ≥300 | 0.9 |
| LWTX-26 | Φ26 | 160×40×90 | ≥255 | ≥590 | 10 |
| LWTX-39 | Φ39 | 160×40×90 | ≥345 | ≥980 | 38 |

LWTX-07 行另有重量 ≤3kg、工作温度 -40~190℃、压力 ≤3.5MPa（与 CN 手册矛盾，见数据说明③④）。

## 数据说明

- ① Modbus 协议文档波特率 115200 与 MetalSPEC 软件默认波特率 57600 不一致，两份文档照录，不推测正确值。
- ② EN techdata（系统级资料）电气接口为 8 芯脉冲输出接口（检测到颗粒输出 1 脉冲由主机计数），与 CN/EN 手册的 7 芯 RS-485 接口不同，疑为旧版接口，两代接口并存照录。
- ③ EN techdata 记 LWTX-07 工作温度 -40~190℃、压力 ≤3.5MPa，与 CN 手册（周围环境温度 -40~70℃/油温 -40~85℃、油压最大 20bar）矛盾；该页提取文字错位严重（如 "Wire nu1mbe r"），疑为 CMap 错位，照录不推测。
- ④ EN techdata 记 LWTX-07 外廓 115×90×125 mm，与 CN 手册 115×125×90（长×宽×高）数字顺序不同，照录。
- ⑤ CN 手册表 2 记线号 3「信号地 RS-485(B-)」、4「RS-485(A+)」；EN 手册表 2 记 3 signal ground GND、4 RS-485(B-)、5 RS-485(A+)——B-/A+ 线号两版本不同，照录。
- ⑥ name_en 取自 EN 手册封面标题 "Iron Chip Sensor (type: LWTX-07)"，规范化为 "LWTX-07 Iron Chip Sensor"。
- ⑦ EN 手册页脚地址 "2F, South Gate, Building 5, No. 333 Kangqiao East Road" 为过时印刷信息，公司现行地址见 company.md（Building 9, No.333 Kangqiao East Road, Pudong）。

## 原始文档

- `铁屑传感器 07型 -Modbus协议(1).pdf`（0.2 MB，官网托管）
- `铁屑传感器 产品使用说明书 -上海罗湾.pdf`（0.5 MB，官网托管）
- `铁屑传感器软件  产品使用说明书-上海罗湾202211.pdf`（3.0 MB，官网托管）
- `LWTX-07 Technical data of online monitoring equipment for lubricating oil metal chips.pdf`（0.8 MB，官网托管）
- `LWTX-07 铁屑传感器 产品使用说明书 EN 202411.pdf`（0.9 MB，官网托管）
- `铁屑传感器 07型 -Modbus协议-EN.pdf`（0.5 MB，官网托管）

## 机器提取文本

### 来源文件：铁屑传感器 07型 -Modbus协议(1).pdf

```text
铁屑传感器LWTX-07 Modbus 协议
1．通信方式

通信双方采用 485 接口通信方式，采用标准 Modbus 协议，波特率为 115200， 奇偶校验位为无校验，数据位为 8 位，停止位为 1 位。

2．数据帧格式

传感器说明： 传感器默认出厂设置的 485 地址可以通过传感器本身的 PN 号查询，例如 PN： 20191209001，则默认出厂设置的 485 地址为 01，依次类推。 传感器一共有如下几条命令：

1、读取全段区间颗粒数据命令如下：

01 03 00 00 00 1C 44 06 传感器响应： 01 03 38 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 8F 02

地址 功能码 字节数 铁颗粒数信息

非铁颗粒数信息

0x01 0x03 0x38 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

CRC 0x8F 0x02

其中颗粒数信息共 56 个字节，具体颗粒区间分配如下表所示：

颗粒信息数据表

序号 变量 名

变量类型

地址偏 移

说明

范围（单位：um）

1 Fe0 32 位无符号

1

铁颗粒第 1 档

50~100

2 Fe1 32 位无符号

3

铁颗粒第 2 档

100~150

3 Fe2 32 位无符号

5

铁颗粒第 3 档

150~200

4 Fe3 32 位无符号

7

铁颗粒第 4 档

200~250

5 Fe4 32 位无符号

9

铁颗粒第 5 档

250~300

6 Fe5 32 位无符号 11

铁颗粒第 6 档

300~350

7 Fe6 32 位无符号 13

铁颗粒第 7 档

350~400

8 Fe7 32 位无符号 15

铁颗粒第 8 档

400~450

9 Fe8 32 位无符号 17

铁颗粒第 9 档

>450

10 Fe_V 单精度浮点

19

铁颗粒体积

体积

11 NFe0 32 位无符号 21 非铁颗粒第 1 档

300~400

12 NFe1 32 位无符号 23 非铁颗粒第 2 档

400~500

13 NFe2 32 位无符号 25 非铁颗粒第 3 档

>500

14 NFe_ 单精度浮点

27

V

非铁颗粒体积

体积

2、查询单通道颗粒信息命令如下：

01 03 00 00 00 02 C4 0B 01 03 00 02 00 02 65 CB 01 03 00 04 00 02 85 CA 01 03 00 06 00 02 24 0A 01 03 00 08 00 02 45 C9 01 03 00 0A 00 02 E4 09 01 03 00 0C 00 02 04 08 01 03 00 0E 00 02 A5 C8

//FE0 //FE1 //FE2 //FE3 //FE4 //FE5 //FE6 //FE7

01 03 00 10 00 02 C5 CE 01 03 00 12 00 02 64 0E 01 03 00 14 00 02 84 0F 01 03 00 16 00 02 25 CF 01 03 00 18 00 02 44 0C 01 03 00 1A 00 02 E5 CC

//FE8 // FE_V // NFE0 //NFE1 //NFE2 //NFE_V

例如：发送：01 03 00 00 00 02 C4 0B 传感器响应： 01 03 04 00 00 00 00 FA 33

地址 0x01

功能码 0x03

字节数 0x04

颗粒数信息 0x00 0x00 0x00
0x00

CRC 0x FA 0x33

3、清除累加记录命令如下：
01 06 00 00 00 00 89 CA 清除累加数据命令无返回值。

上海罗湾实业有限公司 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路333号9栋 TEL：13917337146（微信） 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luowansy.com http://www.luwatech.com.cn 颗粒计数器专业供应商


```

### 来源文件：铁屑传感器 产品使用说明书 -上海罗湾.pdf

```text
滑油屑末在线监测器 （型号：
LWTX-07）
使用说明书

目录
1 产品概述.................................................................................................................... 1 2 产品特点.................................................................................................................... 1 3 产品性能及工作环境................................................................................................ 1 4 产品组成.................................................................................................................... 2 5 安装尺寸及电气接口................................................................................................ 2
5.1 机械连接说明................................................................................................... 2 5.2 电气接口说明.................................................................................................. 3 6 安装使用说明............................................................................................................ 4 7 设备维护.................................................................................................................... 5

1 产品概述
滑油金属屑末在线监测器是行业领先的在线状态监控系统，它可以安全可靠 地监控齿轮箱由于磨损产生的金属颗粒。
滑油金属屑末在线监测器能检测润滑系统中金属颗粒的数量、尺寸、出现速 率，并确定金属颗粒的属性（铁磁性或非铁磁性）。通过及时捕获及分析润滑系 统中的金属颗粒，为机械设备提供可靠的早期预警和寿命预估。

2 产品特点
滑油金属屑末在线监测器具有以下特点：  在线监测、100%捕获磨损产生的金属颗粒  连续监测齿轮箱的磨损情况，估算齿轮箱剩余寿命  机械结构坚固，能够用于恶劣环境，且易于安装  信号输出方式为 485 通信方式

3 产品性能及工作环境

目前已开发滑油金属屑末在线监测器，其基本性能指标如表 1 所示。

型号

通孔直径 （mm）

ZXA-07

Φ7

表 1 传感器型号及性能参数

可检测尺寸范围 （µm）

最小铁 磁颗粒

最小非 铁磁颗
粒

流速 (L/min)

重量 (kg)

65

300

0.5~60

3

外廓尺寸 （mm）（长×
宽×高）

流体接头

115×125×90

SAE 法兰连 接，法兰规
格为 3/4”

工作环境：  油压：………………………..最大 20 bar（300psi）

 油温：………………………..-40℃ ~ 85℃

 周围环境温度：……………. -40℃~ 70℃

 振动：………………….……. 10Hz~50Hz：3mm（位移）

50Hz~300Hz：15g（加速度）

1/5

液体兼容性：………………..液压/润滑油、合成物/矿物、溶剂/清洁剂。
4 产品组成
滑油金属屑末在线监测器主要由传感器、信号连接线等部分组成。传感器安 装在润滑系统油路上，监测油路中的金属颗粒。信号连接线用于连接传感器和用 户终端设备。
产品如图 1 所示。

5 安装尺寸及电气接口

图 1 产品示意图

5.1 机械连接说明
传感器采用 SAE 法兰连接，连接尺寸和外观尺寸如图 2，图 3 所示。 注意事项： 1、传感器安装位置必须稳固可靠，并且远离强磁场、强振动环境。 2、油管连接时，确保法兰安装的 4 套螺丝、螺母连接可靠。 3、注意保护密封面处，密封圈完好，以免漏油现象。 4、注意流液的方向和传感器标识方向一致。

2/5

图 2 传感器安装尺寸
图 3 传感器外观
5.2 电气接口说明
本产品电气接口处采用格兰头防护，提高产品的防水防污染能力。为便于用 户接线和拆装，接线处采用航空插头形式，电气接口线序如表 2 所示。
3/5

线号

引出线 颜色

1

红

2

黑

3

绿

4

黄

5

蓝

6

NC

7

NC

表 2 航空插头电气接口线序

信号定义

类型

电气说明

供电电源正 电源输入地
信号地 RS-485(B-) RS-485(A+)
NC
NC

24VDC, 最 大 功 耗 输入，直流电压
10W,416mA@24VDC。

GND

输出，逻辑电平 485 通讯串口

输出，逻辑电平 485 通讯串口

NC

NC

NC

NC

注意事项： 1、本产品已经预先连接好各信号线，用户直接将各接插件连接即可使用，无需 另外接线。 2、确保接线顺序正确，以免错接造成产品损伤。 2、确保各电缆安置妥当，以免造成现场混乱可能造成绊倒等人身伤害。
6 安装使用说明
(1)传感器安装于待检测油路上，注意安装稳固； (2)将各个电气接插件安装牢固； (3)通电即可使用； (4)传感器上标注的箭头指向为颗粒流动方向，进行颗粒测试时，请按照此方向 进行测试。 注意事项：
请务必按照以上所述顺序安装设备，并确保连接处连接紧密，请勿热插拔任 何连接电缆，以免危害您的人身安全及损伤设备！

4/5

7 设备维护
1.在不使用设备的时候应关闭电源。 2.请勿带电对航插、电源插头进行热插拔操作。 3.尽量减少航插的装卸次数。 4.存储状态下，应对传感器上的航插等接口加护套保护，防止插针氧化。并将设 备处于常温干燥通风处。 5.非厂家专业维修人员，请勿打开传感器及设备外壳。
上海罗湾实业有限公司 ShangHai LUWATECH Industrial Co.,Ltd 地址：上海浦东新区康桥东路333号9栋 building 9 No. 333 Kangqiao East Road Pudong Shanghai China TEL（FAX）:021-58073569 TEL：13917337146（微信） E-mail：maorong.long@luowansy.com QQ:963916134 https://www.luwatech.com.cn/ http://www.luowansy.com/ https://luwatech.1688.com/ 颗粒计数器专业供应商
5/5


```

### 来源文件：铁屑传感器软件  产品使用说明书-上海罗湾202211.pdf

```text
滑油金属颗粒检测和分析软件 MetalSPEC 1.2 使用说明书
1. 软件系统概述
上海罗湾实业有限公司研制的滑油金属颗粒监测系统基础上，根据滑油 金属颗粒数据分析和处理的具体要求设计了“MetalSPEC 滑油金属颗粒实时测 量”软件，实现了滑油金属颗粒数据的实时采集及存储、颗粒直径和质量以及数 量百分比、颗粒数量及质量和采样时间的实时显示等多项功能，并提供软件包。
2. 软件系统功能模块划分
软件主界面如图 1 所示，主要包括金属颗粒直径、质量和数量实时显示表，金属颗 粒总质量和总数量实时显示表，各种颗粒直径和质量百分比统计表，颗粒直径和对应采 集时间实时显示表，以及各功能按钮。
1

（5）

（2）

（1）

（4）

（3）

图 1 主界面
● 显示窗口（1）：实时显示各种颗粒直径和质量百分比； ● 显示窗口（2）：实时显示金属颗粒直径大小、质量和数量； ● 显示窗口（3）：实时显示金属颗粒总质量和总数量； ● 显示窗口（4）：实时显示颗粒直径和对应采集时间； ● 显示窗口（5）：各功能按钮。

3. 系统使用

功能按钮如图 2 所示，包括通道选择、串口设置、参数设置、命令操作、铁磁颗粒 统计信息、非铁磁颗粒统计信息、自动刷新、数据操作等 8 个功能模块。

（5）

（6）

（8）

（1） （2）

（3） （4） 图 2 功能按钮

（7）

（9）

3.1 通道选择

该模块是实现通道的选择，观测所选通道的滑油金属颗粒数据。

3.2 串口设置

该模块的功能是实现滑油金属颗粒监测系统和上位机软件之间通信配置的设定，包

括串口传输波特率和端口号，以保证双方通信正常。波特率默认设定为 57600，端口号 则根据电脑的实际接口进行选择。
● “启动连接”按钮实现系统和上位机软件的连接；
2

● “断开连接”按钮实现系统关闭，并断开与上位机软件的连接； ● “设为默认”按钮作用是将当前设置的“波特率”和“端口号”参数保存至系 统文件中，并将其设为默认值。
3.3 参数设置
3.3.1 参数设置 点击“设置参数”按钮，弹出“参数设置”对话框。该对话框用于实现对滑油金属
颗粒监测系统中相位角、通道增益、最小颗粒直径、传感器标定系数的设定。如图 3 所示。
图 3 参数设置
● “设置”按钮实现上位机软件对系统的参数设定； ● “读取”按钮获取当前系统所设定的参数值； ● “清空”按钮清除编辑框中的内容。 3.3.2 阈值设置 点击“设置阈值”按钮，弹出“阈值设置”对话框。该对话框用于实现对滑油金属 颗粒监测系统阈值的设定，如图 4 所示。 ● “设置”按钮实现阈值的设定。
3

图 4 阈值设置

阈值的种类按颗粒类别分为铁磁颗粒和非铁磁颗粒；按数据类别分为颗粒的总质量

和大于某一直径的颗粒数量。图 4 中设定的阈值意义见表 1。

表 1 阈值意义

通道 颗粒 总质量 总质量速率 总颗粒数 总颗粒数 最大颗粒

类别

速率

直径

1 号通道

铁磁 颗粒

铁磁颗粒总 铁磁颗粒总 铁磁颗粒总 铁磁颗粒总 铁磁颗粒最

质量的阈值 质量速率的 颗粒数的阈 颗粒数速率 大直径的阈

阈值

值

的阈值

值

非铁磁 非铁磁颗粒 非铁磁颗粒 非铁磁颗粒 非铁磁颗粒 非铁磁颗粒

颗粒 总质量的阈 总质量速率 总颗粒数的 总颗粒数速 最大直径的

值

的阈值

阈值

率的阈值

阈值

当系统在运行监测过程中，某一个通道达到上述已设定的某一阈值时，上位机软件 将弹出“阈值状态”对话框，并打开报警开关。如图 5 所示。

4

图 5 阈值状态
“阈值设置”对话框中的“清除”按钮用于清除阈值。当点击“清除”按钮后，该 选项的阈值计数将被置位。只有当某一个通道中所有状态均未到达阈值时，系统才将断 开报警开关。如图 6 所示。
图 6 阈值状态
3.3.3 阈值状态 点击“阈值状态”按钮，弹出“阈值状态”对话框，如图 5，图 6 所示。
3.4 命令操作
5

● “清空命令”按钮作用是清除“主界面显示窗口（4）”中的数据； ● “清空数据”按钮作用是清除“主界面显示窗口（1）、（2）、（3）”中数据。
3.5 铁磁颗粒统计信息
该模块的功能是实现铁磁颗粒直径和质量以及数量百分比统计表、各种铁磁颗粒数 量以及速率历史曲线、铁磁颗粒总数量以及速率历史曲线、各种铁磁颗粒质量以及速率 历史曲线和铁磁颗粒总质量以及速率历史曲线的实时显示。
分别点击对应的按钮，则可显示对应的数据。
3.6 非铁磁颗粒统计信息
该模块的功能是实现非铁磁颗粒直径和质量以及数量百分比统计表、各种非铁磁颗 粒数量以及速率历史曲线、非铁磁颗粒总数量以及速率历史曲线、各种非铁磁颗粒质量 以及速率历史曲线和非铁磁颗粒总质量以及速率历史曲线的实时显示。
具体操作参照铁磁颗粒统计信息。
3.7 自动刷新
● 点击“自动刷新”按钮实现铁磁颗粒统计信息和非铁磁颗粒统计信息的自动更 新，频率为每分钟更新 1 次；
● 再次点击“自动刷新”按钮，则关闭自动刷新功能。
3.8 统计项目
● 点击“保存统计项目”按钮，可将统计项目列表中的数据（屏幕左下角）的实 时数据保存至 Excel 文件中。
3.9 数据操作
该模块的功能是实现测试数据的保存和历史数据的读取。 ● “数据保存”按钮实现对本次测试数据的保存； ● “查看数据”按钮可读取之前的测试数据； ● “查看命令数据”按钮读取之前的测试命令数据； ● “Excel 保存”按钮将测试数据保存至 Excel 文件中。
6

图 7 Excel 保存
鼠标左键单击“Excel 保存”按钮后，弹出对话框如图 7 所示。“选择文件”按钮， 用于选择将要保存的 cfg 文件；“保存路径”按钮，用于输入 Excel 文件名和保存的路径。
选择完成后，如图 8 所示。
图 8 Excel 保存
点击“确定”按钮，即将进行 Excel 文件保存。 备注：
Excel 文件保存所需要的响应时间或响应速度会根据待转换数据量的大小而不同， 若界面弹出对话框如图 9 所示，说明程序正在保存，请用户耐心等待。若保存完成，会
7

弹出提示对话框如图 10 所示。

图 9 Excel 保存

3.10 图层操作

图 10 Excel 保存

8

图 11 历史数据
当查看历史曲线数据时，界面如图 11 所示。点击鼠标右键，出现菜单如图 12 所示。 当用户希望查看某一时间段的数据时，分别在相应位置点击“设置 A 标签”和“设置 B” 标签，如图 13 所示。再点击图片左上角第三个按钮“选定坐标轴范围”，如图 14 所示。
图 12 菜单
9

图 13 设置标签 图 14 选定坐标范围
10

4. 软件处理流程图
N

开始
串口设置
参数设置 阈值设置
启动连接
实时采集 Y
准备：等待信号

信号处理 数据存储 结果显示

结束 图 15 软件流程示意图
11

5. 软件安装与说明
本产品提供绿色软件包，用户直接双击“MetalSPEC.exe”即可启动软件。 注：若电脑中已经安装先前版本的 MetalSPEC，请先卸载程序，再进行安装。

注意：初次使用或重装软件，请按照下表设置相关参数（参见 3.3.1）

参数附表

相位角设置 通道增益设置 最小颗粒直径
1#传感器标定系数

设备编号 参数名称
Fe 相位角 NFe 相位角 Fe 增益 NFe 增益 传感器 Fe 传感器 NFe Fe 参数 1 Fe 参数 2 NFe 参数 1 NFe 参数 2

20160706001

参数值

备注

298

20

10

10

200

500

25.074

0.4051

156.72

0.2594

相位角设置 通道增益设置 最小颗粒直径
1#传感器标定系数

设备编号 参数名称
Fe 相位角 NFe 相位角 Fe 增益 NFe 增益 传感器 Fe 传感器 NFe Fe 参数 1 Fe 参数 2 NFe 参数 1 NFe 参数 2

20160706002

参数值

备注

165

241

10

10

200

500

29.16

0.393

181.61

0.242

12


```

### 来源文件：LWTX-07 Technical data of online monitoring equipment for lubricating oil metal chips.pdf

```text
ShangHai LUWATECH Industrial Co.,Ltd
On line monitoring system of metal dust in lubricating oil
Product introduction
ShangHai LUWATECH Industrial Co.,Ltd
1/6

ShangHai LUWATECH Industrial Co.,Ltd
1. Company profile
Shanghai Luowan Industrial Co., Ltd. is an enterprise engaged in lubricating oil detection instruments. Its technical research and development, production and supporting processing provide guarantee for the safe operation of aeroengine, steam turbine, gas turbine, wind turbine and marine power equipment.
2. System function
The metal debris in the transmission oil will enter the transmission pipeline and generate metal debris.The on-line monitoring sensor of lubricating oil metal dust is installed in the oil return pipeline. By monitoring the size, quality, property (ferromagnetic or non ferromagnetic dust) and cumulative trend of the metal dust in the oil return pipeline, the monitoring data is recorded in real time, and the health status of the transmission equipment is determined through data demodulation.Provide reliable early warning and life prediction for mechanical equipment.
The on-line monitoring sensor for metal dust of lubricating oil is mainly composed of sensor, signal conditioning module and connecting cable (see Fig. 1), which involves knowledge in the fields of mechanics, electronics, signal processing and computer, is a typical product of the fusion of various high and new technologies.The sensor is installed on the oil circuit of the lubricating oil system (as shown in Fig. 2). Through online real-time monitoring of the cumulative state of the parameters such as the number and size of the lubricating oil metal chips in the power transmission system, the health status of the power transmission system is analyzed, so as to take active maintenance measures to ensure the reliable operation of the system.
2/6

ShangHai LUWATECH Industrial Co.,Ltd
Figure 1 system installation diagram
3/6

ShangHai LUWATECH Industrial Co.,Ltd
3. Product picture information

Figure 5 product application example

Figure 6 product diagram

Figure 3 software interface of metal chip mass percentage Fig. 4 interface of metal chip data analysis software

4/6

ShangHai LUWATECH Industrial Co.,Ltd
5/6

ShangHai LUWATECH Industrial Co.,Ltd

4. Application of civil products

Figure 7 system structure block diagram

At present, our company has developed an on-line monitor for oil metal dust for wind turbine, as shown in Figure 8.The threedimensional mechanical interface diagram is shown in Figure 9, and the electrical interface signal and wire number are shown in Table 1.

Fig. 8 on line monitoring sensor of lubricating oil metal dust for monitoring wind turbine gearbox
6/6

ShangHai LUWATECH Industrial Co.,Ltd

Table 1 electrical interface signal line number table

Wire nu1mbe r
2
3
4
5 6 7 8

Signal

type

Podewferinsituipoplny Input,

positive Power input ground

DC voltage

Positive output of iron particles

Output, square wave pulse

Positive non iron particl e
oPuatrtpouiucttlpeut

Output, square wave pulse

Positive bit Output,

output

logic

Self test

level

r(gooeurstotehpureunvrtded)

Electrical description
18-36vdc, maximum power consumption
10W,416mA@24VDC。 The pulse width is 14 MS (± 1ms) low level 20ms (± 1ms).The pulse amplitude is supply voltage
+ 00-2v, load > 1K Ω.Low level (resistance grounded) when idle.
The pulse width is 14 MS (± 1ms) low level 20ms (± 1ms).The pulse amplitude is supply voltage
+ 00-2v, load > 1K Ω.Low level (resistance grounded) when idle.
Common ground with Faulptofwreereionuptuptutgrhoiugnhd. level (supply voltage +00-2v), load > 1K Ω.Output low
level in case of fault. Common ground with power input ground.

remarks
When a particle is detected,
Output 1 pulse.The system needs to
count pulses by the host.
When necessary, the system host monitors
the signal and judges the equipment
status.

7/6

ShangHai LUWATECH Industrial Co.,Ltd

Figure 9 Three dimensional diagram of lwtx-39 on-line monitor for metal dust of lubricating oil
The on-line monitoring of lubricating metal dust on-line monitors the lubrication state of wind turbine, which can effectively provide the indication index of early wear of equipment, let the operation and maintenance personnel judge the current wear status of the equipment, arrange the operation and maintenance of the worn equipment in advance, avoid the occurrence of malignant accidents, reduce the maintenance cost, and change the regular maintenance to the condition based maintenance.
5. Technical parameters of civil products

Sensor parameters

Oil parameters

model
LWTX-07 LWTX -26

Tub

e Weigh Overall

in t kg dimension

ne

inch mm

Φr 7 ≤3 11590125
di

Φam26 ≤3 160  40  90

Workin g tempe ratur -4e0~190 (℃) -40~190

Monitoring range of metal dust

temperatu

Magnet Non

re

ic

ferroma /℃

iron gnetic

/≥μ6m5 ≥/μ30m0 ≤190

≥255 ≥590 ≤190

LWTX -39 Φet39 ≤3 160  40  90 -40~190 ≥345 ≥980 ≤190

ShangHai LUWATEeCrH Industrial Co.,Ltd

building 9 Tel (fax):

0N2o1.-538303/7mK3ma5n6g9qTiaeol:E1a3s9t 1R7o3a3d71P4u6do(nwgecShhaatn)ghai

China

E-mail：maorong.long@luowansy.com https://luwatech.1688.com

http://www.luowansy.com

http://www.luwatech.com.cn

pressur Minimum

e

velocity

/MPa

L/min

≤3.5

0.9

≤3.5

10

≤3.5

38

8/6


```

### 来源文件：LWTX-07 铁屑传感器 产品使用说明书 EN 202411.pdf

```text
Iron Chip Sensor （type：LWTX-07）
instruction
manual

List
1 Product Overview .......................................................... 3 2 Product features .......................................................... 3 3 Product performance and working environment ............................... 3
3.1 Work environment: ................................................... 3 4 Product Composition ....................................................... 4 5 Mounting dimensions and electrical connections ............................ 4
5.1 Description of mechanical connections ............................... 4 5.2 Electrical interface description .................................... 5 6 Instructions for installation and use ..................................... 6 7 Equipment Maintenance ..................................................... 7

1 Product Overview
The Slippery Oil Dust Online Monitor is an industry-leading online condition monitoring system that safely and reliably monitors metal particles in gearboxes due to wear and tear. The SOM detects the number, size and rate of occurrence of metal particles in the lubrication system and determines the properties of the particles (ferromagnetic or non-ferromagnetic). By capturing and analysing metal particles in the lubrication system in a timely manner, it provides reliable early warning and life prognosis for machinery and equipment.
2 Product features
The Slick Oil Metal Chip Online Monitor has the following features: ⚫ Online monitoring, 100% capture of metal particles generated by wear ⚫ Continuous monitoring of gearbox wear and estimation of remaining
gearbox lifetime ⚫ Rugged mechanical construction for use in harsh environments and easy
installation.
⚫ Signal output via 485 communication.
3 Product performance and working environment
On-line monitors for slippery oil metal chips have been developed, and their basic performance indicators are shown in Table 1.

Type

Table 1 Sensor models and performance parameters

Through Hole Diameter （mm）

Detectable size range（µm）

Minimum ferromag netic particle

Smallest non-
ferromag netic
particle

flow rate
(L/m in)

weig ht (kg)

Outline Dimension
(mm) (L×W×H)

fluid fitting

LWTX Φ 7 -07

SAE flange

65

300

0.5~6 3 115×125×90 connection,

0

flange size

3/4’

3.1 Work environment:

⚫ Oil pressure: 20 bar (300psi) max.

⚫ Oil temperature: ........................ ..... -40°C ~ 85°C

⚫ Ambient temperature: .... -40℃~ 70℃

⚫ Vibration: 10Hz~50Hz: 3mm (displacement)

3 /5

⚫ 50Hz~300Hz: 15g (Acceleration) Fluid compatibility: hydraulic/lubricants, synthetics/minerals, solvents/detergents.
4 Product Composition
The on-line monitor for metal chips in sliding oil mainly consists of a sensor, a signal connection line and other parts. The sensor is installed in the lubrication system oil circuit to monitor the metal particles in the oil circuit. The signal connection line is used to connect the sensor and the user terminal equipment.

line Lead Wire

number Colour

1

Red

2

Black

3

Green

4

Yellow

5

Blue

Signal Definition
Positive power supply Power Input Ground Signal ground RS-485(B-) RS-485(A+)

The products are shown in Figure 1.
Figure 1 Product Schematic
5 Mounting dimensions and electrical connections
5.1 Description of mechanical connections The sensors are connected with SAE flanges and the connection and
external dimensions are shown in Fig. 2 and Fig. 3.
Caveats:
1, the sensor installation position must be stable and reliable, and away from strong magnetic fields, strong vibration environment. 2、When connecting the oil pipe, make sure that the 4 sets of screws and nuts for flange mounting are connected reliably.
3, pay attention to the protection of the sealing surface, the seal is intact, so as to avoid oil leakage phenomenon.
4, pay attention to the direction of the flow of liquid and the direction of the sensor marking the same.

4 /5

Figure 2 Sensor mounting dimensions
Fig. 3 Sensor appearance
5.2 Electrical interface description The electrical interface of this product is protected by a granular
head, which improves the waterproof and anti-pollution ability of the product. In order to facilitate the user to connect and disassemble, the wiring is in the form of aviation plugs, and the electrical interface wiring sequence is shown in Table 2.
5 /5

Table 2 Airline plug electrical interface wiring sequence

Lead

line numb

Wire Colour

Signal Definition

typology

Electrical Description

er

1

red

Positive power supply

Input, DC Voltage

24VDC, 最 大 功 耗 10W,416mA@24VDC。

2 black

Power Input Ground

3 green

signal

GND

ground

4 yellow

5

blue

RS-485(B-) RS-485(A+)

Output, Logic Level
Output, Logic Level

485 communication port
485 communication port

6

NC

NC

NC

NC

7

NC

NC

NC

NC

Caveats:
1, the product has been pre-connected to the signal line, the user will be directly connected to the connector can be used without additional wiring.
2, to ensure that the wiring order is correct, so as not to cause damage to the product wrong connection.
3, to ensure that the cables are properly placed to avoid confusion on the scene may cause tripping and other personal injury.
6 Instructions for installation and use
(1) The sensor is installed on the oil line to be detected, pay attention to the installation of stable;
(2) The electrical connectors are installed firmly; (3) Turn on the power to use; (4) The arrow on the sensor points to the direction of particle flow,
please follow this direction when conducting particle testing. Caveats:
Be sure to install the equipment in the order described above and ensure that the connections are tightly connected. Do not hot-swap any
4

of the connecting cables as this may endanger your personal safety and damage the equipment!
7 Equipment Maintenance
1. Switch off the power when the device is not in use. 2. Do not hot-swap or hot-plug the plug with electricity. 3. Minimise the number of times the plug is loaded and unloaded. 4. 4. When the device is in storage, protect the pins on the sensor with a protective sleeve to prevent oxidation of the pins. Keep the device in a dry and ventilated place at room temperature. 5. Do not open the sensor and the equipment casing by non-manufacturer's professional maintenance personnel.
4

Instruction manual for MetalSPEC 1.2, the software for detecting and analysing metal
particles in slippery oils
1. Overview of the software system
On the basis of the LUWATECH oil slick metal particles monitoring system, the MetalSPEC oil slick metal particles real-time measurement software was designed according to the specific requirements of oil slick metal particles data analysis and processing, which realises a number of functions, such as realtime collection and storage of oil slick metal particles data, real-time display of the diameter and mass of particles as well as the percentage of the number of particles, and real-time display of the number and mass of particles and the sampling time. The software package includes a number of functions such as real-time display of particle diameter and mass, particle count and mass, and sampling time.
2. Software system function module division
The main interface of the software is shown in Figure 1 and consists of a realtime display of the diameter, mass and quantity of the metal particles, a real-
4

time display of the total mass and quantity of the metal particles, a statistical table of the percentage of diameter and mass of the various particles, a realtime display of the diameter of the particles and the corresponding time of collection, and buttons for each function.
（5）

（2）

（1）

（4）

（3）
Fig. 1 Main interface
● Display window (1): real-time display of various particle diameters and mass percentages; ● Display window (2): real-time display of the diameter size, mass and quantity of metal particles; ● Display window (3): real-time display of the total mass and quantity of metal particles; ● Display window (4): real-time display of the particle diameter and the corresponding collection time; ● Display window (5): buttons for each function.
3. System use
The function buttons are shown in Fig. 2, including 8 function modules, such as channel selection, serial port setting, parameter setting, command operation, ferromagnetic particles statistics, non-ferromagnetic particles
4

statistics, automatic refresh, data operation, and so on.

（5）

（6）

（8）

（1） （2）

（3） （4）

（7）

（9）

Figure 2 Function buttons

3.1 Channel Selection

This module is to realise the selection of the channel and observe the data of the oil slick metal particles for the selected channel.

3.2 Serial port setting
The function of this module is to realise the setting of communication configuration between the oil metal particles monitoring system and the software of the host computer, including the baud rate and port number of the serial port transmission, in order to ensure that the communication between the two sides is normal. The baud rate is set to 57600 by default, and the port number is selected according to the actual interface of the computer.

⚫ The ‘Start Connection’ button enables the connection between the system and the host computer software;
⚫ ‘Disconnect’ button to switch off the system and disconnect it from the host computer software;
⚫ The ‘Set as Default’ button saves the currently set ‘Baud Rate’ and ‘Port Number’ parameters to the system file and sets them as default values.
3.3 Parameterisation
3.3.1 Parameterisation Clicking on the ‘Set Parameters’ button brings up the ‘Parameter Settings’ dialogue box. This dialogue box is used to set the phase angle, channel gain, minimum particle diameter, and sensor calibration coefficients for the metal particle monitoring system. This is shown in Figure 3.

4

Fig. 3 Parameter setting
⚫ The ‘Set’ button enables the upper computer software to set the parameters of the system;
⚫ ‘Read’ button to obtain the parameter values set by the current system; ⚫ ‘Clear’ button clears the contents of the edit box. 3.3.2 Threshold setting Clicking on the ‘Set Thresholds’ button brings up the ‘Threshold Settings’ dialogue box. This dialogue box is used to set the thresholds for the metal particle monitoring system, as shown in Figure 4. ⚫ The ‘Set’ button enables the setting of the threshold.
Fig. 4 Threshold setting
4

The types of thresholds are classified according to the type of particle as ferromagnetic or non-ferromagnetic, and according to the type of data as the total mass of the particles and the number of particles larger than a certain diameter. The significance of the thresholds set in Figure 4 is shown in Table 1.
Table 1 Threshold significance

Partic channel le
type

total mass

Total total mass Total number particle
rate of particles count rate

Maximum particle diameter

Ferrom agneti
c partic
les

Threshold

for total mass of
ferromagnet ic
particles

Threshold for total mass rate of ferromagneti c particles

Threshold for total particle number of ferromagneti c particles

Threshold for total particle number rate
of ferromagneti c particles

Threshold for maximum diameter of ferromagneti c particles

Channel 1 Non-
ferroma gnetic particl
es

Threshold

for total

Threshold for total mass of nonferromagneti c particles

Threshold for total mass rate of
nonferromagneti c particles

Threshold for total particle number of
nonferromagneti c particles

particle number rate
of nonferromagnet
ic

Threshold for maximum diameter of
nonferromagneti c particles

particles

When one of the channels reaches the threshold value set above during the

system operation and monitoring, the software of the upper computer will pop

up the ‘Threshold Status’ dialogue box and turn on the alarm switch. As shown

in Figure 5.

4

Figure 5 Threshold state
‘The Clear button in the Threshold Settings dialogue box is used to clear the threshold. When the Clear button is clicked, the threshold count for that option is set. The system will only turn off the alarm switch if none of the states in a channel have reached the threshold. This is shown in Figure 6.

3.3.3 Threshold state

Fig. 6 Threshold state
8

Click the ‘Threshold Status’ button to bring up the ‘Threshold Status’ dialogue box, as shown in Figure 5 and Figure 6.
3.4 Command operation
⚫ The ‘Clear command’ button clears the data in the ‘Main screen display window (4)’;
⚫ The ‘Clear data’ button clears the data in the ‘Main interface display window (1), (2) and (3)’.
3.5 Statistical information on ferromagnetic particles
The function of this module is to realise the real-time display of the statistical table of the diameter and mass of ferromagnetic particles and the percentage of the quantity, the historical curve of the quantity and rate of various ferromagnetic particles, the historical curve of the total quantity and rate of ferromagnetic particles, the historical curve of the mass and rate of various ferromagnetic particles and the historical curve of the total mass and rate of ferromagnetic particles. Click on the corresponding button to display the corresponding data.
3.6 Non-ferromagnetic particle statistics
The function of this module is to display in real time a statistical table of the diameter and mass of non-ferromagnetic particles as well as the percentage of the quantity, the quantity and rate history of the various non-ferromagnetic particles, the quantity and rate history of the total number of non-ferromagnetic particles, the mass and rate history of the various non-ferromagnetic particles, and the mass and rate history of the total number of non-ferromagnetic particles.
Refer to Ferromagnetic Particle Statistics for details.
3.7 Auto-refresh
Click on the ‘Auto Refresh’ button to automatically update the statistics of ferromagnetic particles and non-ferromagnetic particles at a rate of 1 update per minute;
Click ‘Auto Refresh’ button again to close the auto refresh function.
3.8 Statistical projects
Clicking on the ‘Save Statistical Items’ button saves the real-time data of the data in the Statistical Items list (bottom left corner of the screen) to an Excel file.
3.9 数据操作
The function of this module is to realise the saving of test data and the reading of historical data. ⚫ ‘Data Save’ button enables the saving of the current test data; ⚫ ‘View Data’ button to read the previous test data;
8

⚫ ‘View Command Data’ button to read the previous test command data; ⚫ ‘Excel Save’ button saves the test data to an Excel file.
Figure 7 Excel save
Left mouse click on the ‘Excel Save’ button, the pop-up dialogue box shown in Figure 7. ‘Select File’ button, used to select the cfg file will be saved; “Save Path” button, used to enter the Excel file name and save the path.
After the selection is completed, as shown in Figure 8.
Figure 8 Excel save
8

Click on the OK button to save the Excel file. Note：
The response time or speed required to save the Excel file will vary according to the size of the data to be converted. If the interface pops up a dialogue box as shown in Figure 9, it means that the program is saving, please wait patiently. If the saving is completed, a prompt dialogue box will pop up as shown in Figure 10.Excel

Figure 9 Excel save

3.10 Layer operation

Figure 10 Excel save
8

Figure 11 Historical data
When viewing the historical curve data, the interface is shown in Figure 11. Click the right mouse button, the menu appears as shown in Figure 12. When users want to view the data of a certain time period, click ‘Set A Label’ and ‘Set B’ label in the corresponding position, as shown in Figure 13. Then click the third button ‘Select Axis Range’ in the upper left corner of the picture, as shown in Figure 14.
Figure 12 Menu
9

Figure 13 Setting up labels Figure 14 Selected coordinate range
10

4. Software Processing Flowchart
Start
Serial port setup
Parameter setting Threshold setting
Initiate connection
real time capture N
Y Preparation: waiting for signals
signal processing
data storage
The results show
End Fig. 15 Schematic diagram of software flow
11

5. Software Installation and Instructions

This product is supplied in a green package, users can directly doubleclick ‘MetalSPEC.exe’ to start the software.

Note: If a previous version of MetalSPEC is already installed on your computer, please uninstall the programme before installing it.

Note: When using or reinstalling the software for the first time, please set the parameters according to the following table (see 3.3. 1).

Parameter schedule
Equipment number Parameter name

Phase angle setting Channel Gain Setting Minimum particle diameter
1# Sensor calibration factor

Fe phase angle NFe phase angle Fe gain NFe gain sensorFe sensorNFe Fe parametric 1 Fe parametric 2 NFe parametric 1 NFe parametric 2

20160706001 parameter note value 298 20 10 10 200 500 25.074 0.4051 156.72 0.2594

Equipment number Parameter name

Phase angle setting Channel Gain Setting Minimum particle diameter
1# Sensor calibration factor

Fe phase angle NFe phase angle Fe gain NFe gain sensorFe sensorNFe Fe parametric 1 Fe parametric 2 NFe parametric 1 NFe parametric 2

20160706002 parameter note value 165 241 10 10 200 500 29.16 0.393 181.61 0.242

ShangHai LUWATECH Industrial Co.,Ltd. Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road, Pudong New Area, Shanghai TEL：139173371469 (VX) 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com Particle Counter Specialist Supplier

11


```

### 来源文件：铁屑传感器 07型 -Modbus协议-EN.pdf

```text
Iron Chip Sensor LWTX-07 Modbus protocols
1 communication method
Both sides of the communication use 485 interface communication mode, using the standard Modbus protocol, baud rate of 115200, parity bit is no parity, data bit is 8 bits, stop bit is 1 bit.
2．Data frame format
Sensor Description: The default factory-set 485 address of the sensor can be queried from the PN number of the sensor itself, e.g. PN: 20191209001, the default factory-set 485 address is 01, and so on. The sensor has a total of the following commands:
1、The command to read the full segment interval granular data is as follows:

01 03 00 00 00 1C 44 06 Sensor Response: 01 03 38 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 8F 02

address function byte Iron particle

Non-Ferrous Particle

CRC

code

count number information Number Information

0x01 0x03

0x38

0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x00 0x00 0x00 0x00

0x8F 0x02

There are 56 bytes of particle number information, and the specific particle intervals are assigned as shown in the table below:

Particle Information Data Sheet

NO. variab le name

Variable type

address offset

clarification

Range (in um)

1

Fe0 32-bit unsigned 1

Iron pellets 1st gear

50~100

2

Fe1 32-bit unsigned 3

Iron pellets 2st gear

100~150

3

Fe2 32-bit unsigned 5

Iron pellets 3st gear

150~200

4

Fe3 32-bit unsigned 7

Iron pellets 4st gear

200~250

5

Fe4 32-bit unsigned 9

Iron pellets 5st gear

250~300

6

Fe5 32-bit unsigned 11

Iron pellets 6st gear

300~350

7

Fe6 32-bit unsigned 13

Iron pellets 7st gear

350~400

8

Fe7 32-bit unsigned 15

Iron pellets 8st gear

400~450

9

Fe8 32-bit unsigned 17

Iron pellets 9st gear

10 Fe_V single precision 19 floating point

Iron particle volume

11 NFe0 32-bit unsigned 21

Non ferrous particles 1st stage

12

NFe1 32-bit unsigned 23

Non ferrous particles

2st stage

13 NFe2 32-bit unsigned 25

Non ferrous particles 3st stage

14 NFe_ single precision 27
floating point V

Volume of non-ferrous particles

>450 体积
300~400 400~500
>500
volumetric

2、The commands to query single-channel particle information are as follows:
01 03 00 00 00 02 C4 0B //FE0 01 03 00 02 00 02 65 CB //FE1 01 03 00 04 00 02 85 CA //FE2 01 03 00 06 00 02 24 0A //FE3 01 03 00 08 00 02 45 C9 //FE4 01 03 00 0A 00 02 E4 09 //FE5 01 03 00 0C 00 02 04 08 //FE6 01 03 00 0E 00 02 A5 C8 //FE7

01 03 00 10 00 02 C5 CE 01 03 00 12 00 02 64 0E 01 03 00 14 00 02 84 0F 01 03 00 16 00 02 25 CF 01 03 00 18 00 02 44 0C 01 03 00 1A 00 02 E5 CC

//FE8 // FE_V // NFE0 //NFE1 //NFE2 //NFE_V

For example, send:01 03 00 00 00 02 C4 0B

Sensor Response:

01 03 04 00 00 00 00 FA 33

address
0x01

function code
0x03

byte count
0x04

Particle Number Information
0x00 0x00 0x00

0x00

CRC
0x FA 0x33

3、The Clear Accumulated Records command is as follows:
01 06 00 00 00 00 89 CA The Clear Accumulated Data command has no return value.

ShangHai LUWATECH Industrial Co.,Ltd. Address：2F, South Gate, Building 5, No. 333 Kangqiao East Road, Pudong New Area, Shanghai TEL：139173371469 (VX) 021-58073569 E-mail：maorong.long@luowansy.com https://luwatech.1688.com http://www.luwatech.com.cn Particle Counter Specialist Supplier


```
