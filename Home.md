To apply firmware to the radio:

1) Make sure your Hardwire Ethernet Connection (not wifi) is set to "Obtain an IP address automatically". You can find it in your control panel/network connections, and select Properties of the correct adapter. Look for something with IPV4, and select the properties of that.

2) Note the name of the hardwire ethernet connection.

3) Install the FRC Radio Configuration utility. I presume if you are reading this post, you have already done that and are frustrated at the Bridge errors.

4) run "cmd" to open up a DOS Command window. Steps 5-8 are done in the Command Window.

5) Navigate to the FRC Radio Configuration utility. The default is something like: "C:\\Program Files\FRC Radio Configuration Utility\". In the command window the following commands will get you there:
Quote:
c:
cd "\program files\frc radio configuration utility"
6) type "ap51-flash". It will list the ethernet adapters. Note the number of the adapter for your hardwire connection.

7) Make sure the power for the OM5P-AN is unplugged, and the connection to the ethernet is connected to the outside port (the one farthest away from the power port).

6) type "ap51-flash <adapter number> firmware.bin"

7) when the program says "listening ...", plug in the power for the OM5P-AN

8) When it says "device ready to be unplugged", unplug the power from the OM5P-AN, and plug it back in. It will take a minute for the OM5P-AN to reboot. The power light will go on. It will go off. Finally it will come back on with the port light also lit.

9) You should now have the correct firmware, and can run the FRC Configuration Utility to Configure the Router. It may take a minute for the program to "find" the Router. If it fails, just try again. We had to press the "configure" button twice before it found the router and configured it.
