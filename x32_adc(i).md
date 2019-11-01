[[images/DSP-modules/x32_ADC.png]]
### Description
Analog-to-digital converter, ADC(i) (see [[Pinout]]). The 10/14 bit are converted into a two's complement representation and accommodated to the 10/14 most significant bits (MSB) of the output port.  
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**ADC(i)**|Tx|32 bit| |
### VHDL
Part of [DSP_module.vhd](https://github.com/dspsandbox/Canvas/blob/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/DSP_module.vhd). Conversion and bit accommodation are performed in [convertType_32_14.vhd](https://github.com/dspsandbox/Canvas/blob/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/convertType_32_14%20.vhd).