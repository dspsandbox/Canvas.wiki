[[images/DSP-modules/x32_delayVariable.png]]
### Description
Variable DELAY based on a 256 elements ring buffer. 

The delay module is active for _clr=0_. When _clr=1_, the input to the ring buffer and the output port are both set to 0. Note that 256 clk cycles with _clr=1_ are required to fully clear the ring buffer.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in**|Rx|32 bit| |
|**delay**|Rx|32 bit| Min: 2 <br>Max: 256  |
|**clr**|Tx|1 bit| |
|**out**|Tx|32 bit|out=RING_BUFFER_OUT IF clr==0 <br> out=0 IF clr==1 |
### Pipeline latency (clk @ 125 MHz)
2-256 clk cycles.
### VHDL
[x32_delayVariable.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_delayVariable.vhd)