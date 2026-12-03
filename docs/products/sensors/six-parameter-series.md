---
model: six-parameter-series
name_zh: LUWATECH 系列六参量油品特性传感器
name_en: TBD
category: 传感器
family: sensors
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "LUWATECH系列六参量油品特性传感器20240318.pdf", size_mb: 0.7 }
---

# LUWATECH 系列六参量油品特性传感器

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `LUWATECH系列六参量油品特性传感器20240318.pdf`（0.7 MB，官网托管）

## 机器提取文本

### 来源文件：LUWATECH系列六参量油品特性传感器20240318.pdf

```text
LUWATECH  DR-600





        LUWATECH 
  
  

        DR-600 
  
  
  

        DR-600 
  
  



 
 --
 �5kg.m-3
  1~400cP 5%
  0 100
 
 
 
 
 
 
 
 
        

   

 
 
 
 
 
 
 
 
 
 
 
 



 
 
 
 
 
 
 
 
 
 
 
 
 
 
 



   NIST 

     
                                            

        (ppm)(kg.m-3)(cP)()

          0-30000ppm()

          600 kg.m-3...1250 kg.m-3 *

          1cP...400cP(500cSt)
   @25
         0...1aw
   
         1...6
   
          0...100 *
   
          10% or 10ppm 
   
          2% or 5kg.m-3 
          5% or 1cP 
          3%
   
         5%
   
          0.5
   
          1ppm
   
          0.1 kg.m-3

          0.1cP

         0.001

         0.01

          0.1

         30 () 1 /

        RS485 MODBUS RTU
        DC 9V-32V@RS485DC20V-32V@4-20mA

        < 20mA@24Vdc RS485
        max 10bar( 021-58073569)
        0... 100
        -40... 85
        -40... 80
        316/304  

        M39*1.5
        550g
        IP65
        FKM 
        2  M12 8 
        <0.3 /
                                                             

  CEASTM1657
  EXia IIB T6 Ga optional
  EN 61326-1 EN 61326-2-3 ICES-003 B 

(M12 )

        8                                       +24V DC
        5                                       GND
        1                                       RS485+/A
        3                                       RS485-/B

mm

 


ShangHai LUWATECH Industrial CO.,LTD
 333  5 

Shanghai Pudong NewArea kangQiao east road 333
TELFAX:021-58073569 TEL13917337146
E-mailmaorong.long@luowansy.com QQ:963916134

https://luwatech.1688.com
www.luwatech.com.cn
```

### 来源文件：luwatech 六参量油品特性传感器测试指导手册.pdf

```text
LUWATECH 

          LUWATECH 

               

                           

                                                                 -1-
LUWATECH 

       

1. 
2. 
3. 
4. 

                                                                 -2-
LUWATECH 

1. 

1.1 
     USB  1 
    DAVIS  1 
     1 
     1 
    USB-RS485  1 
    +24V  1 
    USB-RS485  1 

1.2 
    USB-RS485 ( 1.1 USB-RS485 

PL2303)

                     PL2303_Prolific_DriverInstaller_v110.rar

 

ModbusPollV3.60.rar       V2.2.rar

                     -3-
LUWATECH 

2. 

2.1 
       1.2 


2.1.1 

       USB-RS485 
->->->
 1 

                                          1 

                                                                 -4-
LUWATECH 

2.1.2 
1

       2 

                                              2 

2Modbus POLL 
      

                                            3 Modbus Poll V3.60 

                                                                 -5-
LUWATECH    Modbus Poll

      

V3.60  4 

                                      4 Modbus Poll V3.60 

 5 

                             5 Modbus Poll V3.60 

 Finish 6 

                                                         -6-
LUWATECH 

 6 

            7 

                                                7 

       7  6 
 8 

 8 Modbus Poll 

                -7-
LUWATECH 

2.2 
       9  15s 







       


                                           9 

                                                                 -8-
LUWATECH 

3. 

       MODBUS RTU  9600
bps1 8 1 
 10  1200 

       


3.1 MODBUS RTU 

     

      ----
      ----
      ----
      ---- 1
      ----...
      ---- n
      ----CRC16 

      10 

      D0 D1 D2 D3 D4 D5 D6 D7 

3.2 
(1) 



      CRC16  CRC16 
                                



     1      ...     n  CRC16  CRC16 
                                
         -9-
LUWATECH 



      CRC16  CRC16 
                                                        



      CRC16  CRC16 
                                                        

(2) 
   

3.3 


                              /                           

Temperature (T)           04H  0000H    2       4       
Water activity (aw)                                     
PPM (ppm)                 04H  0002H    2       4       
Viscosity (V)                                           
Density (D)               04H  0004H    2       4       
Dielectric constant (DC)                                
Address                   04H  0006H    2       4       

                          04H  0008H    2       4  

                          04H  000AH    2       4  

                          06H  9000H    1       2  

                                1 Modbus RTU 

 16  32 

                                        - 10 -
LUWATECH 

(1) 

[ 1  2]:

                             

                               
                                       01
               01                      06
 Hi                                    90
 Lo            06                      00
 Hi                                    00
 Lo            90   Hi                 02
CRC16 Lo                               25
CRC16 Hi       00   Lo                 0B

               00   Hi

               02   Lo

               25  CRC16 Lo

               0B  CRC16 Hi

                2 

(2) 

[ 1   T = 25.4843 ]:

                             

                               
                                       01
               01                      04
 Hi                                    04
 Lo            04                      41
 Hi                                    CB
 Lo            00                      E0
CRC16 Lo                               03
CRC16 Hi       00                      97
                                       87
               00  

               02

               71

               CB  CRC16 Lo

                   CRC16 Hi

                3 

                   - 11 -
LUWATECH 

(3) 

  [

 1  T = 25.6093  AW = 0.6591 PPM =

165.0310 V = 48.3878 cp D = 855.6719 kg/m3  DC =

2.2142]:

                          

                            

            01              01

            04              04

 Hi         00              18

 Lo         00              41

 Hi         00              CC

 Lo         0C              DF

CRC16 Lo    F0              D9

CRC16 Hi    0F              3F

                            28

                            BA

                            C7

                            43

                            25

                            07

                            F0

                            42

                            41

                            8D

                            1B

                            44

                            55

                            EB

                            00

                            40

                            0D

                            B5

                            74

                CRC16 Lo    F5

                CRC16 Hi    22

   4 

                - 12 -
1./

1 2 

      :
   Hi  Lo  Hi  Lo CRC16 Lo CRC16 Hi

01  03      30      32               00          02          6A          C4

                                                                 CRC16 Lo CRC16 Hi
  

01  03  04      02         00                00          00          FB      8B

2 6 

    

 1

    :

                                                                                            CRC16  CRC16
                       Lo        Hi        Lo                                                 Lo     Hi
        Hi

01  10  30      32         00            02          04          06          00     00  00  25     EB
LUWATECH 

4. 

4.1 

       M12 1*8 

              8 +24V DC
              5 GND
              1 RS485+/A
              3 RS485-/B

               10 

4.1.1 RS485 

RS485 

               11 RS485 

                      
…（摘录截断，全文见官网托管 PDF）
```
