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
[Word 文档暂未自动提取，见后续转档]
```
