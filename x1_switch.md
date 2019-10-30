[[images/DSP-modules/x1_switch.png]]
### Description
Logic SWITCH.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in0**|Input|1 bit| |
|**in1**|Input|1 bit| |
|**sel**|Input|1 bit| |
|**out**|Output|1 bit|out=out0 IF sel==0 <br>out=out1 OTHERWISE |
### Pipeline latency (clk @ 125 MHz)
1 clk cycle.
### VHDL
[x1_switch.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x1_switch.vhd)