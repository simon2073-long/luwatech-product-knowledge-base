---
model: lwl-3
name_zh: LWL-3 在线颗粒计数器
name_en: LWL-3 Online Particle Counter
category: 颗粒计数器
family: particle-counters
status: refined
published: 2026-12-03
updated: 2026-12-04
source_files:
  - { name: "LWL-3 在线颗粒计数器详细介绍-上海罗湾20230915.pdf", size_mb: 2.8 }
  - { name: "LWL-3说明书-230915.pdf", size_mb: 2.6 }
  - { name: "LWL-3 在线颗粒计数器详细介绍-上海罗湾202310EN.pdf", size_mb: 2.3 }
  - { name: "LWL-3说明书-231220EN.pdf", size_mb: 4.3 }
---

# LWL-3 在线颗粒计数器

> **一句话定义**：LWL-3 是上海罗湾实业有限公司（LUWATECH）的在线颗粒计数器，采用遮光（消光/光阻）法按 ISO 11171/ISO 4402 原理在线检测油液中 1~1000 µm 固体颗粒的大小与数量，内置 ISO4406、NAS1638、SAE4059、GJB420A、GJB420B、GOST17216、GB/T14039 污染度等级标准，RS485 Modbus-RTU 输出，用于液压油、润滑油、变压器油、涡轮油、齿轮油、发动机油等油品的在线污染度监测。源资料共四份（中英文介绍 + 中英文说明书），中文提取标签多处丢失处已由英文说明书补全。

## 常见问题速查

### LWL-3 是什么？

LWL-3 是 LUWATECH 的在线油液颗粒计数器，用于现场在线实时监测油系统中的颗粒污染度。体积小、重量轻（500 g、77.5×70×55 mm）、检测速度快、精度高、重复性好，可工作在高温高压等恶劣工况；内置数据分析系统，可输出各通道粒径真实数据并自动判定样品等级；支持体积冲洗与时间冲洗两种模式。

### LWL-3 的检测原理是什么？

采用遮光法（Light Extinction Method，又称消光法/光阻法），定义见 ISO 11171 / ISO 4402。激光经透镜产生平行光束，垂直穿过截面积 A 的样品流通室照射光电接收器；颗粒通过时遮挡光束，电路输出幅度 E0 的负脉冲：

E0 = -(a/A)×E (V)；颗粒为球形（等效直径 d）、E=10V 时：E0 = -(d²/4A)×10 (V) = -7.854×d²/A (V)

即颗粒投影面积与脉冲电压幅值线性相关。可检测最小粒径 1 µm 或 4 µm(c)。

### LWL-3 的技术参数是什么？

| 项目 | 提取到的数值 | 标签状态 |
|---|---|---|
| 测量范围 | 1 µm ~ 1000 µm | 已确认 |
| 灵敏度（可检最小粒径） | 1 µm 或 4 µm(c) | 已确认 |
| 内置标准 | GJB420B、SAE4059F-CPC、ISO4406、GB/T14039、GJB420A、NAS1638/SAE4059F、GOST17216 | 已确认 |
| 流量范围 | 5 ~ 500 mL/min（最佳 30 mL/min） | 已确认 |
| 样品粘度 | 650 cSt | 已确认 |
| 计数体积 | 1999 mL | 已确认 |
| 计数精度 | ±0.4 污染度等级 | 已确认（± 号与标签由英文说明书补全） |
| 重合误差极限 | 40,000 颗/mL | 已确认（标签由英文说明书补全） |
| 在线压力 | 0.1–10 MPa；选配减压装置至 42 MPa | 已确认 |
| 耐压（营销口径） | 标准版耐受 100 kg 直接压力；选配减压阀至 400 kg | 已确认（中英文介绍一致） |
| 数据输出 | RS485 接口（Modbus-RTU） | 已确认 |
| 电源 | AC220V±10% 50/60Hz 或 DC12–40V，5W | 已确认（中文介绍另见「DC 9-36V 5W」，见数据说明） |
| 环境温度 | -20 ~ 60 ℃ | 重建（原文「-2060」分隔符丢失，按温度常识断字） |
| 重量 | 500 g | 已确认 |
| 外形尺寸 | 77.5 × 70 × 55 mm | 已确认（× 号为 � 替代符解码） |
| 安装孔 | 4×M3（背面 4 个安装孔） | 已确认（英文说明书印证孔数） |
| 进出油接口 | M16×2 / M10×1，快插管 6×4 mm | 已确认 |
| 电气接口 | LLPWCL-M-33 四芯圆形插座：1=RS485 A、4=RS485 B、2/3=VCC+/GND | 已确认（引脚编号来自英文说明书） |
| 标定油 | GBW(E)120017 ACFTD / GBW(E)120083 MTD | 已确认 |
| 校准依据 | GB/T21540、ISO4402、ISO11171、GB/T18854 等标准 | 已确认（英文介绍） |
| 冲洗模式 | 体积冲洗 + 时间冲洗 | 已确认（英文介绍） |

### LWL-3 内置的污染度等级标准对应哪些粒径档？

| 标准 | 提取到的粒径档 | 标签状态 |
|---|---|---|
| GJB420B / SAE4059F-CPC | >4、>6、>14、>21、>38、>70 µm(c) | 已确认 |
| ISO4406 / GB/T14039 / GJB420A / NAS1638 / GOST17216 | 中文说明书中未逐档展开 | 缺口（源文件未展开，不推测） |

### LWL-3 的 Modbus 通讯如何设置？

| 项目 | 提取到的数值 | 标签状态 |
|---|---|---|
| 协议 | Modbus RTU（寄存器 16 位） | 已确认 |
| 波特率 | 9600 bps | 已确认 |
| 数据格式 | 1 起始位、8 数据位 | 已确认 |
| 轮询间隔 | 50 ms | 已确认 |
| 写寄存器示例 | 0x000A 流量（例 50 mL/min）；0x000C（例 5 mL）；0x0010（例 1 mL）；0x000D / 0x0011 时长（例 5 s） | 部分（0x000B 等行标签丢失，不推测） |
| 读数据 | 23×2+7×7=95=0x5F 字；请求帧 `11 04 02 A0 00 5F B3 38` | 已确认 |
| 时间设置 | 0x0004 写 5 字：`07 E4 00 03 00 1F 0B 1B 00 00` = 2020-01-31 11:27:00 | 已确认 |
| 标准切换 | 0x0064 写 1 字（ISO4406 = 00 03） | 已确认 |

### LWL-3 如何安装？对压力和流量有什么要求？

用背面 4 个 M3 安装孔将仪器固定在待测系统接口附近（安装尺寸见说明书附录 I），管道连接待测系统接口→仪器进油口，出油口接回油管路或油箱。待测点压力大于 10 MPa 时需加装减压装置（选配）；待测点流量大于仪器最大允许流量时需加装流量控制阀（选配）。

### LWL-3 适用哪些油品和应用场景？

适用油品：发动机油、齿轮油、变压器油（绝缘油）、液压油、润滑油、合成油（中文介绍）；涡轮油、航空煤油、水基液压油、有机液体与聚合物溶液中的不溶性颗粒（英文说明书）。

典型场景：航空航天（液压油过滤/加油系统、清洁系统连续在线监测）；工程机械（土方/农业/林业/收割机械液压系统出厂前与日常清洁度检查）；电力（风电、齿轮箱、润滑系统）；工业设备（生产线液压系统与精密部件清洁、油品传输污染监测）；试验台（液压阀试验台、冲洗试验台及各类油液试验台）。

## 数据说明

- 字母间距提取模式：中文介绍与说明书因排版致字母间插入空格（`L i gh t Extinction`=Light Extinction、`I/ SO4 402`=ISO4402）；`�` 为 µ/×/± 等符号的替代符（`1�m`=1 µm、`4�M3`=4×M3、`�0.4`=±0.4）。表中数值已按此解码。
- 四份来源交叉印证：中文介绍（20230915）、中文说明书（230915）、英文介绍（202310EN）、英文说明书（231220EN）。中文提取多处标签丢失，已尽量由英文说明书补全；仍无法对应的行在「标签状态」列标注，不推测：中文介绍尾页数字串 6/12/3/12/24/3/10（疑似保修/服务条款）、接口耐压值 2/6/41.3 MPa、Modbus 参数第 5 项（校验位）与第 7 项「16」标签丢失等。
- 电源口径不一致：中文介绍第 4 页出现「DC 9-36V 5W」，同文件第 6 页与英文说明书均为「AC220V±10% 50/60Hz 或 DC12–40V，5W」，参数表以多数口径为准并保留此差异记录。
- 中文介绍第 3 页出现「4G」字样（标签丢失）；其余三份文件通讯均为 RS485/Modbus，未验证「4G」所指，不推测。
- 英文介绍正文误写「LWL-5 on-line particle counter …」（封面为 LWL-3），判定为源文件复制笔误（LWL-5 另有型号），参数以 LWL-3 规格表为准。
- 环境温度原文「-2060」分隔符丢失，按温度常识重建为 -20~60 ℃，与同系列产品一致。
- 英文介绍「Printing, alarming and storing functions can be realised through second…」处被摘录截断（"second" 后文字缺失），完整表述以官网托管 PDF 为准。
- 页眉页脚 NAP（`333 5`、英文说明书「2F, South Gate, Building 5, No.333 Kangqiao East Road」、021-58073569、13917337146、maorong.long@luowansy.com、QQ:963916134、luwatech.com / luwatech.1688.com）为早期印刷信息，现行 NAP 见 docs/company.md（康桥东路 333 号 9 栋 305 室）。

## 原始文档

- `LWL-3 在线颗粒计数器详细介绍-上海罗湾20230915.pdf`（2.8 MB，官网托管）
- `LWL-3说明书-230915.pdf`（2.6 MB，官网托管）
- `LWL-3 在线颗粒计数器详细介绍-上海罗湾202310EN.pdf`（2.3 MB，官网托管）
- `LWL-3说明书-231220EN.pdf`（4.3 MB，官网托管）

## 机器提取文本

### 来源文件：LWL-3 在线颗粒计数器详细介绍-上海罗湾20230915.pdf

```text
LWL-3

    

                             1

LWL-3

1. 

 LWL-3 



 




 
  
 


 
 
 
  




 
 
  


 
 
 
  

 




 
 
  
 


                                                                       2

LWL-3

2. 

        ISO 111 71 I/ SO4 402   
  L i gh t Extinction 1m  4mC
 

       A 
  E  a
  E0 

            E0= -(a/A)�E (V)
       d  E  10V

             E0= -(a/A)�E (V)
               = -[�(d/2)2]/A�10 (V)
               = -(d2/4A)�10 (V)
               = -7.854�d2/A (V)

      

         

           
                

    



                    

           
               

      3

LWL-3

3. 

 
 
 
  100  400 
 
  ISO4406NAS1638SAE4059GJB420AGJB420BOCT17216GB/

    T14039 
  GB/T21540ISO4402ISO11171GB/T18854 

    
 
 RS485  modbus PLC 

    
 
 
 
 
  4G 

    

                                                                       4

LWL-3

4. 

 
 1�m1000�m
 GJB420BSAE4059F-CPCISO4406GB/T14039GJB420ANAS1638/

    SAE4059FGOST17216
 5mL/min500mL/min30mL/min
 650cSt
 1�m4�m(c)
 1999mL
 �0.4
 40000/mL
 0.110Mpa40MPa
 RS485
 DC 9-36V 5W
 -2060
 500g
 77.5�70�55mm

                                                                       5

LWL-3

5. 

           2Mpa                       6Mpa             41.3Mpa

          0.10.6Mpa                  0.16Mpa              0.141.3Mpa
                                                 M16*2
  6                                      M16*2
  M10x*1   

   M6

   M10X1

                     1, 6x4mm



                                   M16*2  M16*2

                     2,PU  6x4mm   1.5           1.5 

  2 

  1,     M6                        M16*2         M16*2
  2  M6
  3, M6

        
  
  

                                  6

LWL-3

6. 



                                                                    2

1           LLPWCL-M-33                                                         1

   1.
   2.

                                                                          2  3

4                                                                      1        4

 VCC+
 GND
 RS485  A 
 RS485  B 

            7
70  60                                                                    77.5
LWL-3
55
7. 



                                                              70
                                                              30
                                              4�M3

   

                                                                       8

LWL-3



           100     5

           90

40
    30

        1       2

1. 4�M3 
2. 4�3.4 

mm

           9
 
 LWL-3

   8. 

 "
 " GBWE)120017ACFTD  GBWE)120083  MTD 
 
  ""
 " "
 "
 ".
   6  12 
 
 
 
  3 
  
 
 
   12 
  
    
  
  24   3 
  10 
 
 
 
 , 
   
 


ShangHai LUWATECH Industrial CO.,LTD
 333  5 
Shanghai Pudong NewArea kangQiao east road 333
TELFAX:021-58073569 TEL13917337146
E-mailmaorong.long@luowansy.com QQ:963916134
https://luwatech.1688.com
http://www.luwatech.com
```

### 来源文件：LWL-3说明书-230915.pdf

```text
LWL-3 

                
                        LWL-3

                    
                    
                    
                    
                    

                    

                        ShangHai LUWATECH Industrial Co,.LTD

ShangHai LUWATECH Industrial Co.,Ltd3335
TEL13917337146 021-58073569 https://luwatech.1688.com
http://www.luwatech.com http://www.luwatech.com.cn

                                                      

                     

. .......................................................................................... 1
. .................................................................................. 1
. .................................................................................. 2
. ...................................................................... 3

   4.1........................................................................................ 3
   4.2........................................................................................ 3
   4.3............................................................................ 4
. .................................................................................. 4
. .................................................................................. 5
   6.1 .................................................................... 5
   6.2........................................................................................ 6

      6.2.1 ......................................................................... 6
      6.2.2......................................................................... 7
   6.3........................................................................................ 8
   6.4........................................................................................ 8
 ........................................................ 10
 ................................... 12
 Modbus .................................................................. 19

                                               -I -
                                                                  LWL-3 

. 

      LWL-3 





 LWL-3 



. 

      1.1� m 1000�m
      2.GJB420BSAE4059F-CPCISO4406GB/T14039
GJB420ANAS1638/SAE4059FGOST17216
      3.5mL/min500mL/min 30mL/min
      4.650cSt
      5.1�m  4�m(c)
      6.1999mL
       7.�0.4 
      8.40000 /mL
      9.0.110Mpa
42MPa

                                                                                1   29 
LWL-3 

      10.RS485 
      11.AC220V�10%50/60Hz  DC12-40V5W
      12.-2060

. 

     1.

                                                         2

1  LLPWCL-M-33                     1

1.
2.

     2.                   2  3

      4                1        4
            VCC+
            GND
            RS485  A 
            RS485  B 

 2   29 
                                                                 LWL-3 

. 

     4.1 

      




       10Mpa


      



      



     4.2 

      1.
 4.1-
 10 
 100mL

      2.
 6.2-

      3.11 05 00 01 FF 00 DF 6A
11 05 00 01 FF 00 DF 6A

                                                                               3   29 
LWL-3 

      4.11 05 00 02 FF 00 2F 6A
11 05 00 02 FF 00 2F 6A

     4.3 

      


. 

      1. Modbus RTU 
      2. 9600bps
      3. 1 
      4. 8 
      5. 
      6. 50ms
      7. 16 
      
 Modbus 

 4   29 
                           LWL-3 

.                          

     6.1                   
                             
                         

                               ISOMTD 
                               ACFTD 

L                                GJB420B 
                             SAE4059F-CPC 
W
                                 ISO4406 
L                              GB/T14039 
                                 GJB420A 
-                          NAS1638/SAE4059F 
                                GOST17216 
3

   

                                5   29 
LWL-3 

     6.2 

      
       Modbus 
XX

      6.2.1 

            

      

      1.
      11 10 00 0A 00 01 02 XX XX EA EFXX

       50 mL/min
     11 10 00 0A 00 01 02 00 32 EA EF
      11 10 00 0A 00 01 23 5B
      2.0

                  0
      11 10 00 0B 00 01 02 XX XX 2B 29XX

      7
      11 10 00 0B 00 01 02 00 07 2B 29
      11 10 00 0B 00 01 72 9B
      3.
      11 10 00 0C 00 01 02 XX XX AB 5FXX

       5mL
      11 10 00 0C 00 01 02 00 05 AB 5F
      11 10 00 0C 00 01 C3 5A

 6   29 
                                                                 LWL-3 

      4.
      11 10 00 0D 00 03 06 XX XX XX XX
XX XX 89 E9XX--
       5s
      11 10 00 0D 00 03 06 00 00 00 00 00 05 89 E9
      11 10 00 0D 00 03 13 5B
      5.
      11 10 00 11 00 03 06 XX XX XX XX XX
XX 48 43XX--
       5s
      11 10 00 11 00 03 06 00 00 00 00 00 05 48 43
      11 10 00 11 00 03 D2 9D
      6.

                        
                        
      11 10 00 10 00 01 02 XX XX A8 C0XX

       1 mL
      11 10 00 10 00 01 02 00 01 A8 C0
      11 10 00 10 00 01 02 9C
      6.2.2 
            
      11 10 00 04 00 05 0A XX XX XX XX
XX XX XX XX XX XX 97 C6XX----
--
       2020  01  31  11  27  00  00


                                                                               7   29 
LWL-3 

      11 10 00 04 00 05 0A 07 E4 00 03 00 1F 0B 1B
00 00 97 C6

      11 10 00 04 00 05 43 5B

     6.3 

      1.
      11 04 00 01 00 65 63 71
      
-
      2.11 04 XX XX XX XX B3
38XX
       23*2+7*7=95=0x5F words
0x66
       7  0x66,  7 
 0x66+0x5F*(7-1) =0x02A0
      11 04 02 A0 00 5F B3 38
      
-

     6.4 

      GJB420BSAE4059F-CPC
ISO4406GB/T14039GJB420AGOST17216NAS1638/SAE4059F

      11 10 00 64 00 01 02 XX
XX 23 B5XX

       ISO4406
      11 10 00 64 00 01 02 00 03 23 B5
      11 10 00 64 00 01 42 86
      
      GJB420B>4�m(c)>6�m(c)>14�m(c)>21�m(c)>38�m

 8   29 
                                                                 LWL-3 

(c)>70�m(c)
      SAE4059F-CPC>4�m(c)>6�m(c)>14�m(c)>21�m(c)>

38�m
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：LWL-3 在线颗粒计数器详细介绍-上海罗湾202310EN.pdf

```text
ShangHai LUWATECH Industrial Co.,Ltd.

Online Particle Counter
              LWL-3

     ShangHai LUWATECH Industrial Co.,Ltd.

                                              1
Online Particle Counter
LWL-3

  1. Typical application

   LWL-5 on-line particle counter is a special oil contamination level detection device for on-site on-line
   measurement by adopting the counting principle of photo-resistance (shading) method specified by the
   International Hydraulic Standards Committee (IHSC). LWL-5 has the advantages of small volume, light
   weight, fast detection speed, high accuracy, good repeatability, etc., and can work under high temperature
   and high pressure and other harsh conditions. Suitable for engine oil, gear oil, transformer oil (i.e. insulating
   oil) hydraulic oil, lubricating oil, synthetic oil and other oils, can be widely used in aerospace, petrochemical,
   transport ports, iron and steel metallurgy, automotive manufacturing. Oil filtration equipment and other
   fields

  Aerospace
   Matching hydraulic oil filtration and refuelling system
   Matching Cleaning System Continuous on-line monitoring of various
  oil systems in the aerospace ground support sector ensures the
  cleanliness of the oil and the safe operation of aerospace equipment.

  Construction machinery
   Earth moving machinery
   Agricultural machinery
   Forestry machinery
   Harvesting machinery The on-line inspection of the cleanliness of the
  hydraulic system of construction machinery before leaving the factory or
  during daily use can effectively ensure the working performance of the
  various components in the system (such as piston pumps, servo valves,
  controllers, gear pumps, etc.) under load conditions.

  Power industry
   Wind turbines
   Gearboxes
   Lubrication systems Continuous online monitoring ensures that normal
  operating performance is achieved in the least amount of time.

  Industrial equipment
   Production plants
   Oil production and transport
   Refineries
   Precision product lines monitor the cleanliness of the hydraulic systems
  (cleaning systems) of all equipment throughout the production line, from
  the hydraulic control systems of machine tools, to the cleaning systems of
  precision components, to the monitoring of contamination during the
  transmission of the oil, thus enabling the integrity of the oil to be
  effectively maintained at a good level during the oil refining process.

  Test bench
   Hydraulic Valve Test Bench
   Flushing test stand
   Various oil test benches can greatly improve the efficiency of
  equipment by continuously testing the cleanliness of hydraulic system
  (lubrication system) fluids.

                                                                           2
Online Particle Counter
LWL-3

  2. Detection Principle

   The particle counters utilise the principle of the Light Extinction Method as defined in ISO 111711/SO4402
   for the detection of oil contamination. The Light Extinction method, also known as the extinction method or
   the light barrier method, can detect particles with a minimum size of 1 m or 4 m (C). The Li-ght Extinction
   method has the advantages of fast detection speed, strong anti-interference, high precision and good
   repeatability.
   The principle of the masking method is shown in the figure below, the laser light source through the lens to
   produce a set of parallel beams, parallel beams perpendicular to the cross-sectional area of A through the
   sample flow chamber, irradiation to the photoelectric receiver, when there is no particles in the liquid
   stream, the circuit output for the E voltage, when there is a liquid stream of a projected area of a particles
   through the sample flow chamber, blocking the parallel beams, so that the transmission of light attenuation,
   then the output of the circuit on a A negative pulse of amplitude E0 is output to the circuit:

               E0= -(a/A)�E (V)
         If the particle is spherical, or if the particle is described in terms of an equivalent diameter d and E is equal to

               10V then E0= -(a/A)�E (V)

                  = -[�(d/2)2]/A�10 (V)
                  = -(d2/4A)�10 (V)
                  = -7.854�d2/A (V)
         That is, the projected area of the particle and the pulse voltage amplitude are linearly related.

                                  Sample     particle
                                  Flow Room

        lenticular  diaphragm                Optical
                                             Receiver
        parallel
light   beam
source

                                                   amplifier
                                                   circuit

                                             Optical receiver
                                             target surface

                                                 sheltered area

                               3
 Online Particle Counter
 LWL-3

3. Key features

 Adopting the principle of photoresist (shading) method, using high-
    precision laser sensor, small size, high precision, stable
    performance.

 Suitable for on-site online testing, real-time monitoring of particle
    contamination in the oil system.

 Built-in data analysis system, can output the real data of each
    channel particle size and automatically determine the sample grade.

 The standard version is designed to withstand 100kg direct pressure
    and can be fitted with an optional pressure reducing valve for high
    pressure measurements up to 400kg.

 Volumetric flushing and time flushing modes are available for ease of
    use and maintenance.

 Built-in ISO4406, NAS1638, SAE4059, GJB420A, GJB420B, OCT17216, GB/
    T14039 particle contamination level standards.

 Built-in calibration function, can be calibrated according to GB/
    T21540, ISO4402, ISO11171, GB/T18854 and other standards.

 Printing, alarming and storing functions can be realised through
    second
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：LWL-3说明书-231220EN.pdf

```text
LWL-3 Online Oil Particle Counter

Online Oil Particle Counter
               LWL-3

        Product
      Instruction

                           ShangHai LUWATECH Industrial Co,.LTD

ShangHai LUWATECH Industrial Co.,Ltd.  Address2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TEL: +86 021 58073569 E-mailmaorong.long@luowansy.com

http://www.luwatech.com Particle Counter Specialist Supplier
                                        ShangHai LUWATECH Industrial Co.,Ltd.

                    CONTENTS

. Overview.................................................................................... 1
. Technical indicator..................................................................... 1
. Instrument Structure.................................................................. 2
. Instrument Installation & Testing ............................................... 3

   4.1Mounting .................................................................................. 3
   4.2Testing .................................................................................... 3
   4.3Cleaning & Maintenance ........................................................ 4
. Newsletter format...................................................................... 4
. Instrument Function.................................................................. 5
   6.1Instrument Function List......................................................... 5
   6.2Set up .................................................................................... 6

      6.2.1Test setting ...................................................................... 6
      6.2.2Time setting .................................................................... 7
   6.3Data ........................................................................................ 8
   6.4Test........................................................................................ 8
Appendix Equipment shape and installation size ........................ 10
Appendix Commonly used standard solid particle pollution level
codes..............................................................................................12
Appendix Modbus protocol ..................................................... 19

                                               -I -
                                                            LWL-3 Online Oil Particle Counter

. Overview

 LWL-3 online oil liquid particle counter is designed based on the principle of photo-resistance
 method (shading method), which detects the size and quantity of particles in the liquid by
 measuring the extent to which the light is blocked by the particles. The instrument can be widely
 used in aviation, aerospace, electric power, petroleum, chemical industry, transport, ports,
 metallurgy, machinery, automobile manufacturing and other fields, can be used for hydraulic oil,
 lubricating oil, transformer oil (insulating oil), turbine oil (turbine oil), gear oil, engine oil,
 aviation paraffin, water-based hydraulic oil and other liquids for solid particle contamination
 detection, as well as organic liquids, polymer solutions for the detection of insoluble particles.
 The detection of insoluble particles in organic liquids and polymer solutions is also carried out.
 By using the LPC-M3 online oil particle counter, users can understand the particle contamination
 in the oil in a timely manner, so as to take appropriate measures to protect the normal operation
 of the equipment.

II.Technical indicators

1. Measuring range: 1�m1000�m
2. Measurement standards: GJB420B, SAE4059F-CPC, ISO4406, GB/T14039,
GJB420A, NAS1638/SAE4059F, GOST17216
3. Flow rate range: 5mL/min to 500mL/min (optimal 30mL/min)
4. Sample viscosity: 650cSt. 5.
5. Sensitivity: 1�m or 4�m(c) 6.
6. Counting Volume: 1999mL
7. Counting accuracy: �0.4 contamination levels
8. Recombination Error Limit: 40,000 particles/mL.
9. On-line pressure: 0.1-10Mpa (optional pressure reducing device up
to 42MPa).

                                                                                        1/29
LWL-3 Online Oil Particle Counter

   10. Data output: RS485 interface
   11. Power supply: AC220V�10%, 50/60Hz or DC12-40V; 5W
   12.Ambient Temperature: -2060

.Instrument Structure

     1. Mainframe panel

                                                          2

1                   LLPWCL-M-33                                 1

1.Inlet and outlet ports: oil inlet and outlet.
2.Data and power interface: Provide power and communication

   connection for the instrument.

2. Interface definition

4-pole round jack socket pin definitions:

       VCC+                                   2              3
       GND

       RS485 pin A                         1                       4

       RS485 pin B

2/29
                                                           LWL-3 Online Oil Particle Counter

. Instrument Installation & Testing

     4.1 Mounting

       Through the four mounting holes on the rear panel of the instrument, fix the instrument
near the interface of the system to be measured, ensure that the installation is stable and the fixed
position is free from severe vibration. After fixing the instrument, use the pipeline to connect the
interface of the system to be measured to the inlet port of the instrument, and connect the drain
port to the oil return line or oil tank. See Appendix I for installation dimensions.

       High-pressure environment: If the pressure of the system interface to be measured is
greater than 10Mpa, it is necessary to install a pressure reducing device (optional). The pressure
reducing device is installed between the system interface to be tested and the inlet of the
instrument.

       High flow rate environment: If the flow rate at the test point is greater than the maximum
permissible flow rate of the instrument, it is necessary to install a flow control valve (optional).
The flow control val
…（摘录截断，全文见官网托管 PDF）
```
