---
model: lwl-8
name_zh: LWL-8 润滑油在线监控系统集成方案
name_en: TBD
category: 颗粒计数器
family: particle-counters
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "LWL-8  润滑油在线监控系统集成技术方案 （ 集成lwl-3 清洁度 和 4G 远程通讯）202401.pdf", size_mb: 12.2 }
  - { name: "LWL-8 在线 定制清洁度 六参数 技术资料202403.pdf", size_mb: 48.5 }
  - { name: "LWL-8 在线液压油清洁度检测仪技术方案 202403定制.pdf", size_mb: 1.9 }
  - { name: "LWL-8 在线液压油清洁度检测仪技术方案 202403定制1.pdf", size_mb: 1.6 }
  - { name: "LWL-8 标准版 在线液压油清洁度检测仪技术方案 202412.doc", size_mb: 182.5 }
---

# LWL-8 润滑油在线监控系统集成方案

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `LWL-8  润滑油在线监控系统集成技术方案 （ 集成lwl-3 清洁度 和 4G 远程通讯）202401.pdf`（12.2 MB，官网托管）
- `LWL-8 在线 定制清洁度 六参数 技术资料202403.pdf`（48.5 MB，官网托管）
- `LWL-8 在线液压油清洁度检测仪技术方案 202403定制.pdf`（1.9 MB，官网托管）
- `LWL-8 在线液压油清洁度检测仪技术方案 202403定制1.pdf`（1.6 MB，官网托管）
- `LWL-8 标准版 在线液压油清洁度检测仪技术方案 202412.doc`（182.5 MB，官网托管）

## 机器提取文本

### 来源文件：LWL-8  润滑油在线监控系统集成技术方案 （ 集成lwl-3 清洁度 和 4G 远程通讯）202401.pdf

```text
LWL-8 
      4G 

              
                     2024 1
                                          
   

      4G 

  
1 
2  4G 

       APP 
       
4. 
5. 
6. 
7. 
8.  U 
9. rs485
10.  2  

                                                                                  3
                                          

lwl-3  ,
LW147 

-20-60
  AC 220V�10%50/60Hz

                                                                                 4
                                           



      
      .



  1.  30  1 

2 

3 

4. 







     

      PPM+ 
     

     5
      

 

  1.
      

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

           

         

           
                 
    
                    
           

               

      6
   

2

 
 
 
  100  400 
 
  ISO4406NAS1638SAE4059GJB420AGJB420BOCT17216GB/T14039 

    
  GB/T21540ISO4402ISO11171GB/T18854 
 
 RS485  modbus PLC 

    
 
 
 
 
  4G 

   7
  

 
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
                                         

2, 4G 

      

        LW147-CPU  PLC 24K 
  10K  24VDC 4DI/4DO 1  RS485 
   1  4G  

2 

12  RJ45LAN 10M/100Mbps
218V~28V  UPS 

31  485 
4 ID 
5
IP  192.168.1.253
 4G
 IP 
39.108.60.37 128word
V 0

5S
3 
3.1 

                                         
            POWER
               NET           POWER       
               DAT   RUN
               DI.0                       RST 
              DI.1           RST         
              DI.2   STOP
              DI.3
                     RST   RUN/STOP    PLC /
                     DO.0  NET        1)(200ms High/1800ms Low)
                     DO.1             2)(1800ms High/200ms Low) 3)
                     DO.2  DAT
                     DO.3  DI.0~DI.3   (125ms High/125ms Low)
                                       4)
                                       
                                       1 

                                       2 
                                       

                           DO.0~DO.3 

                                      L    24V 

                                      B     L+

LAN1 LAN2                             A    
                                            

.LW147-CPU 

        LW147-CPU  IP  192.168.1.253
    192.168.1.253:2250,

        "" LW147-CPU  IP "
   "  LW147-CPU " IP"LW147-
   CPU   DHCP IP  LW147-CPU,
   LW147-CPU "  ip", LW147-CPU 
    IP MAC 

        "" LW147-CPU 
    IPLW147-CPU V  128 
    

        "" LW147-CPU  S7-
   TCP  MODBUS TCP  LW147-CPU 
    MODBUS RTU 

 

        lw147-CPU  
  4G lw147-CPU  CPU   128
  IDS188 

 LW147-CPU 
 LW147-CPU LW147-CPU  IP ----
192.168.1.253 192.168.1.253:2250 LW147-CPU 
 



       LW147-CPU 4G internet 

   LW147-CPU 

  5.2 

         LW147-CPU 4G 
     4GLW147-CPU 
   "" ----
   WellView Scada  WellView Mobile.apk WellView Scada 
   WellView Mobile.apk   WellView Scada
   
  


   

 
  


  







ShangHai LUWATECH Industrial CO.,LTD
 333  5 
Shanghai Pudong NewArea kangQiao east road 333
TELFAX:021-58073569 TEL13917337146
E-mailmaorong.long@luowansy.com QQ:963916134
https://luwatech.1688.com
http://www.luwatech.com
```

### 来源文件：LWL-8 在线 定制清洁度 六参数 技术资料202403.pdf

```text
LWL-10 



                   

             
                                         
   

  LWL-5
   
  
  LWL-5
  
  
  
  
   220V  8 
  
1. 40 
 PPM 
2.  1-8 
3
4 

     
 

3. 
                                         

    

                             
       

 
    
      

       
      
    
    
    
      
       
    
   
    
    
     
      
    
    
    
       
     
     
       
   
    
    
       
      


ISO 111 711/ S04 402
 (Light Extinction)l�m 4�m(C)


                                                                                                    --

 

 A    a   E
 --EO

       EO= -(a/A)XE(V)
   dElOV,
   EO= -(a/A)XE (V)

      =-[TIX(d/2)2]/A X10 (V)
       d2/4A)X10 (V)
      = -7.854Xd2/A (V)



          t|                             

   14                                         

          |-                          
                                I
                                                     

                                                  
                                               |

                                      
LWL-5

1.
   
    
  
    
  1S04406NAS1638SAE4059GJB420AGJB420BOCT17216
GB/Tl4039 --
  GB/T215401S044021S011171GB/Tl8854

    
 � RS232RS485mod busPLC

  
  
  
  
  
  
  4G
  110030 
  RS485
 2 
 
 20- SOOmL/min
: 350cSt
0.1- 3 Mpa40Mpa)
1-500� m
 RS485
 1000
1�m4�m (c)
10000ml
l-999ml
0.5
IP56
124
0  80�C
 20- 60�(

 AC 220V 10%  50/60HzDC12 -40V

 1.1 kg

 115 x 85 x60mm
     

      1. LWTX-4501  

       
       LWTX-4501 

      LWTX-4501  40um  150um  
     10 MPS2008  
    
    MPS2008  
    
2 
   LWTX-4501 

 
 
 

   LWTX-4501  40um Fe 150um NFe

               Fe           NFe 
40m &150m      40 ~ 99m    150 ~ 199m
/              100 ~ 199m  200 ~ 299m
               200 ~ 299m  300 ~ 399m
               300 ~ 399m  400 ~ 499m
                400m       500m




2.5kV  RS485 


    

    

       DR-600 
 
 

       DR-600 
  
 
 
 
 

        DR-600 
  
  
    

 

 --
     

 �5kg.m-3

  1~400cP 5%

  0100
 

 

 
 
 
 
 
 


     (ppm)(kg.m-3)(cP)()

               0-30000ppm()

               600 kg.m-3...1250 kg.m-3 *
@25
               1cP...400cP(500cSt)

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

     G 1-1/2"

     550g

     IP65
     FKM 
     2  M12 8 
     <0.3 /


8   +24V DC
5   GND
1   RS485+/A
3   RS485-/B

mm
          

     

  
  
 
 
 100    
   
   
   
 
   
   

1. 2.



          


 

                                      



    1224  




    "GBW120017ACFTD 
GBWE)120083 MTD 

                                                       
                                       



      
  3
  
  


      12  24




       

 


       24   
 3  10  
 

        
 


      

  



                                          


ShangHai LUWATECH Industrial Co.,Ltd
33352
TEL13917337146 021-58073569
E-mailmaorong.long@luowansy.com
https://luwatech.1688.com
http://www.luwatech.com.cn
```

### 来源文件：LWL-8 在线液压油清洁度检测仪技术方案 202403定制.pdf

```text
LWL-8

         
            2023. 0221

                     
                               2024.03
                                       

 

    










 RS485 

-20-60
  AC 220V�10%50/60Hz  DC12-40V
5.5kg
320x290x130mm
  



  3
                                    

  


.

 

1.LWL-5 
         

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

               

           
                 
    
                    
           

               

      4
                         

 

 
 
 
  
 
  ISO4406NAS1638SAE4095GJB420AGJB420BOCT17216
GB/T14039 
  GB/T21540ISO4402GB/T18854 

 
 RS232  RS485 
 

 
   PPM 
 
 .

                                                               5
               

:

  

 20-150mL/min

 320cSt

 0.1-0.5Mpa 40Mpa

 1-500m

 USB RS485 

  1000 

   1m  4mc)

 10000 /ml

 1-999ml

 �0.5 

 IP56

 1 -24 

 0-80

 -20-60

   AC 220V�10%50/60Hz  DC12-40V

               6
  





  7
  



   

   

     DR-600 



     DR-600 
 





      DR-600 
 
 

  8
                                      

    

 

 --
     

 �5kg.m-3

  1~400cP 5%

  0100
 

 

 
 
 
 
 
 

                                                                  9
                      

     (ppm)(kg.m-3)(cP)()

               0-30000ppm()

               600 kg.m-3...1250 kg.m-3 *
@25
               1cP...400cP(500cSt)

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

     G 1-1/2"

     550g

     IP65
     FKM 

     2  M12 8 

     <0.3 /

                                    10
 

 
   
   ShangHai LUWATECH Industrial CO.,LTD
    333  5  2 
    13917337146
   021-58073569
   maorong.long@luowansy.com
   www.luwatech.com.cn
   http://luowansy.1688.com
   https://luowansy.taobao.com
```

### 来源文件：LWL-8 在线液压油清洁度检测仪技术方案 202403定制1.pdf

```text
LWL-8

         
            2023. 0221

                     
                               2024.03
   

 





1
2PPM









 RS485 

-20-60
  AC 220V�10%50/60Hz  DC12-40V
5.5kg
320x290x130mm
                                    

  


.

 

1.
         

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

               

           
                 
    
                    
           

               

      4
                         

 

 
 
 
  
 
  ISO4406NAS1638SAE4095GJB420AGJB420BOCT17216
GB/T14039 
  GB/T21540ISO4402GB/T18854 

 
 RS232  RS485 
 

 
   PPM 
 
 .

                                                               5
               

:

  

 20-150mL/min

 320cSt

 0.1-0.5Mpa 40Mpa

 1-500m

 USB RS485 

  1000 

   1m  4mc)

 10000 /ml

 1-999ml

 �0.5 

 IP56

 1 -24 

 0-80

 -20-60

   AC 220V�10%50/60Hz  DC12-40V

               6
  





  7
  



   

   

     DR-600 



     DR-600 
 





      DR-600 
 
 

  8
                                      

    

 

 --
     

 �5kg.m-3

  1~400cP 5%

  0100
 

 

 
 
 
 
 
 

                                                                  9
                      

     (ppm)(kg.m-3)(cP)()

               0-30000ppm()

               600 kg.m-3...1250 kg.m-3 *
@25
               1cP...400cP(500cSt)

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

     G 1-1/2"

     550g

     IP65
     FKM 

     2  M12 8 

     <0.3 /

                                    10
 

 
   
   ShangHai LUWATECH Industrial CO.,LTD
    333  5  2 
    13917337146
   021-58073569
   maorong.long@luowansy.com
   www.luwatech.com.cn
   http://luowansy.1688.com
   https://luowansy.taobao.com
```

### 来源文件：LWL-8 标准版 在线液压油清洁度检测仪技术方案 202412.doc

```text
﻿


在线润滑油检测仪
清洁度、精密计量泵、打印机
LWL-8


上海罗湾实业有限公司
2024.12

-	概述
在线润滑油清洁度检测仪是基于在线颗粒计数器、精密计量泵和打印机组合而成，可以实现油品的清洁度等级的检测。

二：实现的下面的功能：                               
1．油品的清洁度等级检测，显示油的清洁度等级和颗粒数量。

主要部件：

在线颗粒计数器
精密计量泵，自主吸油检测
嵌入式微型打印机，实时打印检测报告
带清洁度等级设置和声光报警功能
铝合金包装箱
串口屏显示器
带USB数据存储功能
带 RS485 通讯接口具有防水防潮功能 
工作温度：-20-60℃
供 电： AC 220V±10%、50/60Hz 或 DC12-40V
重量：5.5kg
尺寸：320x290x130mm



二 应用范围和场景：
适用于发动机油、齿轮油、变压器油（即绝缘油）液压油、润滑油、合成油等油液， 可广泛应用于航空航天石油化工、交通港口、钢铁冶金、汽车制造.滤油设备等领域 



三、 各系统技术分析
1. 在线颗粒计数器
检测原理
颗粒 计数器采用 I SO 111 71 I/ SO4 402 规定的遮光法原理进行油液污染度检测。遮 光
法（ L i gh t Extinction）又可称为消光法或光阻法，最小检测粒径可为 1μm 或 4μm（C）。遮光法具有检测 速度快，抗干扰性强，精度高，重复性好等优点。
　　遮光法的原理如下图所示，激光光源透过透镜产生一组平行光束，平行光束垂直穿过截面积为 A 的样品流 通室，照射到光电接收器上，当液流中没有颗粒时，电路输出为 E 的电压，当液流中有一个投影面积为 a 的颗粒 通过样品流通室时，阻挡了平行光束，使透射光衰减，此时在电路上输出一个幅度为 E0 的负脉冲：
E0= -(a/A)×E (V)
若颗粒为球形，或以等效直径 d 描述该颗粒，且 E 等于 10V， 则 E0= -(a/A)×E (V)
= -[π×(d/2)2]/A×10 (V)
= -(πd2/4A)×10 (V)
= -7.854×d2/A (V)
即颗粒的投影面积和脉冲电压幅值呈线性关系。







性能特点

 采用光阻（遮光）法原理，使用高精度激光传感器，体积小、精度高、性能稳定
 适用于现场的在线检测，可实时监测用油系统中的颗粒污染度
 内置数据分析系统，能显示各通道粒径的真实数据并自动判定样品等级
 可选配减压装置用于在线高压测量 具有体积冲洗和冲洗模式方便用户对设备的使用和仪器 清洗和保养维护
 内置 ISO4406、NAS1638、SAE4095、GJB420A、GJB420B、ГOCT17216、
GB/T14039 等颗粒污染度等级标准
 内置校准功能，可按 GB/T21540、ISO4402、GB/T18854 等标准进行校准，可以自己校准仪器。
 可设定任意报警级别，实现污染度或洁净度检测灯光报警，
 RS232 或RS485 接口，可连接电脑或其它设备进行数据监控、处理
 可以选配增加４Ｇ远程通讯模组，可以实现在线网页和手机软件远程监控，可以看历史数据和历史曲线。
 超大存储，可选择存储在仪器内部或外部存储设备中
 可以选配 油中微量水分传感器，检测水分含量饱和度和 PPM 值。
 可以通过和选配出具国防工业颗粒度检测一级站的检定证书和校检证书。
 坚固外型结构，适合复杂工作环境.
 
技术指标:
 光 源：半导体激光器
 流速范围：20-150mL/min
 检测样品黏度：≤320cSt
 在线检测压力：0.1-0.5Mpa（选配减压装置最高压力可达 40Mpa）
 粒径范围：1-500μm（选用不同型号传感器）
 接口：USB 接口、RS485 接口
 数据存储：提供 1000 组数据存储空间，并支持优盘存储
 灵 敏 度：1μm 或 4μm（c)
 极限重合误差：10000 粒/ml
 计数体积：1-999ml
 计数准确性：±0.5 个污染度等级
 防护等级：IP56
 测试时间间隔：1 秒-24 小时
 检测样品温度：0-80℃
 工作温度：-20-60℃
 供 电： AC 220V±10%、50/60Hz 或 DC12-40V
 
 
 
 
 
 
 
 

产品照片 仅供参考：










四、	联系方式
上海罗湾实业有限公司
ShangHai LUWATECH Industrial CO.,LTD
地址：上海市浦东新区康桥东路 333 号 5 栋南门 2 楼联系人：龙茂荣 手机微信：13917337146
电话：021-58073569
企业邮箱：maorong.long@luowansy.com 企业官网：www.luwatech.com.cn
阿里店铺：http://luowansy.1688.com
淘宝店铺：https://luowansy.taobao.com 专业油品检测仪器供应商

诚 信 品质	专注	创新
```
