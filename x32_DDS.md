[[images/DSP-modules/x32_DDS.png]]
### Description
DIRECT DIGITAL SYNTHESIZER (DDS). Sine and Cosine generation with amplitude resolution of 16 bits, adjustable phase offset, phase increment and resync. The core accommodates the generated waves to the 16 most significant bits (MSB) of the output ports, which corresponds to a sine and cosine wave of amplitude=1V.

The phase (_p_) of the cosine and sine waves reads:  
_p=2\*PI\*(pOff+pInc\*i)/2^32_.............IF _resync_==0,  
_p=2\*PI\*(pOff)/2^32_............................IF _resync_==1,  
where _i_ is the number of clk cycles since the _resync_ port is 0. 

See [Xilinx DDS Compiler](https://www.xilinx.com/support/documentation/ip_documentation/dds_compiler/v6_0/pg141-dds-compiler.pdf) for further information on the backend.
### Ports
|Name|Direction|Width|Comment|
|---|---|---|---|
|**pInc**|Rx|32 bit|Phase increment|
|**pOff**|Rx|32 bit|Phase offset|
|**resync**|Rx|1 bit| RUNNING_PHASE IF resync==0  <br> RESET_PHASE IF resync==1 <br> |
|**cos**|Tx|32 bit| cos(p) |
|**sin**|Tx|32 bit| sin(p) |

### VHDL
[x32_DDS.vhd](https://github.com/dspsandbox/Canvas/tree/master/Zynq_7010/Zynq_PL/Canvas.srcs/sources_1/imports/Canvas/x32_DDS.vhd).
    
