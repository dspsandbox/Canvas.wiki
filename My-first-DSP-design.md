Let's get started with a simple DSP design, which blinks the 8 LEDs of your the Redpitaya. 
 
[[images/My-first-DSP-design/redpitaya.gif]]

> This tutorial assumes that you have installed, registered and configured the DSPsandbox-Canvas environment (see [First steps...](https://github.com/dspsandbox/Canvas/wiki)).  

### Start the Python GUI  
* Open the terminal / command line tool (if you have installed Anaconda on Windows, please use the Anaconda Navigator).
* Navigate to the directory _Canvas/Python_GUI_.
* Run _python main.py_ on the command line.

### Create a new project  
* Choose the option _New_.

[[images/My-first-DSP-design/newProject.png]]

* Select the location and name of the design. Canvas automatically generates a containing directory. Note that the project name should include _.prj_ termination, i.e. _projectName.prj_. If this is not the case, the _.prj_ 
 termination will be added automatically. 

[[images/My-first-DSP-design/projectName.png]]

### Enter server and FPGA settings
The _SERVER_ and _FPGA_ tags are used to switch between both GUI functionalities. Please check [[Configure Python GUI]] for their settings. There, you also find instructions on how to define your default settings. 

* Under _SERVER_ you can set the server (IP and Port) and workspace (Id and Key) configurations. 

[[images/My-first-DSP-design/settingsServer.png]] 

* Similarly, under _FPGA_ you can set the device IP, Port and SSH credentials, i.e. User (U) and Password (P).

[[images/My-first-DSP-design/settingsFPGA.png ]]

* Alternatively, **load directly the default settings** by using _Settings-> Load default_ in the Navigation menu.

### Verify connectivity and credentials

* Under _SERVER_ press the button _Verify_. If the provided settings are correct, the following message should appear:

[[images/My-first-DSP-design/verifyServer.png ]] 

* Under _FPGA_ press the button _Verify_. If the provided settings are correct, the following message should appear:

[[images/My-first-DSP-design/verifyFPGA.png ]] 

### Open  _mainCircuit.asc_
* Open the project directory by clicking _Project->Inspect Project Directory_ in the Navigation menu.
* Open the directory _Input_. 
* Open _mainCircuit.asc_ with LTspice. You will see a blank schematic:

[[images/My-first-DSP-design/emptyLTspice.png ]] 

### Edit _mainCircuit.asc_
These are the most used LTspice shortcuts when drawing a Canvas DSP design:

|Action|Key|
|---|---|
|New component|_F2_|
|Draw wire|_F3_|
|Delete|_F5_|
|Duplicate|_F6_|
|Move|_F7_|
|Drag|_F8_|
|Exit selection|_Esc_|

The first element we need is a counter. This is achieved as follows: 

* Add new component (_F2_): select _Canvas/x32/Arithmetic/x32_add_ and press _OK_. 
* Add new component (_F2_): select _Canvas/x32/Constant/x32_const_ and press _OK_. 
* Add new component (_F2_): select _Canvas/x1/Constant/x1_const_ and press _OK_. 
* Move (_F7_) and wire (_F3_) them together as shown bellow:

[[images/My-first-DSP-design/counterLTspice.png ]] 
* (Optional). Have a look at the documentation of the instantiated [[DSP modules]].
* (Optional). Assign an instance name to the _x32_const_ and _x1_const_ blocks. In the figure bellow we show how we set the instance name of the 32 bit constant to _increment_. Select the instance name to be visible. **IMPORTANT: Do ONLY change the InstName attribute**.

[[images/My-first-DSP-design/setConstNameLTspice.png ]] 

* (Optional). Move (_F7_) the instance name to a convenient location. You can change the fontsize, justification... by right clicking on the instance name. 

[[images/My-first-DSP-design/setNamesLTspice.png ]] 
 
We now add the logic that returns the sign of the counter, a not gate and the LEDs:
* Add new component (_F2_): select _Canvas/x32/Logic/x32_sign_ and press _OK_. 
* Add new component (_F2_): select _Canvas/x32/Logic/x1_not_ and press _OK_.
* Add new component (_F2_): select _Canvas/x32/Port/x1_led\<i\>_ where \<i\>=0-7 and press _OK_.
* Move (_F7_) and wire (_F3_) them together as shown bellow:

[[images/My-first-DSP-design/fullSchematicLTspice.png ]] 

### Server requests
* Under _SERVER_ verify that _Request NET/VHDL_ and _Request SYNTH/IMPL_ are checked.
* Click _RUN SELECTED_.

Since this design is already saved in the Canvas database, the whole procedure should not exceed 5s. After successful completion the following Log message appears:
 
[[images/My-first-DSP-design/runServer.png ]] 

* (Optional). Inspect the project directory by clicking _Project->Inspect Project Directory_ in the Navigation menu. You will see that besides the _Input_ directory you have:
    - NET_input: contains the .net file corresponding to your input design. 
    - NET_parsed: contains the parsed .net file, a sorted version of the previous .net file with unique instance names. The renamed instances are listed in _connectionTable.txt_.
    - VHDL: contains the automatically generated VHDL DSP module.
    - Zynq_PS: contains the log files of synthesis and implementation as well as the generated bitstream.

[[images/My-first-DSP-design/projectOutput.png ]] 

### FPGA requests
Under _FPGA_:

* Set the x1 constants you instantiate in your design. In this case we leave the constant named _clear_ equal to 0. 

[[images/My-first-DSP-design/setX1Const.png ]] 


* Set the x32 constants. In this case we set _increment_ such that the 32 bit counter overflows after 1s. Since the internal clock operates at 125 MHz, we set increment to _2^32/125000000_.

[[images/My-first-DSP-design/setX32Const.png ]]

* Verify that _Auto load after PS boot_ is set to _ON_. This option is used to automatically load constants and bitstream at boot of the device (e.g. after a power failure).

[[images/My-first-DSP-design/autoLoad.png ]]

* Verify that _Config. FPGA_, _Load bitstream_ and _Load constants_ are checked.

* Click _RUN SELECTED_.

After successful completion the following Log message appears:

[[images/My-first-DSP-design/runFPGA.png ]] 



### Power down/reboot

We recommend to reboot your Redpitaya before unplugging it. In this way all the changes are safely transfered to non-volatile memory. 

Under _FPGA_, click _Reboot_ and please wait until the following Log message appears:

[[images/My-first-DSP-design/reboot.png ]] 

