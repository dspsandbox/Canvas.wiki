### Introduction
In this example we present a DSPsandbox-Cavas project that performs simultaneous amplitude and phase modulation. 

**NOTE:** _This document assumes that the user has some prior experience in using DSPsandbox-Canvas. If this is not the case, please have a look at 
[My first DSP design](https://github.com/dspsandbox/Canvas/wiki/My-first-DSP-design)._
### Building the ampl & phase modulation design
A documentation of all the available DPS modules is available [here](https://github.com/dspsandbox/Canvas/wiki/DSP-modules). The modules used in this design are:
* [ADC[32]](https://github.com/dspsandbox/Canvas/wiki/x32_adc%28i%29)
* [DAC[32]](https://github.com/dspsandbox/Canvas/wiki/x32_dac%28i%29)
* [IN[1]](https://github.com/dspsandbox/Canvas/wiki/x1_in%28i%29)
* [DDS[32]](https://github.com/dspsandbox/Canvas/wiki/x32_DDS)
* [mult[32]](https://github.com/dspsandbox/Canvas/wiki/x32_mult)
* [const[32]](https://github.com/dspsandbox/Canvas/wiki/x32_const)

 [[images/Simultaneous-amplitude-and-phase-modulation/design.PNG]]

### Operation of the ampl & phase modulation design
* _ADC1_ provides the phase modulation (_ADC1=[-1V,+1V]_ ---> _phase=[-PI rad, +PI rad]_)
* _ADC2_ provides the ampolitude modulation (_ADC2=[-1V,+1V]_ ---> _ampl=[-1V, 1V]_)
* _IN0_ is an external (active high) phase reset for the DDS core. We additionally use it to clear the multipliers of the designs.
* _DAC1_/_DAC2_ are the modulated SIN/COS output waveforms. 
* The carrier frequency is adjusted through the 32 bit constant _pInc_. The relation between _pInc_ and the DDS frequency is explained in the [DDS[32] documentation](https://github.com/dspsandbox/Canvas/wiki/x32_DDS).

