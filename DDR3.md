### 1.Basic knowledge

**Data width**

-  FPGA与Memory Controller之间的User Interface接口数据位宽为512bit，时钟频率为200M，只在上升沿传输数据；Memory Controller与DDR3 SDRAM之间数据位宽是64bit，在上升沿和下降沿均完成一次数据传输，时钟频率为800M。
即512 * 200M = 64 * 2 * 800M

- 512bit是一次写入的带宽，地址每次要加8。

### 2.Write and Read sequential

- [写时序](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P1.jpg)

- [读时序](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P2.jpg)

### 3.How to complete a reading and writing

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

### 4.Problem

1. [IP timing constraints error](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P3.png)
2. [Debug problem](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P4.png)

### 5.init-calib-complete问题

- 刚开始生成IP核时，只是对引脚做了一些约束，没有对时序，布局布线做约束。导致生成的IP核初始化引脚一直拉不高。后来把xilinx mig提供的xdc文件导入生成的IP核中，通过了综合，实现以及比特流生成。初始化引脚也拉高了，IP核能够正常工作。不过现在依旧有一些疑惑，写的时序还有一些问题，每次要读写的时候app_rdy引脚提前就拉低，然后拉高，错过了时序，导致数据没办法读写。下一步是想办法修改状态机控制，使得整个控制过程满足时序要求，能够满足时序要求，能够正常读写。

- [sequence chart](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P5.png) 

### 6.Signal app-rdy have problem

- 当我单独只给使能app-en信号时，通过DDR3 IP核中的Memory Control输出的app-rdy信号会一直跳，具体表现为拉高一段时间后app-rdy会突然拉低两次，然后又恢复高电平。以下是具体的ILA采集到的时序图
。

-  [sequence chart](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/DDR3_P6.png)

### 7.example simulation
- 一、搭建仿真平台：
- 1.利用vivado平台生成DDR3的IP核。
- 2.添加顶层文件(example-top文件)，以及traffic_gen文件（进行流量测试，对DDR3进行读写操作）。
- 3.在仿真目录sim下添加仿真文件(sim-tb-top文件)、DDR3仿真模型(ddr3-model.sv)以及仿真参数文件（ddr3-model-parameters.vh）
- 4.检查仿真文件的参数配置。由于各模块参数是可以传递的，在实例化时，修改sim-tb-top文件的参数可以将修改的参数应用于底层文件中。

- 二、控制原理：
- 通过分析代码和观察时序，可以看到DDR3器件的的控制主要由{cs-n，ras-n，cas-n，we-n}的组合来实现。
- 通过不同组合，会产生下面几种控制命令：
- LOAD-MODE = 4'b0000（加载模式）
- REFRESH = 4'b0001（刷新） （分为自刷新和自动刷新）
- PRECHARGE = 4'b0010 (预充电)
- ACTIVATE = 4'b0011（激活命令）
- WRITE = 4'b0100（写命令）
- READ = 4'b0101（读命令）
- ZQ = 4'b0110（校准命令）
- NOP = 4'b0111（空命令）
- PWR-DOWN = 4'b1000(掉电命令)
- SELF-REF = 4'b1001（自刷新）

- 三、时序分析：
- 仿真运行55292.5ns时，仿真初始化完成，接下来，我们可以根据上面的控制命令，由traffic_gen.v文件对DDR3进行相应的读写操作。
- 简要的时序分析：
- 1.[写时序](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/写时序（一个时钟周期写入64bit数据，地址加8）.png)：当控制命令为WRITE(即0100时)，会对DDR3进行写操作，一次命令会读写一次数据（64bit），可以连续读写，下一次操作时，地址加八。
- 2.实际读写中，要不断进行预充电，激活命令。[预充电后，大概延迟三个半时钟周期，进行激活操作](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/预充电后要进行激活操作，大概延迟三个半时钟周期.png)，[激活后，延迟三个时钟周期，可以激活写命令](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/激活后延迟大概三个时钟周期，可以激活写命令，写数据.png)。
- 3.[连续读操作](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/连续读操作时序.jpg)：连续八次读操作之后，进行预充电，激活操作，继续重复读取数据。 

### 8.遇到的问题

- 1.重新生成ip核，不用原来的程序，对ip核例化，添加自己的测试代码，用向导添加ila后，约束通不过，取消掉ila后，编译正常，怀疑是添加ila的问题，后来发现是init-calib-complete信号的约束问题，修改约束后，时序通过。
- 2.测试app-rdy信号，不对ip核进行读写操作，仅对app-rdy信号进行测试，发现app-rdy信号有周期性的跳变，从ila获取的时序图，测出app-rdy信号的[周期正好是200ns](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/app_rdy%E5%91%A8%E6%9C%9F.png)。
- 3.有一个疑问，就是app-rdy信号有时候会有不正常的跳变，不清楚是什么[原因](https://github.com/wangdongCCNU/HPDAQ2/blob/master/DDR3_PICTURE/app_rdy.png)。