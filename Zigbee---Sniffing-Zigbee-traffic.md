Zigbee - Sniffing Zigbee traffic
  
  
    
These are only some temporary notes for being integrated in the final version. Feel free to delete it and to write something better!
  
  
### Sniffing hardware:
TI CC-2531 with sniffing firmware.  
EFR32 and Ember device with working EZSP firmware. The standard EZSP firmware has a sniffing mode integrated (if not being disabled during compilation). It's not possible to use the sniffer mode if the NCP is active in one network (as a router or coordinator but doing on soft or hard reset it's not part of the network = OK).  
NXP ??  Has sniffer firmware for some hardware but I don't know it.  
  
### Sniffing software:
Wireshark and driver for the sniffer hardware.  
EZSP: Install the interface driver from [com.zsmartsystems.zigbee.sniffer](https://github.com/zsmartsystems/com.zsmartsystems.zigbee.sniffer) and start the Java app with your hardware parameters and it should pipe the traffic to Wireshark.  
It's also possible to use bellows for sniffing with the option `-dump` and saving all traffic in one dump file that can be opened with Wireshark.   
The last method is also working with network connected NCP's like Tuya ZBGW.
  
### IKEA GW
One note for people that like sniffing traffic from IKEA GW.  
It should be possible to calculate the Light Link Network Key from a sniffed Touch Link pairing, but the Zigbee standard has many different methods for encrypting the network key. I wasn't able to get the key yet.
But the GW can do "classical pairing" aka Zigbee 3 / ZHA standard by pressing the under hood pairing key on the GW for some seconds and sniffing the pairing as normal ZHA pairing. You can find the key if you have the right master key configuration in Wireshark (Wireshark said it was using the Philips HUE ZLL key in my case).