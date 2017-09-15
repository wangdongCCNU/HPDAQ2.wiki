1. FPGA:XCKU040-2FFVA1156E
2. DDR4：Micron MT40A256M16HA-083E
3. 以太网：
  * 1G(接口：HFJ11-1G01E-L12RL RJ45   芯片：Marvell M88E1111-BAB1C000)
  * 10G以太网（SFC/SFC+）：（接口：Molex 74441-0010（2个）  屏蔽罩：Molex 74754-0220）开发板上面直接与FPGA的GTH引脚相连接。

得捷电子器件情况：
1. 屏蔽罩：Molex [74754-0220](https://www.digikey.com.cn/products/zh?WT.z_header=search_go&keywords=74754-0220)(有货，单价：70.75 RMB)
2. 接口：[Molex 74441-0010](https://www.digikey.com.cn/product-detail/zh/molex-llc/0744410010/WM1696CT-ND/1784917?keywords=74441-0010)（有货，单价：26.55 RMB）
3. [DDR4购买](https://www.arrow.com/zh-cn/products/search?q=ddr4&cat=Memory&filters=Manufacturer_name:Micron%20Technology;In+Stock:Yes;Supplier+Package:FBGA;)
4. [FPGA芯片](https://www.digikey.com.cn/products/zh/集成电路（IC）/嵌入式-FPGA（现场可编程门阵列）/696?pageNumber=1&sort=&sortDescending=&sortType=&qtyRequested=&k=xcku&c=696&keywords=&PV=7%7C4286982284%7C系列&stock=1&auto=false)
5. DDR4颗粒根据封装不同，有78和96引脚两种。
6. DDR4颗粒以及Ultrascale FPGA器件参数
![DDR4命名规则](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR4%E5%91%BD%E5%90%8D%E8%A7%84%E5%88%99.png)
**<p align="center">DDR4命名规则</p>**
![Ultrascale FPGA命名规则](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/Ultrascale命名规则.png)
**<p align="center">DDR4命名规则</p>**
![Ultrascale FPGA参数](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/Ultrascale系列FPGA参数.png)
**<p align="center">Ultrascale FPGA命名规则</p>**
![Ultrascale FPGA资源](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/Ultrascale系列FPGA资源.png)
**<p align="center">Ultrascale FPGA资源</p>**
![Ultrascale FPGA运行ddr4速率](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/Ultrascale系列运行ddr4速率.png)
**<p align="center">Ultrascale FPGA运行ddr4速率</p>**
![各型号DDR4运行速率](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/各型号DDR4运行速率.png)
**<p align="center">各型号DDR4运行速率</p>**
![ddr4_ip](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/ddr4_ip.png)
![ddr4_ip](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/ddr4_ip%20(2).png)
**<p align="center">ddr4_ip</p>**
![Ultrascale结构](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/Ultrascale结构.png)
**<p align="center">Ultrascale结构</p>**
## **bank65包含多功能配置引脚，bank0包含专业配置引脚。**
- CFG: Configuration block配置块
- SYSMON/CFG: Block shared between SYSMON and configuration系统监视器和配置共享块
- PCIe: Integrated block for PCIe   PCIe集成块
![XCKU025架构](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/XCKU025架构.png)
**<p align="center">XCKU025架构</p>**
![KCU105架构](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/KCU105架构.png)
**<p align="center">KCU105架构</p>**
### **器件选型：** FPGA采用xilinx的xcku025，DDR4采用Micron的MT40A256M16GE
- 256 Mb x 16 DDR4 SDRAM需要的IO：DDR4_DQ x 16 + DDR4_DQS x 4 + DDR4_DM x 2 + DDR4_A x 17 + DDR4_BA x 2 + DDR4_BG + DDR4_ACT_B + DDR4_TEN + DDR4_ALERT_B + DDR4_PAR + DDR4_ODT + DDR4_CS_B + DDR4_CKE + DDR4_RESET_B + DDR4_CK_T + DDR4_CK_C = 22 + 30
- DDR4可以复用的引脚为：DDR4_DQ x 16 + DDR4_DQS x 4 + DDR4_DM x 2 = 22
- 四片DDR4需要的引脚总数为：22 x 4 + 30 = 112（ultrascale每个bank52个IO，至少需要三个bank）
- XCKU025的GTH在224,225和226三个bank上，每个bank有四组GTH收发器，总共是12个GTH模块，每个GTH收发器的收和发都是差分传输，四个引脚。