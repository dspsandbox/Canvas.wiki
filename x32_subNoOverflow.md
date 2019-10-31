[[images/DSP-modules/x32_subNoOverflow.png]]
### Description
Overflow protected SUBTRACTION arithmetic with clear logic.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in0**|Rx|32 bit| |
|**in1**|Rx|32 bit| |
|**clr**|Rx|1 bit| |
|**out**|Tx|32 bit|out=in0-in1 IF clr=0 <br> out=0 IF clr=1|
### Pipeline latency (clk @ 125 MHz)
1 clk cycle.
### VHDL
[x32_subNoOverflow.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_subNoOverflow.vhd)