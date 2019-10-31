[[images/DSP-modules/x1_sampleHold.png]]
### Description
SAMPLE and HOLD. In sampling mode (_hold_ =0), the input port is continuously sampled and forwarded to the output port. In hold mode (_hold_ =1) the sampling stops and the output stays at the last sampled value.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**in**|Rx|1 bit| |
|**hold**|Rx|1 bit|SAMPLE IF hold==0 <br>HOLD IF hold==0 |
|**out**|Tx|1 bit|  |
### Pipeline latency (clk @ 125 MHz)
2-256 clk cycles.
### VHDL
[x1_delayVariable.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x1_delayVariable.vhd)