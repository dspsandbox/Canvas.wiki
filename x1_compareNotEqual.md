[[images/DSP-modules/x1_compareNotEqual.png]]
### Description
Logic COMPARE NOT EQUAL gate.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in0**|Input|1 bit| |
|**in1**|Input|1 bit| |
|**out**|Output|1 bit|out=1 IF in0!=in1 <br> out=0 OTHERWISE|
### Pipeline latency (clk @ 125 MHz)
1 clk cycle.
### VHDL
[x1_compareNotEqual.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x1_compareNotEqual.vhd)