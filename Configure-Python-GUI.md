# Configuration parameters
These are the server, workspace and FPGA parameters needed for Canvas:

**SERVER IP**: 82.223.15.170  
**SERVER PORT**: 5000  
**WOKSPACE ID**: See [[Registration]].  
**WOKSPACE KEY**: See [[Registration]].  
**FPGA IP**: IP address of your Redpitaya.  
**FPGA PORT**: 22 (default SSH port)  
**FPGA USER**: root (default)  
**FPGA PWD**: root (default)  

# Set default configuration parameters

The Python GUI allows to save default Server and FPGA settings. This avoids remembering credentials and IP addresses for future DSP designs.

Follow the steps bellow to configure the default settings: 
### Without opening the Python GUI
* Navigate from the downloaded Canvas master directory to _Python_GUI/Resources/Settings_ and open _defaultSettings.xml_
* Set the configuration parameters. The resulting XML file will look like:
[[images/Configure-Python-GUI/defaultSettings.png]]

### From within the Python GUI