Now we can get the EasyDab v2 board to get on air ! But don't be too enthusiastic and operate it without an antenna or 50 ohm dummy load on the RF output: this could damage the output amplifier ! So connect a 50 ohm coax cable with e.g. short (about 36 cm) vertical antenna.

You may need to create a small subLAN with an extra router, if only to be able to access the web interface of the board only once to set the IP address you plan to use in future. The first time the board is powered up it will have a default IP address of 192.168.2.4, and you need to be able to access it. So start a PC which is on the same subLAN and start a webbrowser that you point to 192.168.2.4. If the EasyDab board can be reached it should respond by asking for a user ID and Password, which are both 'admin' by default. Once you provide that you should have access to the web interface to control the operation of the board. Do a check to confirm the firmware version of the board is the latest one (see http://tipok.org.ua/node/46 for information on the latest version).

The first part of the control page is about the Network Settings. You can set
- IP address : put here the fixed address that you want to use to access the board's web interface in the future;
- netmask : typlically 255.255.255.0 for a LAN;
- gateway : the IP address of the device through which other addresses outside the LAN can be reached;
- MAC address : unless you have a special reason to change this, just leave as is;
- Connection mode : for this example we use TCP-Client. The board will request a connection to the DabMux program;
- Remote IP : the IP address of the Raspberry Pi on which you operate the DabMux program. This can be on the same LAN or on another address, even over the Internet;
- Remote port : the port number that you have selected in the mux configuration file for the ZeroMQ handshake.

For this project we enable the ZeroMQ Client Handshake and select no delayed TCP ACK.
 








_Information how to get on air with the EasyDAB v2 board will follow here_