---
model: hwr-water-content
name_zh: 含水率传感器（油中水分）
name_en: TBD
category: 传感器
family: sensors
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "含水率传感器技术资料 -罗湾luwatech 202305.pdf", size_mb: 8.9 }
---

# 含水率传感器（油中水分）

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `含水率传感器技术资料 -罗湾luwatech 202305.pdf`（8.9 MB，官网托管）

## 机器提取文本

### 来源文件：含水率传感器技术资料 -罗湾luwatech 202305.pdf

```text
HWR330B 



     HWR330B     
 

 360�





         
         
          10-15 
        
        
        
         7*24  365 
         
        
         



      
      

      
      
      



  

  
  
  
  
  
  
  
  

  17
     0-5% 0-10% 0-20%
     0.3%0.5%
     0.1%
     -40-120
     0.30.5
     0.1

     RS485 
     DC9V-28V
     <6mA+
     <100bar
     -40-85
     -40-120
     G1/2" BSP
     M8*1 6 
     6  2  UL20866 6*22AWG
     EN 61000-6-4:2007 EN 61000-6-2:2005
     316 
     IP66
     250 






M8 

                             1--  +24VDC
                             2--  RS485-A
                             3--  24VGND
                             4--  RS485-B
                             5--  4-20mA CH1
                             6--  4-20mA CH2

     27
 

       HWR330B  G1/2"

RS485  4-20mA 


                                                  37


                           HWR330B

     +                              A

    RS485                              1

    4-20mA                             2

    RS485+4-20mA                       3

 1   -40 ... 120�C                        B

 2   0 ... 5%                                   C

     0 ... 10%                                  D

     0 ... 20%                                  E

                                                F

    G 1/2" ISO                                     G

    2                                                 4

: HWR330B-A3BCG4
       

      4-20mA 2 + RS485 1 
      1 -40 ... 120�C
      2 0 ... 5%
      G1/2" ISO
      2 

                                       
                                       LWUR001
                                       LWO001
USB  RS485                             LWOT001
                                       LWCB001
                                       LWOV600
 2 M8 90�                              LWDP001
 LWOV600


                47


 Modbus poll 

                   30001  
                   30003  
                   30005  
                   30007  
                   30009  

               57
67

ShangHai LUWATECH Industrial Co.,Ltd

3335
TELFAX:021-58073569
TEL13917337146vx
E-mailmaorong.long@luowansy.com
QQ:963916134
https://luwatech.1688.com
http://www.luwatech.com


                                                  77
```

### 来源文件：HWR330 B油品特性传感器用户手册_v5.0.1.pdf

```text
HWR330B 

              HWR330B 

                  

                          5.0.1 

1   www.luwatech.com.cn
HWR330B 


2022  03  18 
5.0.1

http://www.luwatech.com.cn



      


       HWR330B ( HWR330B)

1. 
2. 
3. 
4. 

2   www.luwatech.com.cn
HWR330B 

1 

1.1 
     USB 
    HWR330B 
    
     2  M8 6 
    USB-RS485 
    +24V 

1.2 
    USB-RS485 

                                             PL2303_Prolific_DriverInstaller_v110.rar

    

                                                   ModbusPoll6.3.rar

      

3   www.luwatech.com.cn
HWR330B 

2 

2.1 
      



2.1.1 
      ->

->-> 1 

    1 

4   www.luwatech.com.cn
HWR330B 

2.1.2 
       Modbus Poll 

    2 Modbus Poll 

5   www.luwatech.com.cn
HWR330B 

    3 Modbus Poll /

6   www.luwatech.com.cn
HWR330B 

    4 Modbus Poll 

7   www.luwatech.com.cn
HWR330B 

                                                 5 Modbus Poll 

       5  28.1753  2.45818 0.036308 %
-9.50224 70.1106 13.85 pF

8   www.luwatech.com.cn
HWR330B 

2.2 
       6  2s 

 HWR330B 


    6 

9   www.luwatech.com.cn
HWR330B 

3 

      HWR330B  RS485  Modbus RTU 
HWR330B


      GB/T19582-2008  Modbus 

3.1 

3.1.1 
      HWR330B  GB/T19582-2008 

MODBUS  CRC CRC-16/MODBUS
x16+x15+x2+1""""
 10  7 

10 

 D0   D1  D2  D3  D4  D5  D6        D7 

               7 



 1 "0"

 29 

 10 "1"

3.1.2 

     

      ----
      ----
      ----
      ---- 1
      ----...
      ---- n
      ----CRC16 

10             www.luwatech.com.cn
HWR330B 

3.2 

3.2.1 

                                   

                            9600
                            8
                            
                            1

                        1 

3.2.2 Modbus 

                                                        
               040x04                
               060x06                
               160x10                

                        2 Modbus 

3.2.3 Modbus 

                                                          

1      0x0000          2          float ABCD; 

2      0x0002          2  float ABCD; -

3      0x0004  0x04    2  float ABCD; %

4      0x0006          2  float ABCD; -

5      0x0008          2  float ABCD; -

6      0x000A          2          float ABCD; pF

7      0x9000  0x04    1          unsigned int

               0x06

float  IEEE754 

                        3 Modbus 

   11                   www.luwatech.com.cn
HWR330B 

3.3 

 HWR330B [ HWR330B  1  28.1753 

 2.45818 0.036308 %-9.50224 70.1106

 13.85 pF]

                                            
                                                   
                            01                              01
 Hi                         04                              04
 Lo                         00                              18
 Hi                         00                              41
 Lo                         00                              E1
CRC16 Lo                    0C                              67
CRC16 Hi                    F0                              04
                            0F                              40
                                                            1D
                                                            52
                                                            D2
                                                            3D
                                                            14
                                                            B7
                                                            B3
                                                            C1
                                                            18
                                 CRC16 Lo                   09
                                 CRC16 Hi                   2D
                                                            42
             4  HWR330B                                     8C
                                                            38
                                                            A1
                                                            41
                                                            5D
                                                            99
                                                            9A
                                                            1C
                                                            C6

12           www.luwatech.com.cn
HWR330B 

3.4 
      HWR330B  1 11000 

3.4.1 

[ HWR330B  1 ]

                                            
                     
                            00                
                            04                       00
                            90                       04
 Hi                         00                       02
 Lo                         00                       01
 Hi                         01                       01
 Lo                         1D  CRC16 Lo             44
CRC16 Lo                    1B  CRC16 Hi             A0
CRC16 Hi

             5  HWR330B 

3.4.2 

[ HWR330B  1  2]:

                                            
                                                     
                            01                              01

            06                                06

 Hi         90                   Hi           90

 Lo         00                   Lo           00

 Hi         00                   Hi           00

 Lo         02                   Lo           02

CRC16 Lo    25                  CRC16 Lo      25

CRC16 Hi    0B                  CRC16 Hi      0B

             6  HWR330B 

13               www.luwatech.com.cn
HWR330B 

3.5 4-20mA 

3.5.1 4-20mA 
   Ch1 
   Ch2 -%--

3.5.2 4-20mA 

Iout  4mA      12mA         20mA
                           120.0 
Ch1   -40.0    40.0         10.0 %

Ch2   0.0 %    5.0 %

ch1  ch2 

                7 4-20mA 

3.5.3 4-20mA 
      HWR330B  4-20mA :

                8 4-20mA
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：330B含水率传感器技术资料 -罗湾luwatech 202305 - EN.pdf

```text
HWR330B Oil Water Content Sensor
  Outlined

  HWR330B is an intelligent sensor especially designed for online
  measurement of oil water content, its unique measurement technology is
  extremely sensitive to changes in the moisture content of the oil, real-time
  continuous online monitoring of the water content of the oil indicators, the oil
  to provide 360 �all-round real-time online monitoring for the reliable
  operation of your valuable equipment to provide a strong guarantee.
  It provides 360�all-round real-time online monitoring of the oil, which
  provides a strong guarantee for the reliable operation of your valuable
  equipment.

  Features

 Very sensitive to water contamination

 Simultaneous detection of dissolved, free and emulsified water in oils

 Up to 10-15 measurement basis for accurate measurements under harsh conditions.

  Extremely reliable and robust due to special earthing technology Easy to clean due
  to well designed probe construction

 Worldwide commercial and technical standard approvals

 7*24 hours, 365 days a year, to keep track of the quality of your equipment's oil.

  Enables you to be proactive about maintenance, avoiding unnecessary waste of money
  and time Significant savings on oil changes and waste oil disposal costs

  Reduces carbon emissions and contributes to the environment whilst reducing wasteful
  use of oil.

  Significance

There have been countless cases proving that the presence of moisture is extremely destructive to most fluids,
for example:

For lubricants and hydraulic oils, moisture can cause deterioration of oil quality, additive failure, viscosity
reduction, corrosion and rust, reduce lubrication and load-bearing capacity, aggravate wear and tear of parts and
components, reduce the service life of the system, and even cause serious accidents.

For insulating oil, moisture will destroy the insulating properties of the oil, posing a threat to the safety of power
equipment.

For fuel, moisture will reduce the combustion efficiency of the oil, and seriously cause the engine to stall, resulting
in traffic accidents. Power transformers, turbine units, engines, hydraulic drive systems and other valuable
industrial equipment, once the failure or damage, not only the economy suffers losses, but also

Once failure or damage occurs, not only the economy suffers losses, but also may cause major safety accidents.
Therefore, it is of great significance to measure the moisture in oil in real time in industrial production.

  Appliance                                Applicable oils:

  Oil field, oil refining                   Lubricants
                                            Hydraulic Oil
  Wind power, hydropower, thermal power,    Gearbox oil
  nuclear power, power transmission         Motor Oil
  Engineering machinery and vehicles        Fuel oil
                                            Insulating oils
  Aviation, navigation                      Turbine oil
                                            Various types of light oils, heavy
  Railway, road transport Iron and steel,   oils, etc.
  metallurgy

  Oil storage warehouses, petrol stations
  Industrial production lines

                                           1/7
Parameters

Measurement range        0-5% 0-10% 0-20%(customisable)
moisture content         0.3%(Typical)0.5%(maximum)
accuracy                 0.1%
resolution               -40-120
temp                     0.3(Typical)0.5(maximum)
accuracy                 0.1
resolution
Other parameters         RS485 digital output
exports                  DC9V-28V
Operating power          <6mA+ Load current
Operating current        <100bar
Allowance for work
stress                   -40-85
operating temperature    -40-120
Oil temperature          G1/2" BSP
mechanical interface     M8*1 6 pole
electrical interface     6-pole 2 metre UL20866 6*22AWG
connection cable         EN 61000-6-4:2007 EN 61000-6-2:2005
Electromagnetic
compatibility standards  316 stainless steels
Shell material           IP66
protection class         250 g
weight

Size

Wiring (M8 male)

                                              1-- red +24VDC
                                              2 -- white RS485-A
                                             3-- black 24VGND
                                             4-- green RS485-B
                                             5--yellow 4-20mA CH1
                                             6-- pink 4-20mA CH2

                         2/7
  Installation Schematic

      Due to the small size of the HWR330B, it can be easily mounted on pipework or
tank walls by means of a standard butt flange with a G1/2' female thread. The
water content signal can be displayed locally via a customised display, or connected
to a remote monitoring device via an RS485 serial communication cable, 4-20mA
analogue output signal, or a switching alarm output to achieve real-time on-line
detection of the water content and temperature of the oil product.

                                                       3/7
Order Wizard

Oil Water Content Sensor                                  HWR330B
                                                                            A
Measurement               Moisture

indicators                content + oil

                          temperature

signal output

channel 1                 RS485                                                1
channel 2                                                                      2
                          4-20mA(Optional)                                     3
                          RS485+4-20mA(Optional)
                          temp -40 ... 120�C                                           B
                          moisture                                                              C
                          content 0-5%
                          moisture                                                              D
                         
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：HWR330 B油品特性传感器用户手册_v5.0.1 - EN.pdf

```text
HWR330B Water Content Oil Characterisation Sensor

              HWR330B Moisture Content Oil
              Characterisation Sensor

                user manual

                            5.0.1

1  www.luwatech.com
 HWR330B Water Content Oil Characterisation Sensor

Preparation unit: ShangHai LUWATECH Industrial Co.,Ltd.
Preparation time: 2022.03.18
File Version: 5.0.1

Welcome to visit our website: www.luwatech.com

Representations

      No part of this manual may be reproduced in any form or by any means or
communicated to a third party without the written permission of ShangHai
LUWATECH Industrial Co.,Ltd.

       This manual describes how to use the HWR330B Water Content Oil
 Characterisation Sensor (hereinafter referred to as the HWR330B) and
 consists of the following four sections:
  1. testing tools;
  2. configuration connections;
  3. communication protocols;
  4. test instructions.

2  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

1 Test Tools

1.1 Hardware Tools
    One laptop or desktop computer with a USB port;
    One HWR330B;
    One test oil sample;
    One M8 6-core cable of 2 metres length;
    One USB-RS485 converter;
    One +24V DC regulated power supply.

1.2 software tool
    USB-RS485 Converter Driver

                                              PL2303_Prolific_DriverInstaller_v110.rar

    serial communications software

                                                     ModbusPoll6.3.rar

      If users need, related software can be obtained from our technical
      staff.

3   www.luwatech.com.cn
HWR330B Water Content Oil Characterisation Sensor

2 Configuring Connections

2.1 Installation of serial drivers and serial communication software
      It is recommended that you turn off any antivirus software on your

computer before installing the software, otherwise the installation
may fail due to errors or missing files.

2.1.1 Installing the serial port driver
      According to the serial communication software, install the

corresponding driver. After the driver is installed, you can check the
installation result under Computer -> Management -> Device Manager ->
Port Directory, and the interface after successful installation is shown
in Figure 1:

   Figure 1 Serial Driver Installation Successful Interface

4  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

2.1.2 Installation of serial communication software
      Follow the Modbus Poll software prompts for installation and setup.

   Figure 2 Modbus Poll Software Serial Port Parameter Settings

5  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

   Figure 3 Modbus Poll Software Read/Write Settings

6  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

   Figure 4 Modbus Poll Software Data Display Settings

7  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

                                      Figure 5 Modbus Poll Software Communication Interface

      Figure 5 shows the data for temperature 28.1753 �C, dielectric
constant 2.45818, moisture content 0.036308 %, oil quality -9.50224, water
content index 70.1106, capacitance 13.85 pF.

8  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

2.2 communication line connection
      Connect the communication lines as shown in Figure 6. Measurement

results can be read normally about 2s after the power is turned on. It
is important that the HWR330B probe is fully immersed in the oil (no
air bubbles in the probe air holes) during testing or normal use,
otherwise the measurement results will not characterise the current
condition of the oil sample.

   Fig. 6 Schematic diagram of communication line connection

9  www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

3 communication protocol

     HWR330B provides a standard RS485 communication interface to communicate
with the host using Modbus RTU protocol. In a complete online monitoring system,
the master control device acts as the host and HWR330B acts as the slave. Each
communication handshake always consists of an access request from the master and a
response from the slave.

     GB/T19582-2008 Specification for Industrial Automation Network Based on
Modbus Protocol.

3.1 data format

3.1.1 data frame format

The format of each byte (frame) sent by HWR330B fully follows the GB/T19582-2008
standard of the

MODBUS communication protocol, function codes support reading, writing, batch
writing, etc. The CRC checksum: (CRC-16/MODBUS x16+x15+x2+1) starts from
`address code' to `data'. The data frame consists of start bit, information bit and stop bit,
10 bits in total, as shown in Figure 7.

Frame format (10-bit):

start bit D0  D1  D2            D3     D4                   D5  D6  D7  stop bit

                                Figure 7 Data frame format

Specific definitions are given below:

Bit 1: Start bit (`0' valid);

Bits 2 to 9: Information bits;

Bit 10: Stop bit (`1' valid);

3.1.2 message format

     The format of each message received and sent by the system is as follows:

     ----address
     ----function code
     ----Amount of data
     ----Data 1
     ---- ...
     ----Data n
     ----CRC16 calibration

10                              www.luwatech.com
HWR330B Water Content Oil Characterisation Sensor

3.2 Communication parameters

3.2.1 Serial port settings

                    parametric                                 causality
       baud                                   9600
       data bit                               8-bit
       parity check                           uncalibrated
       stop bit                               1-bit

                                   Table 1 Serial Port Settings

3.2.2 Modbus function code

               function code                                          define

               040x04                            Read Input Register

               060x06                            Write Single Register

        
…（摘录截断，全文见官网托管 PDF）
```
