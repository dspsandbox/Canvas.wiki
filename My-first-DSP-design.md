Let's get started with a simple DSP design, which blinks the 8 LEDs your the Redpitaya. 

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

### Configure server and FPGA settings.
The _SERVER_ and _FPGA_ tags are used to switch between both GUI functionalities. 
* Under _SERVER_ you can set set the server (IP and Port) and workspace (Id and Key) configurations. 
* Similarly, under _FPGA_ you can set set the device IP and Port and SSH credentials, i.e. User (U) and Password (P).
* Alternatively, load the default settings by using _Settings-> Load default_ in the Navigation menu.

Please check [[Configure Python GUI]] when configuring the server and FPGA settings. There you will also find instructions on how to define your default settings. 

[[images/My-first-DSP-design/settingsServer.png]] [[images/My-first-DSP-design/settingsGUI.png]]

