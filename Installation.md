### 1. Canvas
Download or clone the Canvas Github project under 
[here](https://github.com/dspsandbox/Canvas).
### 2. LTspice
Install the free circuit simulator: 
[https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html](LTspice installer)
Note that LTspice is only available for Windows and Mac OS, but you can run in under Linux by using [Wine](https://www.winehq.org/). 
### 3. Python
The Canvas GUI runs on Python 2 or Python 3 (recommended). It is advantageous to download Python through the Anaconda distribution as it already includes most of the side libraries this project is based on. You can download the installer under [Anaconda Distribution](https://www.anaconda.com/distribution/).
There are 3 required side libraries, which are not part of the Python Standard Lib, are: 
* **Numpy** (included in the Anaconda 2 and the Anaconda 3 distributions)
* **PyQt5** (included in the Anaconda 3 distribution)
* Paramiko (not included in the Anaconda distributions)

In order to install these libraries you can use _pip_ on the command line. In case you have installed an Anaconda Distribution, I recommend to Use the Anaconda Command Prompt. The corresponding pip commands are :
* _pip install numpy_.
* _pip install PyQt5_.
* _pip install paramiko_.


