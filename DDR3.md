###1.Basic knowledge

**Data width**

-  FPGA与Memory Controller之间的User Interface接口数据位宽为512bit，时钟频率为200M，只在上升沿传输数据；Memory Controller与DDR3 SDRAM之间数据位宽是64bit，在上升沿和下降沿均完成一次数据传输，时钟频率为800M。
即512 * 200M = 64 * 2 * 800M

- 512bit是一次写入的带宽，地址每次要加8。

###2.Write and Read sequential

- [写时序](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P1.jpg)

- [读时序](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P2.jpg)

###3.How to complete a reading and writing

1.	创建IP核，系统时钟给200M。
2.	将IP核中的veo文件例化在自己设计的top顶层文件中，将app-wdf-mask，app-ref-req，app-zq-req，app-zq-req这些我们不用的输出引脚赋值为0。
3.	设计一个状态机控制DDR3的读写操作。整个状态机分为四步：START，WRITE，READ，STOP。
4.	进入START状态：等初始化完成(即init-calib-complete为高电平)，大概1.5s，对ddr3写操作，在app-wdf-rdy为高，且app-rdy为低电平时，使能app-en，且app-cmd=0；进入WRITE状态。
5.	WRITE状态：判断：
A，若(app-rdy == 1) && (app-wdf-rdy == 1) ，则app-wdf-wren<=1， app-wdf-end <= 1 ，app-wdf-data=写数据，app-addr <=初始地址，进入READ状态。
B，若(app-rdy == 0) && (app-wdf-rdy == 1) ，则app-wdf-wren<=0， app-wdf-end  <= 0 ；等待app-rdy == 1（返回WRITE状态等待）。
C，若 (app-wdf-rdy == 0) ,返回START状态。
6.	READ状态：
判断：
若( app-rdy == 1)，app-en  <= 1 ; app-cmd<= 3'd1，app-rd-data-valid <= 1；app-addr <=上面写入的地址。观察app-rd-data上面的数据是不是写入的数据。进入STOP状态。
7.	STOP状态：进入START状态。

###4.Problem

1. [IP timing constraints error](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P3.png)
2. [Debug problem](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P4.png)

###5.init-calib-complete问题

- 刚开始生成IP核时，只是对引脚做了一些约束，没有对时序，布局布线做约束。导致生成的IP核初始化引脚一直拉不高。后来把xilinx mig提供的xdc文件导入生成的IP核中，通过了综合，实现以及比特流生成。初始化引脚也拉高了，IP核能够正常工作。不过现在依旧有一些疑惑，写的时序还有一些问题，每次要读写的时候app_rdy引脚提前就拉低，然后拉高，错过了时序，导致数据没办法读写。下一步是想办法修改状态机控制，使得整个控制过程满足时序要求，能够满足时序要求，能够正常读写。

- [sequence chart](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P5.png) 

###6.Signal app-rdy have problem

- 当我单独只给使能app-en信号时，通过DDR3 IP核中的Memory Control输出的app-rdy信号会一直跳，具体表现为拉高一段时间后app-rdy会突然拉低两次，然后又恢复高电平。以下是具体的ILA采集到的时序图
。

-  [sequence chart](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P6.png)
 