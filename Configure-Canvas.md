## 1. Configure LTspice
After installing the electronics simulator, it is important to include the Canvas components into the symbols (_sym_) library. This is as simple as copying the _LTspice/Canvas_ folder into the _sym_ directory of the simulator. This can be done as follows:
* Open LTspice and start a new schematic. Thereafter, press _F2_ and the window bellow will appear. The displayed path (inside red rectangle) is the location of the _sym_ directory. You will need it in a moment...

[[images/LTSpiceSym.png]]

* Go to your Canvas directory. There you will find a subdirectory called LTspice.

[[images/LTSpiceDir.png]]

* Open the LTspice subdirectory and copy the contained folder (_Canvas_) into the above found _sym_ directory.

[[images/LTSpiceCanvasDir.png]]

* Close LTspice. 

* Open LTspice, start a new schematic, press _F2_ and verify that _Canvas_ appears in the symbols (_sym_) folder.  

[[images/LTSpiceSymOK.png]]


