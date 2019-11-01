[[images/DSP-modules/x32_switch.png]]
### Description
Logic SWITCH.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in0**|Rx|32 bit| |
|**in1**|Rx|32 bit| |
|**sel**|Rx|1 bit| |
|**out**|Tx|32 bit|out=out0 IF sel==0 <br>out=out1 IF sel==1 |
### Pipeline latency (clk @ 125 MHz)
1 clk cycle.
### VHDL
[x32_switch.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_switch.vhd)