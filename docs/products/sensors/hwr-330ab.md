---
model: hwr-330ab
name_zh: HWR-330AB 油品介电常数含水率传感器
name_en: TBD
category: 传感器
family: sensors
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "HWR330AB 油品介电常数含水率传感器.pdf", size_mb: 0.5 }
---

# HWR-330AB 油品介电常数含水率传感器

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `HWR330AB 油品介电常数含水率传感器.pdf`（0.5 MB，官网托管）

## 机器提取文本

### 来源文件：HWR330AB 油品介电常数含水率传感器.pdf

```text
HWR330AB 



      HWR330AB 


 360�





    
     10-15 
    
    
    7*24  365 
    
    
    

            

            
            
            
            
            
            
            
            
            


   1-6
   2%
   0-20%
   0.5%
   -40-120




 1/3
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com
http://www.luwatech.com 
                               

     0.3

     
     RS485 +4-20mA 
     DC12V-28V
     <20mA+
     <20bar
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
     5--  4-20mA 
     6--  4-20mA 

 2/3
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com
http://www.luwatech.com 
                                                     


ShangHai LUWATECH Industrial Co.,Ltd
 333  5  2 
TEL13917337146  021-58073569
E-mailmaorong.long@luowansy.com
http://www.luwatech.com


 3/3
ShangHai LUWATECH Industrial Co.,Ltd  333  5 
TELFAX:021-58073569 TEL13917337146vx E-mailmaorong.long@luowansy.com
http://www.luwatech.com
```

### 来源文件：HWR330AB 油品特性传感器用户手册_v3.0.1.pdf

```text
HWR330AB 

                 HWR330AB 

                  

                          3.0.1 

1  www.luwatech.com
HWR330AB 


2019  05  24 
3.0.1

http://www.luwatech.com



      


       HWR330AB ( HWR330AB)

1. 
2. 
3. 
4. 

2  www.luwatech.com
HWR330AB 

1 

1.1 
     USB 
    HWR330AB 
    
     2  M8 6 
    USB-RS485 
    +24V 

1.2 
    USB-RS485 

                                        PL2303_Prolific_DriverInstaller_v110.rar

 

   ModbusPoll6.3.rar  Ver3.0.1.rar



3                     www.luwatech.com
HWR330AB 

2 

2.1 
      



2.1.1 
      

->->-> 1


    1 

4  www.luwatech.com
HWR330AB 

2.1.2 
      Modbus Poll  HWR330AB 

HWR330AB HWR330AB 


1Modbus Poll
       2 

    2 Modbus Poll 

5  www.luwatech.com
HWR330AB 

2HWR330AB 
       3 

                             3 HWR330AB 

6  www.luwatech.com
HWR330AB 

2.2 
       4  2s 

 HWR330AB 


    4 

7  www.luwatech.com
HWR330AB 

3 

      HWR330AB  RS485  RS232  Modbus RTU 

HWR330AB 

      GB/T19582-2008  Modbus 

3.1 

3.1.1 
      HWR330AB  GB/T19582-2008 

MODBUS  CRC CRC-16/MODBUS
x16+x15+x2+1""""
 10  5 

10 

 D0   D1  D2  D3  D4                D5  D6  D7 

               5 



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

8                 www.luwatech.com
HWR330AB 

3.2 

3.2.1 

                                       

                           9600
                           8
                           
                           1
                      1 

3.2.2 Modbus 

                                                       
             030x03                 
             040x04                 
             060x06                 
             160x10                 
                      2 Modbus 

3.2.3 Modbus 

                                                         

1     0000H      2               float ; 

2     0002H      2               float ; 1

3     0004H  04  2               float ; %

4     0006H      2               float ; 1

5     0008H      2               float ; pF

6     9000H  03  1               unsigned int

7     9000H  06  1               unsigned int

float  IEEE754  16  CDAB

   



                  3 Modbus 

   9                 www.luwatech.com
HWR330AB 

3.3 HWR330AB 

3.3.1 

[HWR330AB  1]

                                                        

                                                          
                                  00                             00
                                  03                             03
 Hi                               90                             02
 Lo                               00                             01
 Hi                               00                             01
 Lo                               01  CRC16 Lo                   45
CRC16 Lo                          A8  CRC16 Hi                   D4
CRC16 Hi                          DB

                            4  HWR330AB 

3.3.2 

                [HWR330AB    1   

26.3411  2.2105%]

                                                        
           
                                                          
                                  01                             01
 Hi                               04                             04
 Lo                               00                             08
 Hi                               00                             BA
 Lo                               00                             93
CRC16 Lo                          04                             41
CRC16 Hi                          F1                             D2
                                  C9                             78
                                                                 D5
                                      CRC16 Lo
                                      CRC16 Hi                   40
                                                                 0D
                                                                 42
                                                                 51

                            5  HWR330AB 

10                                    www.luwatech.com
HWR330AB 

       Modbus Poll  HWR330AB Modbus
Poll 

     6 Modbus Poll 

11  www.luwatech.com
HWR330AB 

     7 Modbus Poll /

12         www.luwatech.com
HWR330AB 

     8 

13         www.luwatech.com
HWR330AB 

                                       9 HWR330AB 

       9          28.9491       2.27379    
0.0019743 % 70.0217 13.2649 pF

14         www.luwatech.com
HWR330AB 

3.4 HWR330AB 
       HWR330AB 




3.4.1 
      

     10 

15  www.luwatech.com
HWR330AB 

3.4.2 
      HWR330AB  1 1100

               11 

[ HWR330AB  1  2]:

                                       
                                                

          01                           01

          06                           06

 Hi       90          Hi               90

 Lo       00          Lo               00

 Hi       00          Hi               00

 Lo       02          Lo               02

CRC16 Lo  25         CRC16 Lo          25

CRC16 Hi  0B         CRC16 Hi          0B

           6  HWR330AB 

16                   www.luwatech.com
HWR330AB 

3.4.3 

                                             12 

17  www.luwatech.com
HWR330AB 

3.5 4-20mA 
3.5.1 4-20mA 

   Ch1 
   Ch2 1%1

3.5.2 4-20mA 

Iout  4mA      12mA               20mA
                                 120.0 
Ch1   -40.0    40.0               10.0 %

Ch2   0.0 %    5.0 %

ch1  ch2 

                7 4-20mA 

3.5.3 4-20mA 
      HWR330AB  4-20mA :

                13 4-20mA 


1  M8  1  DC24V
2  M8  3  GND;
3 HWR330AB  4-20mA  1  2 

     
4  M8  5  4-20mA 

      GND 4-20mA 
5  M8  6  4-20mA 

      GND 4-20mA 
     

18             www.luwatech.com
HWR330AB 

6  4-20mA  RL1  RL2 
     4-20mA  PLC 4-20mA 
      4-20mA 

7 RL1RL2
     HWR330AB  RL1  RL2 500100
     
…（摘录截断，全文见官网托管 PDF）
```
