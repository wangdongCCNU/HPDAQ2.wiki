## About XDC Constraints

### 1. introduction
- 在xilinx的vivado平台上，约束文件保存在XDC文件中，而ISE文件的约束文件是UCF文件，二者差别很大，不能相互代替。XDC全称是xilinx design constraints。

- 二者之间的差别：
- 1. XDC 可以像 UCF 一样作为一个整体文件被工具读入，也可以在实现过程中被当作一个个单独的命令直接执行。这就决定了 XDC 也具有 Tcl
命令的特点，即后面输入的约束在有冲突的情况下会覆盖之前输入的约
束。另外，不同于 UCF 是全部读入再处理的方式，在 XDC 中，约束是读一条执行一条，所以先后顺序很重要，例如要设置 IO 约束之前，相对应的 clock 一定要先创建好。
- 2. UCF 是完全以 FPGA 的视角看问题，所以缺省认为所有的时钟之间除非预先声明是同步的，否则就视作异步而不做跨时钟域时序分析； XDC
则恰恰相反，所有的时钟缺省视作全同步，在没有时序例外的情况下，工具会主动分析每一条跨时钟域的路径。

### 2. XDC Constraints
- XDC约束分为两类，一种是时序约束，另一种是物理约束。
### 3. Timing Constraints

- 时序约束分为三类，他们是时钟约束，I/O延迟约束以及时序例外约束。
- 1. 时钟约束包含基本时钟约束，虚拟时钟约束，生成时钟约束和时钟组约束。基本时钟约束通过create-clock来定义，虚拟时钟也是通过create-clock定义，但是它没有物理连接设计中任何网表元器件。生成时钟用create-generated-clock定义，它是基本时钟或者其他生成时钟生成的，时钟组约束通过set-clock-group来定义，vivado集成开发环境总是会计算设计中所有的时钟之间路径，通过set-clock-group来忽略不同时钟之间的始祖路径。
- 2. XDC中可以用于I/O约束的命令包括 输入延迟/输出延迟（set-input-delay /set-output-delay） 和 set-max-delay / set-min-delay 。其中，只有那些从FPGA 管脚进入和/或输出都不经过任何时序元件的纯组合逻辑路径可以用set-max-delay / set-min-delay 来约束，其余 I/O 时序路径都必须由set-input_delay / set-output-delay 来约束。如果对 FPGA 的 I/O 不加任何约束，Vivado 会缺省认为时序要求为无穷大，不仅综合和实现时不会考虑I/O 时序，而且在时序分析时也不会报出这些未约束的路径。 
- 3. 时序例外约束：多周期路径（set-multicycle-path）指明将数据从路径开始传播到路径结束时，所需要的时钟周期数。假路径（set-false-path）指明设计中不进行分析的路径。最大/最小延迟（set-max-deelay/set-min-delay）设置最小和最大路径延迟值，该值覆盖默认的
建立和保持约束。case分析（set-case-analysis）使用逻辑常数或者在端口/引脚上的逻辑跳变执行时序分析，以限制通过设计的信号传播。

### 4. PHY Constraints
- 物理约束主要包括I/O约束（位置和I/O标准），网表约束（用于设置网表对象，如端口、引脚、网络或者单元），布局约束(用于控制布局单元在FPGA器件内部的位置)，布线约束（应用于网络对象，用于控制他们的布线资源）以及配置约束（属于全局约束，用于当前设计的比特流生成）。

### 5.  Reference Documentation
- 《Xilinx FPGA权威设计指南--vivado2014集成开发环境》[何斌]
- [《vivado使用误区与进阶》[Ally Zhou]](http://wenku.baidu.com/link?url=X-ITA69IapItf7een3S6vf0MiPGlQzcz-ubrY9OHEitoHSWw7u2h4fRb-Oq5gJ4mlYNvr3eP23fJbrxMM6HjWHeYef2jtvhckvLgL7zZl-3)