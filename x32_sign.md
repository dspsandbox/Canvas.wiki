[[images/DSP-modules/x32_sign.png]]
### Description
Logic SIGN. Returns the sign bit (two's complement representation).
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in**|Rx|32 bit| |
|**out**|Tx|1 bit|out=1 IF in<1 <br>out=0 OTHERWISE |
### Pipeline latency (clk @ 125 MHz)
0 clk cycles.
### VHDL
[x32_sign.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_sign.vhd)