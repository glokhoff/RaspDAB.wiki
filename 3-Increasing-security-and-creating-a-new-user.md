Once you have installed Raspbian you should make some changes to the settings of the Raspberry Pi. So go to the applications main menu by clicking on the raspberry in the upper left, select 'Settings' and go to the Raspberry Pi configuration program.

In the 'System' tab you should increase the file system, so all available empty space on the SD card can be used for the file system. You should also change the password for the default user 'pi'. This is by default 'raspberry', which is well known, so at least you should change this as a first security measure. You can set a hostname, which is easy to recognize the unit in a network. Normally one would start with the desktop, but de-select automatic login as user 'pi'.
I selected 'wait for network' during start up, as I want to make sure the network is up and stable before the DAB software starts. Set the remaining items on the tab to your liking.

On the 'Interfaces' tab I only enabled the VNC interface, such that it is possible to control the system remotely using a VNC viewer. 

Finally, set all items on the 'Localization' tab to their correct value. Especially the time setting will be used to copy the time to the DAB signal.

# Some checks

Now select the add/remove software program, and check that git and gcc (GNU C Compiler) are installed, by entering these names and wait until you see a checkmark to confirm. 
In most cases it is convenient to set the IP address of the interface you use (the Ethernet cable is preferred, for reason of stability - in that case disable the Wifi) to a fixed one, so EasyDAB can later find it easily. (We have a special page for routing help e.g. for operation from different locations.)
