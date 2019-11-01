[[images/DSP-modules/x32_delayVariable.png]]
### Description
Variable DELAY.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in**|Rx|32 bit| |
|**delay**|Rx|32 bit| Min: 2 <br>Max: 256  |
|**clr**|Tx|1 bit| |
|**out**|Tx|32 bit| |
### Pipeline latency (clk @ 125 MHz)
2-256 clk cycles.
### VHDL
[x32_delayVariable.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_delayVariable.vhd)