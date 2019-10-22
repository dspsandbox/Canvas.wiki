### 1. Canvas
Download or clone the Canvas Github project under 
[here](https://github.com/dspsandbox/Canvas).
### 2. LTspice
Install the free circuit simulator: 
[https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html](LTspice installer)
Note that LTspice is only available for Windows and Mac OS, but you can run in under Linux by using [Wine](https://www.winehq.org/). 
### 3. Python
The Canvas GUI runs on Python 2 or Python 3 (recommended). It is advantageous to download Python through the Anaconda distribution as it already includes most of the required side libraries. You can download the installer [here](https://www.anaconda.com/distribution/).

This project requires 3 side libraries, which are not part of the Python Standard Lib. In order to install them you can use _pip_ on the command line. In case you are running an Anaconda Distribution on Windows, please use the Anaconda Command Prompt for that. 

The required libraries and corresponding _pip_ commands are:  
* **Numpy** (included in the Anaconda 2 and the Anaconda 3 distributions): _pip install numpy_
* **PyQt5** (included only in the Anaconda 3 distribution); _pip install PyQt5_
* **Paramiko** (not included in any Anaconda distribution): _pip install paramiko_



