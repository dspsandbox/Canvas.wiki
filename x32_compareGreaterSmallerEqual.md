[[images/DSP-modules/x32_compareSmallerEqual.png]]
### Description
Logic COMPARE SMALLER EQUAL gate.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in0**|Rx|32 bit| |
|**in1**|Rx|32 bit| |
|**out**|Tx|1 bit|out=1 IF in0<=in1 <br> out=0 OTHERWISE|
### Pipeline latency (clk @ 125 MHz)
1 clk cycle.
### VHDL
[x32_compareSmallerEqual.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_compareSmallerEqual.vhd)