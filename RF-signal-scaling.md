### Introduction
Amplification, attenuation and control of the RF offset are three of the most common RF scaling transformations. These are often achieved through [simple operation amplifier circuits](https://www.electronics-tutorials.ws/opamp/op-amp-building-blocks.html), where the particular amplification, attenuation or offset are typically defined by the resistors used in the design. 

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

### Requesting NET/VHDL and SYNTH/IMPL
Once the design is completed, we use the Python GUI (_SERVER _tag) in order to convert your design into a synthesizable VHDL and request its synthesis/implementation on a remote server. 

<img src="https://github.com/dspsandbox/canvas/wiki/images/RF-signal-scaling/gui1.PNG" width="600">

### Configuring the x1/x32 constants
We configure the x1 and x32 constants under the _FPGA_ tag. 

#### x1 const
<img src="https://github.com/dspsandbox/canvas/wiki/images/RF-signal-scaling/gui2.PNG" width="600">

#### x32 const
<img src="https://github.com/dspsandbox/canvas/wiki/images/RF-signal-scaling/gui3.PNG" width="600">

The output signals are (in units of V):
* _out1 = 0.1 + 0.314 * in1_
* _out2 = -0.1 - 3 * in2_

Note that for _out2_ we have used a combination of [mult[32]](https://github.com/dspsandbox/Canvas/wiki/x32_mult) and [shiftL[32]](https://github.com/dspsandbox/Canvas/wiki/x32_shiftL) to achieve a scaling factor greater than 1. 

### Final remark
The design is ready to go! It can be automatically deployed after boot by selecting the _Auto load after PS boot_ option within your Python GUI. This option is particularly suited for long-term implementation (bitstream and constants are automatically reloaded after a power failure). 