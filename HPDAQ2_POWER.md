## FPGA内部电源
|  电源信号  |     电流电压             |    器件         |
|------------|--------------------------|-----------------|
| VCCINT     | (VCCINT_FPGA 0.95V 40A)  | DC-DC:PTH12030L(最大26A输出) 转到0.95V |
| VCCINT_IO  | (VCCINT_FPGA)            | 接VCCINT        |
| VCCAUX     | (VCCAUX_FPGA 1.8V 5A)    | DC-DC:PTH08T220W(最大16A输出)转到3.3V或者5V | 
| VCCAUX_IO  | (VCCAUX_FPGA 1.8V 5A)    | 接VCCAUX        |
| VCCBRAM    | (VCCBRAM_FPGA 0.95V 5A)  | 接VCCINT        |
| MGTAVCC    | (MGTAVCC_FPGA 1V 5A)     | 由PTH08T220W降压得到         |
| MGTAVTT    | (MGTAVTT_FPGA 1.2V 5A)   | 由PTH08T220W降压得到         |
| MGTVCCAUX  | (MGTVCCAUX 1.8V 1A)      | 接VCCAUX        |
## FPGA各bank电源
|     bank     |     电流电压           |       用途           |
|--------------|------------------------|----------------------|
| bank0        |（VCC1V8_FPGA）         |主要是配置SPI和JTAG(需要3.3V电压) |
| bank44,45,46 |（VCC1V2_FPGA）         |主要控制DDR4                      |
| bank64,65,66 |（VCC1V8_FPGA）FMC      |拓展IO以及电源                    |
