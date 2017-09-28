## FPGA内部电源
|  电源信号  |     电流电压             |    器件         |
|------------|--------------------------|-----------------|
| VCCINT     | (VCCINT_FPGA 0.95V 40A)  | DC-DC:PTH12030L |
| VCCINT_IO  | (VCCINT_FPGA)            | 接VCCINT        |
| VCCAUX     | (VCCAUX_FPGA 1.8V 5A)    |                 | 
| VCCAUX_IO  | (VCCAUX_FPGA 1.8V 5A)    |                 |
| VCCBRAM    | (VCCBRAM_FPGA 0.95V 5A)  | 接VCCINT        |
| MGTAVCC    | (MGTAVCC_FPGA 1V 5A)     |                 |
| MGTAVTT    | (MGTAVTT_FPGA 1.2V 5A)   |                 |
| MGTVCCAUX  | (MGTVCCAUX 1.8V 1A)      |                 |
## FPGA各bank电源
1. bank0  （VCC1V8_FPGA）主要是配置SPI和JTAG
2. bank44,45,46 （VCC1V2_FPGA）主要控制DDR4
3. bank64,65,66 （VCC1V8_FPGA ?）FMC 
