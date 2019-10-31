[[images/DSP-modules/x1_in.png]]
### Description
Digital INPUT (see [[Pinout]]).
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**In(i)**|Tx|1 bit| Out(i)=1 IF LOGIC_HIGH <br> Out(i)=0 IF LOGIC_LOW|
### VHDL
Part of [DSP_core.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/DSP_core.vhd). Input is synchronized at [sync.vhd](https://github.com/dspsandbox/Canvas/blob/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/sync.vhd).