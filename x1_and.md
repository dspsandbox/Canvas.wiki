[[images/DSP-modules/x1_and.png]]
### Description
AND gate.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in0**|Source|1 bit| |
|**in1**|Source|1 bit| |
|**out**|Sink|1 bit|out= in0 && in1|
### Pipeline latency (clk @ 125 MHz)
1 clk cycle.
### VHDL
[x1_and.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x1_and.vhd)
    