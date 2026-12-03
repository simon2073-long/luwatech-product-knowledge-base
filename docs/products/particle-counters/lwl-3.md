---
model: lwl-3
name_zh: LWL-3 在线颗粒计数器
name_en: TBD
category: 颗粒计数器
family: particle-counters
status: draft
published: 2026-12-03
updated: 2026-12-03
source_files:
  - { name: "LWL-3 在线颗粒计数器详细介绍-上海罗湾20230915.pdf", size_mb: 3.0 }
---

# LWL-3 在线颗粒计数器

> 本文为自动转档初稿（draft）。结构化参数表与中英文简介待人工/精修审核（阶段4）。

## 这是什么？

（待整理 — 从原始技术资料提炼的一句话定义）

## 技术参数

（待整理 — 从下方机器提取文本整理为规格表）

## 原始文档

- `LWL-3 在线颗粒计数器详细介绍-上海罗湾20230915.pdf`（3.0 MB，官网托管）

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
