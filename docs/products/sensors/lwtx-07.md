---
model: lwtx-07
name_zh: LWTX-07 铁屑传感器（型号 ZXA-07）
name_en: LWTX-07 Metal Chip Sensor (Model ZXA-07)
category: 传感器
family: sensors
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "铁屑传感器 07型 -Modbus协议(1).pdf", size_mb: 0.2 }
  - { name: "铁屑传感器 产品使用说明书 -上海罗湾.pdf", size_mb: 0.6 }
  - { name: "铁屑传感器软件  产品使用说明书-上海罗湾202211.pdf", size_mb: 3.2 }
  - { name: "LWTX-07 Technical data of online monitoring equipment for lubricating oil metal chips.pdf", size_mb: 0.8 }
  - { name: "LWTX-07 铁屑传感器 产品使用说明书 EN 202411.pdf", size_mb: 0.9 }
  - { name: "铁屑传感器 07型 -Modbus协议-EN.pdf", size_mb: 0.5 }
---

# LWTX-07 铁屑传感器（型号 ZXA-07）

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。
> 注：「滑油金属屑末在线监测系统」的系统级产品资料已并入 [metal-debris-monitoring-system](metal-debris-monitoring-system.md) 页；本页仅收录 LWTX-07 单型号资料。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `铁屑传感器 07型 -Modbus协议(1).pdf`（0.2 MB，官网托管）
- `铁屑传感器 产品使用说明书 -上海罗湾.pdf`（0.6 MB，官网托管）
- `铁屑传感器软件  产品使用说明书-上海罗湾202211.pdf`（3.2 MB，官网托管）
- `LWTX-07 Technical data of online monitoring equipment for lubricating oil metal chips.pdf`（0.8 MB，官网托管）
- `LWTX-07 铁屑传感器 产品使用说明书 EN 202411.pdf`（0.9 MB，官网托管）
- `铁屑传感器 07型 -Modbus协议-EN.pdf`（0.5 MB，官网托管）

## 机器提取文本

### 来源文件：铁屑传感器 07型 -Modbus协议(1).pdf

```text
LWTX-07 Modbus 

1

      485  Modbus  115200
 8  1 

2

     
      485  PN  PN
20191209001 485  01
     

1

     01 03 00 00 00 1C 44 06
     
     01 03 38 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 8F 02

                                                           CRC
                                                        0x8F 0x02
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
 56 

                         

                                     um
                            

1 Fe0 32                 1       1   50~100

2 Fe1 32                 3       2   100~150

3 Fe2 32                 5       3   150~200

4 Fe3 32                 7       4   200~250

5 Fe4 32                 9       5   250~300

6 Fe5 32  11                     6   300~350

7 Fe6 32  13                     7   350~400

8 Fe7 32  15                     8   400~450

9 Fe8 32  17                     9   >450

10 Fe_V                  19          

11 NFe0 32  21  1                    300~400

12 NFe1 32  23  2                    400~500

13 NFe2 32  25  3                    >500

14 NFe_                  27          

                                

V

2

01 03 00 00 00 02 C4 0B  //FE0
01 03 00 02 00 02 65 CB  //FE1
01 03 00 04 00 02 85 CA  //FE2
01 03 00 06 00 02 24 0A  //FE3
01 03 00 08 00 02 45 C9  //FE4
01 03 00 0A 00 02 E4 09  //FE5
01 03 00 0C 00 02 04 08  //FE6
01 03 00 0E 00 02 A5 C8  //FE7
01 03 00 10 00 02 C5 CE  //FE8
01 03 00 12 00 02 64 0E  // FE_V
01 03 00 14 00 02 84 0F  // NFE0
01 03 00 16 00 02 25 CF  //NFE1
01 03 00 18 00 02 44 0C  //NFE2
01 03 00 1A 00 02 E5 CC  //NFE_V

01 03 00 00 00 02 C4 0B
       
       01 03 04 00 00 00 00 FA 33

                                                          CRC
0x01   0x03               0x04        0x00 0x00 0x00  0x FA 0x33

                                            0x00

3

     01 06 00 00 00 00 89 CA
     


ShangHai LUWATECH Industrial Co.,Ltd
3339
TEL13917337146 021-58073569
E-mailmaorong.long@luowansy.com
https://luwatech.1688.com
http://www.luowansy.com
http://www.luwatech.com.cn
```

### 来源文件：铁屑传感器 产品使用说明书 -上海罗湾.pdf

```text
LWTX-07

      
                      

1 .................................................................................................................... 1
2 .................................................................................................................... 1
3 ................................................................................................ 1
4 .................................................................................................................... 2
5 ................................................................................................ 2

     5.1 ................................................................................................... 2
     5.2 .................................................................................................. 3
6 ............................................................................................................ 4
7 .................................................................................................................... 5
1 

      


      



2 

      
 100%
 
 
  485 

3 

 1 

                 1 

                                                 
        mm       �m  (L/min)            (kg)  mm�

                                                 �        
                

                  

ZXA-07  7   65  300  0.5~60             3     115�125�90  SAE 
                                                          

                                                            3/4"


 ............................. 20 bar300psi

 .............................-40 ~ 85

 ................ -40~ 70

 ............................. 10Hz~50Hz3mm

                     50Hz~300Hz15g

                     1/5
....................///

4 

      



       1 

     1 

5 

5.1 

       SAE  2 3 

1
2 4 
3
4

    2/5
                                  2 

                                           3 

    5.2 

      
 2 

                                                                  3/5
        2 

                                 
    

1                                                24VDC,    
                        
2  
                                                 10W,416mA@24VDC
       RS-485(B-)
3      RS-485(A+)           GND

4            NC          485 

5            NC          485 

6  NC                   NC  NC

7  NC                   NC  NC


1

2
2

6 

(1)
(2)
(3)
(4)



      


                   4/5
7 

1.
2.
3.
4.

5.


ShangHai LUWATECH Industrial Co.,Ltd
3339
building 9 No. 333 Kangqiao East Road Pudong Shanghai China
TELFAX:021-58073569 TEL13917337146
E-mailmaorong.long@luowansy.com QQ:963916134
https://www.luwatech.com.cn/
http://www.luowansy.com/
https://luwatech.1688.com/


                                                                  5/5
```

### 来源文件：铁屑传感器软件  产品使用说明书-上海罗湾202211.pdf

```text
MetalSPEC 1.2 

1. 

      
"MetalSPEC 
"


2. 

       1 



                                                                            1
      5

2

      1                                               4

3

                                                  1 

 1
 2
 3
 4
 5

3. 

       2 
 8 

      5        6  8

1 2   3 4  2      7                                   9

3.1 



3.2 



 57600


       ""

                                                                            2
       ""
       """"""


3.3 

3.3.1 
      """"

 3


                                                        3 

       ""
       ""
       ""
3.3.2 
      """"
 4 
       ""

                                                                            3
         4 



 4  1

         1 

      

                 

          
    
          

1                

         

         

                 

      
"" 5 

        4
                                                        5 

      """"""

 6 

                                                        6 

3.3.3 
      """" 5 6 

3.4 

                                                                            5
       """4"
       """123"

3.5 

      



      

3.6 

      



      

3.7 

       ""
 1 

       ""

3.8 

       ""
 Excel 

3.9 

      
       ""
       ""
       ""
       "Excel " Excel 

                                                                            6
                                                        7 Excel 

      "Excel " 7 ""
 cfg "" Excel 

       8 

                                                        8 Excel 

      "" Excel 


      Excel 
 9 

                                                                            7
 10 

        9 Excel 

        10 Excel 

3.10 

       8
                                                       11 

       11  12 
" A "" B"
 13 "" 14 

                                                          12 

                                                                            9
   13 
 14 

              10
4.                                          

                                  N      

                                         
                                         

                                         

                                         
                                                 Y

                                     

                                     
                                     
                                     

                                                
                                      15 

                                                    11
5. 

     "MetalSPEC.exe"
       MetalSPEC

 3.3.1

    

                          20160706001
    
                           
       Fe 
       NFe         298
       Fe 
       NFe         20
        Fe
1#      NFe        10
       Fe  1
       Fe  2       10
       NFe  1
       NFe  2      200

                   500

                   25.074

                   0.4051

                   156.72

                   0.2594

                          20160706002
    
                           
       Fe 
       NFe         165
       Fe 
       NFe         241
        Fe
1#      NFe        10
       Fe  1
       Fe  2       10
       NFe  1
       NFe  2      200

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

On line monitoring system of metal
dust in lubricating oil

   Product introduction

  ShangHai LUWATECH Industrial Co.,Ltd

                                              1/6
                     ShangHai LUWATECH Industrial Co.,Ltd

1. Company profile

      Shanghai Luowan Industrial Co., Ltd. is an enterprise engaged in
lubricating oil detection instruments. Its technical research and
development, production and supporting processing provide guarantee
for the safe operation of aeroengine, steam turbine, gas turbine, wind
turbine and marine power equipment.

2. System function

      The metal debris in the transmission oil will enter the
transmission pipeline and generate metal debris.The on-line monitoring
sensor of lubricating oil metal dust is installed in the oil return
pipeline. By monitoring the size, quality, property (ferromagnetic or
non ferromagnetic dust) and cumulative trend of the metal dust in the
oil return pipeline, the monitoring data is recorded in real time, and
the health status of the transmission equipment is determined through
data demodulation.Provide reliable early warning and life prediction
for mechanical equipment.

      The on-line monitoring sensor for metal dust of lubricating oil is
      mainly composed of sensor, signal conditioning module and
      connecting cable
(see Fig. 1), which involves knowledge in the fields of mechanics,
electronics, signal processing and computer, is a typical product of
the fusion of various high and new technologies.The sensor is installed
on the oil circuit of the lubricating oil system (as shown in Fig. 2).
Through online real-time monitoring of the cumulative state of the
parameters such as the number and size of the lubricating oil metal
chips in the power transmission system, the health status of the power
transmission system is analyzed, so as to take active maintenance
measures to ensure the reliable operation of the system.

                                                                   2/6
ShangHai LUWATECH Industrial Co.,Ltd

          Figure 1 system installation diagram

                             3/6
ShangHai LUWATECH Industrial Co.,Ltd

            3. Product picture information

Figure 5 product application example  Figure 6 product diagram

Figure 3 software interface of metal chip mass percentage Fig. 4 interface of
 metal chip data analysis software

4/6
ShangHai LUWATECH Industrial Co.,Ltd

                             5/6
                   ShangHai LUWATECH Industrial Co.,Ltd

                   Figure 7 system structure block diagram

4. Application of
civil products

      At present, our company has developed an on-line monitor for oil
metal dust for wind turbine, as shown in Figure 8.The three-
dimensional mechanical interface diagram is shown in Figure 9, and the
electrical interface signal and wire number are shown in Table 1.

Fig. 8 on line monitoring sensor of lubricating oil metal dust
for monitoring wind turbine gearbox

                                        6/6
                                     ShangHai LUWATECH Industrial Co.,Ltd

                Table 1 electrical interface signal line number table

Wire    Signal                       type         Electrical description                      remarks
nu1mbe
r       Podewferinsituipoplny Input,              18-36vdc, maximum power             When a particle is
                                                           consumption                      detected,
  2     positive                     DC
        Power input                  voltage        10W,416mA@24VDC                  Output 1 pulse.The
  3     ground                                The pulse width is 14 MS (�               system needs to
                                               1ms) low level 20ms (� 1ms).The
  4     Positive                     Output,  pulse amplitude is supply voltage      count pulses by the
        output of                     square                                                   host.
  5     iron                          wave      + 00-2v, load > 1K .Low level
  6     particles                     pulse   (resistance grounded) when idle.       When necessary, the
  7                                                                                  system host monitors
  8     Positive non                 Output,  The pulse width is 14 MS (�
               iron                   square   1ms) low level 20ms (� 1ms).The           the signal and
               particl                wave    pulse amplitude is supply voltage      judges the equipment
               e                      pulse
                                                + 00-2v, load > 1K .Low level                 status.
         oPuatrtpouiucttlpeut                 (resistance grounded) when idle.

        Positive bit Output,                         Common ground with
                                               Faulptofwreereionuptuptutgrhoiugnhd.
        output                       logic     level (supply voltage
                                              +00-2v), load > 1K .Output low
        Self test                    level
                                                           level in case of fault.
        r(gooeurstotehpureunvrtded)                  Common ground with
                                                     power input ground.

                                              7/6
                            ShangHai LUWATECH Industrial Co.,Ltd

                                        Figure 9 Three dimensional diagram of lwtx-39 on-line monitor for metal dust of
                                        lubricating oil

                  The on-line monitoring of lubricating metal dust on-line monitors
            the lubrication state of wind turbine, which can effectively provide
            the indication index of early wear of equipment, let the operation and
            maintenanc
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：LWTX-07 铁屑传感器 产品使用说明书 EN 202411.pdf

```text
Iron Chip Sensor
typeLWTX-07

  instruction

      manual
                       List

1 Product Overview .......................................................... 3
2 Product features .......................................................... 3
3 Product performance and working environment ............................... 3

      3.1 Work environment: ................................................... 3
4 Product Composition ....................................................... 4
5 Mounting dimensions and electrical connections ............................ 4

      5.1 Description of mechanical connections ............................... 4
      5.2 Electrical interface description .................................... 5
6 Instructions for installation and use ..................................... 6
7 Equipment Maintenance ..................................................... 7
    1 Product Overview

The Slippery Oil Dust Online Monitor is an industry-leading online condition
monitoring system that safely and reliably monitors metal particles in
gearboxes due to wear and tear.
The SOM detects the number, size and rate of occurrence of metal particles in
the lubrication system and determines the properties of the particles
(ferromagnetic or non-ferromagnetic). By capturing and analysing metal
particles in the lubrication system in a timely manner, it provides reliable
early warning and life prognosis for machinery and equipment.

    2 Product features

The Slick Oil Metal Chip Online Monitor has the following features:
 Online monitoring, 100% capture of metal particles generated by wear
 Continuous monitoring of gearbox wear and estimation of remaining

     gearbox lifetime
 Rugged mechanical construction for use in harsh environments and easy

     installation.

 Signal output via 485 communication.

    3 Product performance and working environment

    On-line monitors for slippery oil metal chips have been developed, and
               their basic performance indicators are shown in Table 1.

         Table 1 Sensor models and performance parameters

      Through   Detectable size                     Outline
      Hole        range�m                          Dimension
      Diameter
Type  mm        Minimum   Smallest   flow  weig  (mm) (L�W�H)  fluid
                ferromag     non-    rate  ht                  fitting
                netic                      (kg)
                particle  ferromag   (L/m
                            netic     in)

                          particle

                                                               SAE flange

LWTX  7         65        300        0.5~6 3 115�125�90 connection,
-07
                                     0                         flange size

                                                               3/4'

3.1 Work environment:

 Oil pressure: 20 bar (300psi) max.

 Oil temperature: ........................ ..... -40�C ~ 85�C

 Ambient temperature: .... -40~ 70

 Vibration: 10Hz~50Hz: 3mm (displacement)

                                 3
                                 /5
 50Hz~300Hz: 15g (Acceleration)
Fluid compatibility: hydraulic/lubricants, synthetics/minerals,
solvents/detergents.

    4 Product Composition

           The on-line monitor for metal chips in sliding oil mainly consists of a
           sensor, a signal connection line and other parts. The sensor is
           installed in the lubrication system oil circuit to monitor the metal
           particles in the oil circuit. The signal connection line is used to
           connect the sensor and the user terminal equipment.

    line Lead Wire  Signal Definition

    number Colour   Positive power
                    supply
    1  Red          Power Input Ground
                    Signal ground
    2  Black        RS-485(B-)
                    RS-485(A+)
    3  Green

    4  Yellow

    5  Blue

The products are shown in Figure 1.

                                                  Figure 1 Product Schematic

    5 Mounting dimensions and electrical connections

     5.1 Description of mechanical connections
           The sensors are connected with SAE flanges and the connection and

     external dimensions are shown in Fig. 2 and Fig. 3.

     Caveats:

     1, the sensor installation position must be stable and reliable, and away from strong
     magnetic fields, strong vibration environment.
     2When connecting the oil pipe, make sure that the 4 sets of screws and nuts for flange
     mounting are connected reliably.

     3, pay attention to the protection of the sealing surface, the seal is intact, so as to avoid oil
     leakage phenomenon.

     4, pay attention to the direction of the flow of liquid and the direction of the sensor
     marking the same.

4
/5
                         Figure 2 Sensor mounting dimensions

                                        Fig. 3 Sensor appearance

5.2 Electrical interface description
      The electrical interface of this product is protected by a granular

head, which improves the waterproof and anti-pollution ability of the
product. In order to facilitate the user to connect and disassemble, the
wiring is in the form of aviation plugs, and the electrical interface
wiring sequence is shown in Table 2.

                                                                  5
                                                                  /5
Table 2 Airline plug electrical interface wiring sequence

      Lead

line  Wire      Signal    typology            Electrical
numb  Colour  Definition                      Description

er

1     red     Positive    Input, DC      24VDC,    
                power     Voltage        10W,416mA@24VDC
               supply

2 black       Power
              Input
              Ground

3 green       signal                     GND

              ground

4 yellow      RS-485(B-)  Output, Logic  485 communication
              RS-485(A+)        Level    port
5   
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：铁屑传感器 07型 -Modbus协议-EN.pdf

```text
Iron Chip Sensor LWTX-07 Modbus protocols

   1 communication method

     Both sides of the communication use 485 interface communication
     mode, using the standard Modbus protocol, baud rate of 115200,
     parity bit is no parity, data bit is 8 bits, stop bit is 1 bit.

2Data frame format

     Sensor Description:
     The default factory-set 485 address of the sensor can be queried
from the PN number of the sensor itself, e.g. PN: 20191209001, the
default factory-set 485 address is 01, and so on.
     The sensor has a total of the following commands:

     1The command to read the full segment interval granular
     data is as follows:

     01 03 00 00 00 1C 44 06
     Sensor Response:
     01 03 38 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 8F 02

address function byte Iron particle   Non-Ferrous Particle  CRC

code       count number information Number Information

0x01 0x03  0x38  0x00 0x00 0x00 0x00  0x00 0x00 0x00 0x00   0x8F 0x02
                 0x00 0x00 0x00 0x00  0x00 0x00 0x00 0x00
                 0x00 0x00 0x00 0x00  0x00 0x00 0x00 0x00
                 0x00 0x00 0x00 0x00  0x00 0x00 0x00 0x00

                 0x00 0x00 0x00 0x00

                 0x00 0x00 0x00 0x00

                 0x00 0x00 0x00 0x00

                 0x00 0x00 0x00 0x00

                 0x00 0x00 0x00 0x00

                 0x00 0x00 0x00 0x00
There are 56 bytes of particle number information, and the specific particle
intervals are assigned as shown in the table below:

               Particle Information Data Sheet

NO. variab     Variable  address     clarification          Range (in um)
         le    type      offset
         name

1   Fe0 32-bit unsigned 1            Iron pellets 1st gear  50~100

2   Fe1 32-bit unsigned 3            Iron pellets 2st gear  100~150

3   Fe2 32-bit unsigned 5            Iron pellets 3st gear  150~200

4   Fe3 32-bit unsigned 7            Iron pellets 4st gear  200~250

5   Fe4 32-bit unsigned 9            Iron pellets 5st gear  250~300

6   Fe5 32-bit unsigned 11           Iron pellets 6st gear  300~350

7   Fe6 32-bit unsigned 13           Iron pellets 7st gear  350~400

8   Fe7 32-bit unsigned 15           Iron pellets 8st gear  400~450

9   Fe8 32-bit unsigned 17           Iron pellets 9st gear  >450
                                                            
10 Fe_V single precision 19          Iron particle volume
                     floating point                             300~400
                                                                400~500
11 NFe0 32-bit unsigned 21           Non ferrous particles
                                     1st stage                     >500

12  NFe1 32-bit unsigned 23          Non ferrous particles  volumetric

                                     2st stage

13 NFe2 32-bit unsigned 25           Non ferrous particles
                                     3st stage

14 NFe_ single precision 27          Volume of non-ferrous
                                     particles
                     floating point
            V

2The commands to query single-channel particle information are
as follows:

          01 03 00 00 00 02 C4 0B //FE0
          01 03 00 02 00 02 65 CB //FE1
          01 03 00 04 00 02 85 CA //FE2
          01 03 00 06 00 02 24 0A //FE3
          01 03 00 08 00 02 45 C9 //FE4
          01 03 00 0A 00 02 E4 09 //FE5
          01 03 00 0C 00 02 04 08 //FE6
          01 03 00 0E 00 02 A5 C8 //FE7
01 03 00 10 00 02 C5 CE  //FE8
01 03 00 12 00 02 64 0E  // FE_V
01 03 00 14 00 02 84 0F  // NFE0
01 03 00 16 00 02 25 CF  //NFE1
01 03 00 18 00 02 44 0C  //NFE2
01 03 00 1A 00 02 E5 CC  //NFE_V

For example, send:01 03 00 00 00 02 C4 0B

Sensor Response:

01 03 04 00 00 00 00 FA 33

address  function code   byte count  Particle Number      CRC
                                     Information
0x01          0x03         0x04                       0x FA 0x33
                                     0x00 0x00 0x00

                                           0x00

3The Clear Accumulated Records command is as follows:

     01 06 00 00 00 00 89 CA
     The Clear Accumulated Data command has no return value.

ShangHai LUWATECH Industrial Co.,Ltd.
Address2F, South Gate, Building 5, No. 333 Kangqiao East Road,
Pudong New Area, Shanghai
TEL139173371469 (VX) 021-58073569
E-mailmaorong.long@luowansy.com
https://luwatech.1688.com
http://www.luwatech.com.cn
Particle Counter Specialist Supplier
```
