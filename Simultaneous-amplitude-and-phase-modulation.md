### Introduction
In this tutorial we present a simple DSPsandbox-Cavas project that performs RF scaling between the RF input and outputs of your Redpitaya board. The different scaling parameters are adjustable during operation through the Python GUI. 

**NOTE:** _This document assumes that the user has some prior experience in using DSPsandbox-Canvas. If this is not the case, please have a look at 
[My first DSP design](https://github.com/dspsandbox/Canvas/wiki/My-first-DSP-design)._
### Building the scaling design
A documentation of all the available DPS modules is available [here](https://github.com/dspsandbox/Canvas/wiki/DSP-modules). The modules used in this design are:
* [ADC[32]](https://github.com/dspsandbox/Canvas/wiki/x32_adc%28i%29)
* [DAC[32]](https://github.com/dspsandbox/Canvas/wiki/x32_dac%28i%29)
* [add[32]](https://github.com/dspsandbox/Canvas/wiki/x32_addNoOverflow)
* [mult[32]](https://github.com/dspsandbox/Canvas/wiki/x32_mult)
* [shiftL[32]](https://github.com/dspsandbox/Canvas/wiki/x32_shiftL)
* [const[1]](https://github.com/dspsandbox/Canvas/wiki/x1_const)
* [const[32]](https://github.com/dspsandbox/Canvas/wiki/x32_const)
 [[images/RF-signal-scaling/scaling.PNG]]