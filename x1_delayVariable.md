[[images/DSP-modules/x1_delayVariable.png]]
### Description
Variable DELAY.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in**|Rx|1 bit| |
|**delay**|Rx|32 bit| Min: 2 <br>Max: 256  |
|**out**|Tx|1 bit| |
### Pipeline latency (clk @ 125 MHz)
2-256 clk cycles.
### VHDL
[x1_delayVariable.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x1_delayVariable.vhd)