
Rocket I/O硬核模块的体系结构 

# 1．Rocket IO架构 

Rocket IO模块，基本上分布于FPGA的上下两端，如下图所示。每通道可提供622Mbps~3.125Gbps的传输能力，且不需要在发送端配置串行数据速率，这是因为接收端的工作时钟是从接收数据中提取出来的。 

Rocket IO包括PMA（Physical Media Attachment，物理媒介适配层）和PCS（PhysicalCoding Sublayer，物理编码子层）两个子层，其内部结构如下图所示。其中PMA子层主要用于串行化和解串，PCS主要包括线路编码和CRC校验编码。 

Rocket I/O收发器的内部结构示意图 
PMA子层中集成了SERDES，发送和接收缓冲，时钟发生器及时钟恢复电路。SERDES是一个串并转换器，负责FPGA中本地的32位并行数据（也可以是16位或8位）与Rocket IO接口的串行数据之间的转换。采用串行数据收发，可以在高频条件下很好地避免数据间的串扰。时钟发生器及时钟恢复电路用于将时钟与数据绑定发送，以及将时钟从接收到的数据流中恢复出来，从而避免了在高速传输条件下时钟与数据分开传输所带来的时钟抖动等问题。 

PCS子层负责8B/10B编码解码和CRC校验，并集成了负责channel绑定和时钟修正的弹性缓冲。8B/10B编码可以避免数据流中出现连0连1的情况，便于时钟的恢复。channel绑定通过在发送数据流中加入P字符来将几个RocketIO通道绑定成一个一致的并行通道，从而来提高数据的吞吐率。最多支持24个通道的绑定。弹性缓冲可以解决恢复时钟与本地时钟的不一致问题，并进行数据率的匹配，从而使得channel绑定成为可能。对Rocket IO模块的配置，可以通过下面两种方式进行：静态特性可以通过HDL代码设置；动态特性可以通过Rocket IO的原语端口进行配置。 



# Rocket IO硬核模块说明
## （1）参考时钟：
引用自High-Speed Serial I/O Made Simple

> 在7系列FPGA GTX / GTH收发器提供不同的参考时钟输入选项。时钟选择和可用性是类似的Virtex-6 FPGA GTX / GTH收发器，但参考时钟选择架构支持的LC谐振（或QPLL）和环形振荡器（或CPLL）基于锁相环。
> 一个Quad,包含一组四个GTXE2_CHANNEL/GTHE2_CHANNEL primitives，一个GTXE2_COMMON/GTHE2_COMMON primitive，两个专用的外部参考时钟引脚对，和专用参考时钟routing。每个收发器中,GTXE2_CHANNEL/GTHE2_CHANNEL primitive必须被实例化。如果是QPLL需要的GTXE2_COMMON/GTHE2_COMMON 原始也必须被实例化。
> 在一般情况下，一个Quad（Q（N））的参考时钟也可以从下面的Quad（Q（n–1））通过GTNORTHREFCLK或从Quad 以上（q（n + 1））通过GTSOUTREFCLK。对于支持SSI技术的设备,参考时钟过GTNORTHREFCLK和GTSOUTREFCLK共享的端口被限制在自己的super logic region (SLR)
> 参考时钟的特点有:
> Clock routing for north and south bound clocks.
> Flexible clock inputs available for the QPLL or CPLL.
> Static or dynamic selection of the reference clock for the QPLL or CPLL.

对于一个Quad,每个Quad有两个外部差分参考时钟源,其中一个Quad的时钟结构如图.

[一个Quad结构](https://github.com/wangdongCCNU/HPDAQ2/blob/GTH_PICTURE/%E4%B8%80%E4%B8%AAQuad%E7%BB%93%E6%9E%84.png)

其中红色方框部分是两个差分参考时钟输入.外部参考时钟的输入需经过IBUFDS_GTE2 primitive之后才能使用.绿框部分是从上或者下面的Quad的参考时钟的到的.参考时钟源经过一个distribution之后,进入QPLL,CPLL.对于一个GTH Channel来说,可以选择QPLL(线速率更高)或者CPLL.二者的区别是支持的线速率不同.QPLL和CPLL的详细结构如图.QPLLREFCLKSEL port用于多个参考时钟源.通常是用一路参考时钟.CPLL类似.
外部参考时钟模型如图所示.每个Quad有两个差分参考时钟输入可以连接外部时钟源.可以选择输入到GTXE2_COMMON/GTHE2_COMMON或者GTXE2_CHANNEL/GTHE2_CHANNEL primitive.

参考时钟可以从(Q(n–1))下面的quad通过GTNORTHREFCLK得到，或者(Q(n+1))上面的quad通过GTSOUTHREFCLK得到。
## （2）时钟和数据恢复器（CDR）：
CDR电路位于接收端，它从GTH收发器输入数据流提取恢复时钟和数据。GTH收发器采用phase rotator CDR结构。外部数据进来之后经过均衡器，紧接着均衡器出来的数据就进入时钟数据恢复电路。
从DFE进来的数据分别被边缘采样器和数据采样器捕获，然后CDR状态机根据两者决定数据流的相位（检测该数据与PLL时钟的关系）并反馈控制相位内插器（PI phase interpolation），当数据采样器的位置位于眼图中央的时候边缘采样器锁定到数据流的传输域。其中CPLL或者QPLL为相位内插器提供基础时钟，使CDR状态机能很好进行相位控制。

[CDR Detail]( https://github.com/wangdongCCNU/HPDAQ2/blob/GTH_PICTURE/CDR%20Detail.png)

如果没有数据存在，时钟数据恢复器（CDR）电路会自动锁相到参考时钟上。如果有数据，则恢复电路会自动同步锁相到输入数据上。
时钟数据恢复电路中一个重要的部分就是锁相环。

锁相环最基础的结构是由鉴相器PD, 环路滤波器LF，压控振荡器VCO组成。

鉴相器：检测相位偏差的电路。对输入的两个信号做处理，输出信号包含二者相位差信息。

环路滤波器：低通滤波，得到关于输入两个信号的相位差信息的低频分量。

压控振荡器：振荡频率受控制电压控制。

工作原理是，鉴相器检测输入信号的相位差，包含相位差信息的信号通过滤波器滤波后成为压控振荡器的控制电压，控制振荡器的输出信号。再通过反馈通路把振荡器输出信号的频率相位反馈到鉴相器。

## （3）发送器：
### 1）FPGA发送接口：
FPGA TX接口是数据从FPGA传到GTH的接口。在TXUSRCLK2时钟的上升沿向TXDATA端口写入数据。端口的宽度可以配置为两个，四个，或八个字节宽。端口的实际宽度取决于tx_data_width和tx_int_datawidth属性和tx8b10ben端口设置。端口宽度可以是16，20，32，40，64和80位。并行时钟速率（txusrclk2）由TX线率，txdata端口的宽度，和是否启用了8B/10B编码确定。另一个并行时钟（txusrclk）必须由内部PCS提供。
 
 TXUSRCLK and TXUSRCLK2：
FPGA TX interface 有两个并行时钟：TXUSRCLK和TXUSRCLK2。TXUSRCLK是GTH中PCS逻辑的内部时钟TXUSRCLK （is the internal clock for the PCS logic in the GTX/GTH transceiver transmitter）.TXUSRCLK需要的速率取决于GTHE2_CHANNEL的datapath width和GTH发送器中发送端的line rate。TXUSRCLK rate=Line Rate/Datapath Width.
TXUSRCLK2是所有进入TX的信号的主同步时钟（main synchronization clock）。大多数信号进入发送端，在TXUSRCLK2的上升沿采样。TXUSRCLK2和TXUSRCLK有固定的关系，这个数值关系取决于TX_DATA_WIDTH 和TX_INT_DATAWIDTH的设置.

[TXUSRCLK2和TXUSRCLK的关系](https://github.com/wangdongCCNU/HPDAQ2/blob/GTH_PICTURE/TXUSRCLK2%E5%92%8CTXUSRCLK%E5%85%B3%E7%B3%BB.png)

TXUSRCLK和TXUSRCLK2必须是上升沿对齐的，偏差越小越好。因此，应该用低偏移时钟源low-skew clock resources（BUFGs和BUFRs）来驱动TXUSRCLK和TXUSRCLK2。
即使TXUSRCLK、TXUSRCLK2和GTX的参考时钟运行在不同的时钟频率，必须保证三者必须使用同源时钟。也就是说， TXUSRCLK和TXUSRCLK2必须是参考时钟的分频或者倍频。
### 2）8B/10B编码器：
8B/10B编码器是一个可选的硬件组件，意味着它可以被旁路掉。编码器在K-字符（单比特）后读入8个数据比特，由这9个比特数据生成10比特编码输出。当K-字符为高时，数据将被编码成8B/10B码中可用的12个K-字符组合中的1个；当K-字符为低时，8比特数据将被标准编码。 
进行8B/10B编码的目的是，通过将八位宽度数据转化为十位宽度数据来平衡数据流中0和1的个数，来做到直流平衡。平衡的过程是，避免超过5个连续的0或者1，就在连续的5个0或者1后面插入1或0，从而保证直流平衡。同时利用K码来帮助接收端复原数据。

通常采用先对低五位进行5B/10B编码，高三位进行3B/4B编码，最后再合在一起的编码方式。（为什么直接将8bit数据转换成10bit数据会占用影响数据传输速率？）

不均等性（disparity）表示‘1’和‘0’个数的差值。极性偏差（running disparity，RD）有RD+和RD-两种，两种情况是对立的。即同一组八位数据编码可以分别得到RD+和RD-两种编码结果。但存在有些情况RD+和RD-下的编码结果是相同的。
（当码字中1比0多，或者4bor6b编码首位为1(1,0个数相等)时，RD取正。当码字中0比1多，或者4bor6b编码首位为0(1,0个数相等)时，RD取负。其他情况为中性码，RD取前一码字的RD值。）
通常用Dx.y来表示8位数据，用Kx.y表示控制代码。其中x表示低五位的十进制表示，y表示高三位的十进制表示。如果用HGFEDCBA来表示八位二进制数，EDCBA是低5位，HGF是低3位。那么编码后的十位数据为 abcdeifghj。
编码器初始状态一般是RD-。如果当前为RD-，则编码器在RD-栏选择对应输出，同时检测是否是1，0平衡，如果是，则RD不改变，否则改变极性。这样交替使用RD+和RD-的对应值，使信号的直流分量尽量小。
8B/10B编码实现过程：首先判断是特殊字符还是数据，如果是特殊字符，根据RD正负可以确定取值；如果是数据，根据RD极性确定6bit的取值（这个是可以直接得到的），再根据6bit编码值确定4bit编码的取值（这个取值是与前六位相关的）。
### 3）不均匀性控制：
8B/10B编码器被连续的“-”不均匀初始化，统一控制当前状态为不均匀性运行状态。TXRUNDISP表明了不均匀性的状态。
### 4）发送FIFO：
发送FIFO的长度为4，可通过配置旁路掉。只要当信号TXUSRCLK锁频到参考时钟REFCLK上，就可以使用FIFO，允许1个时钟周期的相位差。

发送端FIFO 连接着两个clock domain XCLK和TXUSRCLK，发送端的PCS子层内部包含两个clock domain。为了传输数据 XCLK和TXUSRCLK的速率必须是匹配的，相位差也要消除。 

[TX Clock Domains](https://github.com/wangdongCCNU/HPDAQ2/blob/GTH_PICTURE/TX%20Clock%20Domains.png)

一个GTH收发器发送端包含一个TX BUFFER 和一个 TX phase alignment电路，用来解决XCLK和TXUSRCLK两个时钟域的相位差。TX phase alignment电路是用于当TX buffer被旁路的情况。所有发送的数据通路必须使用TX buffer或TX phase alignment电路。 
### 5）串行化输出接口：
由于Rocket IO将参考时钟完成20倍频作为自身的工作时钟，因此数据需要经过并串转换后，才能通过TXP和TXN这一对差分端口发送出去，其中时隙0发送第一个比特，时隙19发送最后一个比特。TXP和TXN的电气连接特性是配置可改变的，可通过发送端的控制输入信号TXPOLARITY来实现。如果PCB上连线接反的话，可通过对TXPOLARITY信号的编程来修正。
### 6）发送终端：
发送器提供了发送终端，有75欧姆和50欧姆两种可编程终端，无需额外的片外终端。默认值为50欧姆。
### 7）预加重：
预加重是一种非常普遍的均衡技术。在发送端，通过增加一串相同符号中首位符号的输出级，降低随后符号的输出级，来预先抬高输出信号频谱中的高频分量，补偿传输通道的低通滤波效应。这样，在接收端就可以得到相对均衡的眼图，使接收器能够准确地接收和恢复信号。这种技术对于高数据速率的设计而言，简单而有效。发送预加重技术主要是通过采用FIR多抽头的有限冲激响应均衡滤波器来实现的。输入到滤波器中的是当前、过去和将来要发送的数据位。滤波的系数取决于通道特性，最佳的滤波长度取决于影响当前正在发送数据的比特数量。在具体实现中，一般采用二抽头FIR，进行双电流控制。在电路转换时，为了克服传输通道的滤波效应，发送器分发额外的动态电流。在转换后，则提供一个更低的驱动电流。不同的通道损耗补偿需要不同程度的信号预加重；因此，在发送器设计中，预加重功能一般是编程可控的。为了和发送端预加重相匹配，则在接收端必须有去加重。
## （4）接收器
### 1）解串器：
Rocket I/O收发器核通过RXP和RXN这一对差分接口接收差分数据，并通过芯片内部的锁相环从中提取时钟，再按照此同步时钟来采样数据，无需片外PLL芯片。从数据中提取的同步时钟包括频率和相位信息，经过20分频后送到RXRECCLK。 
### 2）接收终端：
接收机提供了片上的接收终端，可配置为50欧姆或75欧姆，默认为50欧姆。
### 3）8B/10B解码器：
8B/10B解码器是和编码器配对出现的，如果发送端存在编码器，则接收端也必须具备该模块，不能旁路。 
## （5）环回器 
为了便于测试Rocket I/O，提供了两类可编程的环回器，它们无需在外部添加吉比特的数据端和测试终端。 一种方法是串行环回，将吉比特发送端的数据直接送到吉比特接收端，可以验证Rocket I/O模块发送端和接收端的完整性，该环回路径在发送端的输出端口上。 另一类是并行环回，用于检查整个传输电路的正确性。当使能并行环回时，串行环回的功能将失效。但是发送端的输出仍然保持有效，且可将数据通过链路发送出去，如果将TXINHIBIT拉高，则TXP将被强制为0直到TXINHIBIT重新拉低为止。
## （6）弹性传送缓冲器 
### 1）接收缓冲器：
接收缓冲器为深度64、位宽13比特的FIFO，写时钟为恢复时钟RXRECCLK，读时钟为RXUSRCLK，其作用有两个：一是用来调节读、写时钟的相位差和频率差；另一个是支持通路绑定，允许将接收流重组，以便被多个收发器读取。此外，接收缓冲器是一个弹性缓冲，其“弹性”特征指的是，可以修正其读取指针。
### 2）接收端时钟校正器：
在发送端，每隔一定的包长都会插入一些特定的修正字符，在接收端这些字符仅用来实现时钟校正，然后就会被丢掉。恢复时钟RXRECCLK的频率反映了到来数据的速率，时钟RXUSRCLK定义了FPGA接收数据的速率，在理想情况下，二者应当是同步的，即频率和相位都一致。但由于在实际中，它们来自不同的时钟源，属于异步时钟，再加上抖动，因此频率、相位上肯定存在一定的偏差，二者需要通过接收缓冲来调节。
### 3）通道绑定：
通道绑定是指将多个串行通道组合在一起构成一个并行通道，以此来提高收发的数据吞吐率。由于每个通道在收发器互连时钟再生和数据接收延迟上各不相同，会使接收到的数据产生“错位”的情况，因此要在发送端数据流中加入一个特殊的序列——通道绑定序列。每个绑定通道都设定通道绑定序列，在接收端指定一个通道为主通道，其余通道都依据主通道的CHBONDO有效指示进入绑定状态，进而锁定本通道在Elastic Buffer中接收到通道绑定序列的位置。
### 4）发送缓冲器：
发送缓冲器为深度4、位宽20比特的FIFO，写时钟为恢复时钟TXUSRCLK，读时钟为收发器的参考时钟，其作用是用来调整读、写时钟之间的相位差，完成发送端时钟校正。 
## （7）CRC校验模块：
Rocket I/O收发器支持固定的32比特CRC校验算法，其编码公式为： 

## （8）复位模块：
Rocket I/O模块的复位引脚分为发送复位和接收复位两部分。由于DCM在输出时钟锁定之前处于不稳定状态，不能用作内部逻辑电路时钟，所以要在DCM模块锁定后，再经过适当延迟才能将片内逻辑复位。 发送部分的复位主要包括TXPMARESET和TXPCSRESET，接收部分的复位主要包括RXPMARESET 和RXPCSRESET。TXPMARESET复位用于复位PMA和重新初始化PMA 功能。其引脚电平为高时，复位PLL控制逻辑和内部的PMA分频器，同时也使发送器PLL LOCK信号为低并且迫使TX PLL进行校验。TXPMARESET引脚的高电平至少要持续3个USRCLK时钟周期。当TXPCSRESET引脚电平为高时，TX PCS模块被复位。TX PCS模块包括：TX Fabric接口，8B/10B编码器，10GBASER编码器，TX缓冲器，64B/66B扰码器和10GBASER自适应同步器。TXPCSRESET复位与TXPMARESET 复位是相互独立，互不影响的。Rocket I/O模块要求复位输入至少保持两个USRCLK时钟周期，才能完成FIFO的初始化。 

## 参考文献：
1. [7 Series FPGAs GTX/GTH Transceivers User Guide](http://china.xilinx.com/support/documentation/user_guides/ug476_7Series_Transceivers.pdf)
2. [8B /10B编码器的设计及实现](http://xueshu.baidu.com/s?wd=paperuri%3A%28aec7b63b249e190f0bd74401bcd564cd%29&filter=sc_long_sign&tn=SE_xueshusource_2kduw22v&sc_vurl=http%3A%2F%2Fwww.cnki.com.cn%2FArticle%2FCJFDTotal-DATE200506005.htm&ie=utf-8&sc_us=6262757537465657437)