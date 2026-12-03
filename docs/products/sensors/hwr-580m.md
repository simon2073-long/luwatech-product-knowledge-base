---
model: hwr-580m
name_zh: HWR-580M 酸值电阻率传感器
name_en: TBD
category: 传感器
family: sensors
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "HWR-580M酸值电阻率传感器V1.2 -罗湾.pdf", size_mb: 0.5 }
---

# HWR-580M 酸值电阻率传感器

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `HWR-580M酸值电阻率传感器V1.2 -罗湾.pdf`（0.5 MB，官网托管）

## 机器提取文本

### 来源文件：HWR-580M酸值电阻率传感器V1.2 -罗湾.pdf

```text
HWR-580M 



      HWR-580M            EIS
Electrochemical Impedance Spectroscopy


EIS 
 2 HWR-580M 



      HWR-580M 


      HWR-580M 




   EIS 

         

   

         

   

         10-15 0.001% 100 

   

         

   

         EN61326-1EN61000-6-4 

 1/4
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com

   http://www.luwatech.com 
                                                     



    724h 
    
    
    
    

         
    
    

  

  
  
  
  
  



  0.000...1.000 mgKOH/g
  0.001 mgKOH/g
  10%  0.05 mgKOH/g 

  6�109~6000�109�cm
  0.1�109�cm
  10% 1�109�cm 

  -40...85
  0.1
  0.5

  
  
  RS485 4-20mA 4G 
  DC9V-30V 4-20mA  DC20V
  <20mA+


 2/4
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com

   http://www.luwatech.com 
                              
 
     <10bar 021-58073569
     -40...85
     -40...120
     G1/2" BSP
     ED  23.9*18.5*1.5mm
     25...30Nm
     M8*1 6 
     6  2  UL20866 6*22AWG 
     316 
     IP65
      260 
mm   EN 61000-6-4 EN 61000-6-2

M8 

     1  +24V DC
     2  RS485+/A
     3  GND
     4  RS485-/B
     5  4-20mA 
     6  4-20mA 

 RS485 4-20mA +RS485 +


 3/4
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com

   http://www.luwatech.com 
                                                     


ShangHai LUWATECH Industrial Co.,Ltd
 333  5  2 
TEL13917337146  021-58073569
E-mailmaorong.long@luowansy.com
https://luwatech.1688.com
http://www.luwatech.com


 4/4
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com

   http://www.luwatech.com
```

### 来源文件：HWR-580M 油品特性传感器用户手册 v1.0.1.pdf

```text
HWR-580M 

               HWR-580M 

                  

                                      v1.0.1

1  www.luwatech.com
HWR-580M 


2023  05  28 
1.0.1

www.luwatech.com



      


       HWR-580M ( HWR-580M)

1. 
2. 
3. 
4. 

2  www.luwatech.com
HWR-580M 

1 

1.1 
     USB  PC 
    HWR-580M 
    
    M8 6 
    USB-RS485 
    +24V 

1.2 
    USB-RS485 

                                            PL2303_Prolific_DriverInstaller_v110.rar

    

                                                   ModbusPoll6.3.rar

      

3  www.luwatech.com
HWR-580M 

2 

2.1 
      



2.1.1 
      

->->-> 1


    1 

4  www.luwatech.com
HWR-580M 

2.1.2 
       Modbus Poll 

    2 Modbus Poll 

5  www.luwatech.com
HWR-580M 

    3 Modbus Poll /

6          www.luwatech.com
HWR-580M 

    4 Modbus Poll 

7          www.luwatech.com
HWR-580M 

                                                  5 Modbus Poll 

       5  0.228815 mgKOH/g 4536.77�109 �cm
 1.53529 V 28.2722 

8          www.luwatech.com
HWR-580M 

2.2 

       6  3 
 HWR-580M 


    6 

9  www.luwatech.com
HWR-580M 

3 

      HWR-580M  RS485  Modbus RTU 
HWR-580M


      GB/T19582-2008  Modbus 

3.1 

3.1.1 
      HWR-580M  GB/T19582-2008 

MODBUS  CRC 
CRC-16/MODBUS x16+x15+x2+1""""
 10  7 

10 

 D0   D1  D2  D3  D4                D5  D6  D7 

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

10                www.luwatech.com
   HWR-580M 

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

                                                            

1  0x0000         2                 float ABCD ; mgKOH/g

2  0x0002  04     2                 float ABCD ; 109�cm
                  2                 float ABCD ; V
3  0x0004

4  0x0006         2                 float ABCD ; 

5  0x9000  0x04   1                 unsigned int

           0x06

   float  IEEE754 

                          3 Modbus 

   11                    www.luwatech.com
HWR-580M 

3.3 

   HWR-580M [ HWR-580M  1  0.2292956

mgKOH/g 4533.868�109 �cm 1.535723 V 28.91157 ]

                                  

                                    

            01                      01

            04                      04

 Hi         00                      10

 Lo         00                      3E

 Hi         00                      6A

 Lo         08                      CC

CRC16 Lo    F1                      78

CRC16 Hi    CC                      45

                                    8D

                                    AE

                                    F2

                                    3F

                                    C4

                                    92

                                    95

                                    41

                                    E7

                                    4A

                                    E4

                CRC16 Lo            E3

                CRC16 Hi            9E

             4  HWR-580M 

  12            www.luwatech.com
HWR-580M 

3.4 
      HWR-580M  1 1100, 0 

3.4.1 

[ HWR-580M  1]

                                         
                                                  
                                                         00
              00                                         04
                                                         02
 Hi           04                                         00
 Lo                                                      01
 Hi           90                                         45
 Lo                                                      30
CRC16 Lo      00        Hi
CRC16 Hi
              00        Lo

              01       CRC16 Lo

              1D       CRC16 Hi

              1B

               5  HWR-580M 

3.4.2 

[ HWR-580M  1  2]

                                         

                                           
                                                  01
              01                                  06
 Hi                                               90
 Lo           06                                  00
 Hi                                               00
 Lo           90        Hi                        02
CRC16 Lo                                          25
CRC16 Hi      00        Lo                        0B

              00        Hi

              02        Lo

              25       CRC16 Lo

              0B       CRC16 Hi

               6  HWR-580M 

13                     www.luwatech.com
HWR-580M 

3.5 4-20mA 

3.5.1 4-20mA 
   Ch1 
   Ch2 mgKOH/g

3.5.2 4-20mA 

Iout           4mA    12mA              20mA

Ch1            -40.0  40.0              120.0
                                         1.0
Ch2mgKOH/g     0.0    0.5

ch1  ch2 

                       7 4-20mA 

3.5.3 4-20mA 
      HWR-580M  4-20mA :

                8 4-20mA 


1  M8  1  DC24V
2  M8  3  GND;
3 HWR-580M  4-20mA  1  2 

     
4  M8  5  4-20mA 

      GND 4-20mA 
5  M8  6  4-20mA 

      GND 4-20mA 

      14              www.luwatech.com
HWR-580M 

6  4-20mA  RL1  RL2 
     4-20mA  PLC 4-20mA 
      4-20mA 

7 RL1RL2
     HWR-580M  RL1  RL2 500100
     500HWR-580M  22V-28V DC 
    

3.5.4 4-20mA 

                                     

 -40.0 ... 120.0   T = ( Iout � 4 ) * (120.0-(-40.0)) / ( 20 � 4 ) - 40.0

    0.0 ... 1.0 mgKOH/g A = ( Iout � 4 ) * (1.0-0.0) / ( 20 � 4 ) + 0.0



                    8 4-20mA 

15                 www.luwatech.com
HWR-580M 

3.5.5 L
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：HWR-580M 油品特性传感器用户手册 v1.0.1 - EN.pdf

```text
HWR-580MOil Characterisation Sensor User Manual

        HWR-580MOil Characterisation Sensor

               user manual

                                      v1.0.1

1  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

Preparation unit: ShangHai LUWATECH Industrial Co.,Ltd.
Preparation time: 2023.05.28
File Version: 1.0.1

Welcome to visit our website: www.luwatech.com

Representations

      No part of this manual may be reproduced in any form or by any means or
communicated to a third party without the written permission of ShangHai
LUWATECH Industrial Co.,Ltd.

      This manual explains how to use the HWR-580M Oil Characteristics Sensor
(hereinafter referred to as the HWR-580M), and consists of the following four
sections:
1. testing tools;
2. configuration connections;
3. communication protocols;
4. test instructions.

2  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

1 Test Tools

1.1 Hardware Tools
    PC with USB interface;
    HWR-580M sensor;
    Test oil sample;
    M8 6-core cable;
    USB-RS485 converter;
    +24V DC regulated power supply.

1.2 Software tool
    USB-RS485 Converter Driver

                                            PL2303_Prolific_DriverInstaller_v110.rar

    serial communications software

                                                   ModbusPoll6.3.rar

If users need, related software can be obtained from our technical staff.

3  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

2 Configuring Connections

2.1 Installation of serial drivers and serial communication software
      It is recommended that you close the antivirus software on your

computer before installing the software, otherwise it may report errors
or lose files and cause the installation to fail.

2.1.1 Installing the serial port driver
      Users should install the corresponding driver according to the serial

port communication software used. After the driver is installed, you can
check the installation result under Computer->Management->Device
Manager->Port Directory, and the interface after successful installation
is shown in Figure 1:

   Figure 1 Serial Driver Installation Successful Interface

4  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

2.1.2 Installation of serial communication software
      Follow the Modbus Poll software prompts for installation and setup.

   Figure 2 Modbus Poll Software Serial Port Settings

5  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

   Figure 3 Modbus Poll Software Read/Write Settings

6  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

   Figure 4 Modbus Poll Software Data Display Settings

7  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

                                  Figure 5 Modbus Poll Software Communication Interface

      Fig. 5 shows data indicating: acid value 0.228815 mgKOH/g, resistivity 4536.77
� 109 -cm, dielectric loss voltage 1.53529 V, and temperature 28.2722 .

8  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

2.2 Communication line connection

      Connect the communication lines as shown in Figure 6. Measurement
results can be read normally about 3 seconds after the power is turned
on. Special attention should be paid to the fact that the HWR-580M probe
must be completely submerged in the oil (no air bubbles at the probe's
air holes) during testing or normal use, otherwise the measurement results
will not be able to characterise the current condition of the oil sample.

   Figure 6 Schematic diagram of communication line connection

9  www.luwatech.com
HWR-580MOil Characterisation Sensor User Manual

3 Communication protocol

      HWR-580M provides standard RS485 communication interface externally and
uses Modbus RTU communication protocol to communicate with the host. In a
complete online monitoring system, the master control device acts as the host and
HWR-580M acts as the slave. Each communication handshake is always an access
request from the host and a response from the slave.

      Use specification standard: `GB/T19582-2008 Industrial Automation Network
Specification Based on Modbus Protocol'.

3.1 Data format

3.1.1 Data frame format
      HWR-580M sends each byte (frame) format fully comply with the

GB/T19582-2008 standard MODBUS communication protocol, function code support
read, write, batch write and so on. The CRC check: (CRC-16/MODBUS
x16+x15+x2+1) starts from `address code' to `data'. The data frame contains start bit,
information bit and stop bit, a total of 10 bits, as shown in Figure 7.

Frame format (10-bit):

start bit D0  D1      D2  D3  D4                                D5  D6  D7 stop bit

                                    Figure 7 Data frame format
The specific definitions are as follows:
Bit 1: start bit (`0' is valid);
Bits 2 to 9: information bits;
Bit 10: stop bit (`1' valid);

3.1.2 Message format

The format of each message received and sent by the system is as follows

      ----address
      ----Function code
      ----Data number
      ----Data 1
      ----...
      ----Data n
      ----CRC16 calibration

10                            www.luwatech.com
   HWR-580MOil Characterisation Sensor User Manual

   3.2 Communication parameters

   3.2.1 Serial port settings

                 parametric                            causality

       baud                              9600

       data bit                          8 place

       parity check                      uncalibrated

       stop bit                          1 place

                             Table 1 Serial Port Settings

   3.2.2 Modbus function code

                 function code                                  define

                       040x04              Read Input Register

                       060x06              Write Single Register

                       160x10              Write multiple registers

                       Table 2 Modbus func
…（摘录截断，全文见官网托管 PDF）
```

### 来源文件：HWR-580M酸值电阻率传感器V1.2 -罗湾 - EN.pdf

```text
ShangHai LUWATECH Industrial Co.,Ltd.

   HWR-580MAcid Resistivity Sensor

Overview

      The HWR-580M Acid Resistivity Sensor uses EIS
(Electrochemical Impedance Spectroscopy)
impedance spectroscopy technology to continuously
monitor, measure, and report on the acid value of
the oil, as well as the resistivity and temperature of
the oil. Compared to traditional commercially
available dielectric constant measurement
technology, EIS impedance spectroscopy technology
improves data detection accuracy by two orders of
magnitude.HWR-580M is also capable of real-time,
on-line measurement of all types of lubricating oils,
hydraulic oils, compressor oils, gasoline, diesel fuel, paraffin and other petroleum product
changes.

      The HWR-580M is easy to install, with a simple plug-and-play data interface to connect to
on-site display and monitoring systems.

      Through simple installation and use, the HWR-580M provides real-time insight into the
condition of your equipment, helping to avoid potential malfunctions, eliminate unnecessary
maintenance, and reduce your operating costs.

Specificities

   EIS impedance spectroscopy

         Capturing changes in the acid value of fluids

   Resistivity monitoring

         Rapidly understand the electrostatic safety, electrical insulation, purity and other
         properties of the oil through real-time monitoring.

   Upgraded Accuracy and Sensitivity Guarantee

         10-15 resolution, 0.001% subtle changes reliably identified, 100 times more accurate than
         common dielectric constant sensors

   Reliable and robust

         New grounding technology for use in the most extreme industrial environments

   Global Business and Technology Standards Certification

         EN61326-1, EN61000-6-4 EMC certification

1/4

ShangHai LUWATECH Industrial Co.,Ltd  Address2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TELFAX: +86 021 58073569   E-mailmaorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier
                                   ShangHai LUWATECH Industrial Co.,Ltd.

Benefit

    724h monitoring of oil conditions provides insight into the true
         state of equipment

    Enables effective equipment management, improving reliability,
         efficiency and profitability

    Reduces maintenance costs by accurately identifying oil service life

    Reliably predicts optimal maintenance schedules, eliminating
         unnecessary maintenance and downtime

    Ensure optimal oil condition and early warning of wear particles
         and damage before they occur, reducing breakdowns and damage,
         improving efficiency and extending equipment life

    Reduce oil sampling and consumption, reducing laboratory
         analyses

    Reduce carbon emissions and help protect the environment

Appliance                             Applicable oils:

Power, Energy                         Lubricants, Hydraulic Fluids
Mining, steel, metallurgy             Gearbox oil
Shipbuilding, railway                 Engine oils, fuels
Manufacturing industry hydraulic,     Turbine oil
lubrication equipment                 Transformer oil
Petroleum, chemical industry

Parameters

Acid value indicator:                 0.000...1.000 mgKOH/g
Acid value measuring range            0.001 mgKOH/g
Acid value resolution                 10% or 0.05 mgKOH/g, whichever is greater.
Acid value accuracy (typical)
Resistivity indicators:               6�109~6000�109�cm
Resistivity Measuring Range           0.1�109�cm
Resistivity Resolution                10% or 1�109�cm, whichever is greater
Resistivity accuracy (typical)
Temperature indicators:               -40...85
Temperature measuring range           0.1
Temperature resolution                0.5
Temperature accuracy (typical)
Other parameters                      Suitable for most mineral, synthetic and semi-synthetic oils
Applicable oils

2/4

ShangHai LUWATECH Industrial Co.,Ltd  Address2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TELFAX: +86 021 58073569        E-mailmaorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier
                                      ShangHai LUWATECH Industrial Co.,Ltd.

Feedback                              Oxidants, water, impurities, acid value, alkali value, wear
                                      particles, viscosity change, oil temperature
Export                                RS485 digital output, optional (4-20mA analogue output, 4G
                                      cloud)
Operating power                       DC9V-30V (minimum DC20V if 4-20mA output is selected)
Operating current                     <20mA+ Load current
Allowance for work stress             <10bar(Please enquire for more pressure)
Operating temperature                 -40...85
Probe oil temperature                 -40...120
Mechanical interface                  G1/2" BSP
Sealing material                      ED fluoroelastomer sealing ring 23.9*18.5*1.5mm
Torsion                               25...30Nm
Electrical interface                  M8*1 6 core
Connection cable                      6 pole 2m UL20866 6*22AWG (elbow, straight optional)
Shell material                        316 stainless steels
Protection class                      IP65
Weight                                Approx. 260 g
Electromagnetic compatibility         EN 61000-6-4 EN 61000-6-2
standards

Overall Dimension (mm)

3/4

ShangHai LUWATECH Industrial Co.,Ltd  Address2F, South Gate, Building 5, No. 333 Kangqiao East Road,

Pudong New Area, Shanghai

TELFAX: +86 021 58073569       E-mailmaorong.long@luowansy.com

http://www.luwatech.com.cn Particle Counter Specialist Supplier
                                      ShangHai LUWATECH Industrial Co.,Ltd.

Wiring (M8 male)

                                      1red                       +24V DC
                                      2white
    
…（摘录截断，全文见官网托管 PDF）
```
