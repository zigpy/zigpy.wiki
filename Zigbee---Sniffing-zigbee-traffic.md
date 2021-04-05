Zigbee - Sniffing zigbee traffic
  
  
    
This is only some temporary notes for being integrated in the final version then someone is writing it. Feel free deleting it then have writing somthing better!!
  
  
### Sniffing hardware:
TI CC-2531 with sniffing firmware.  
EFR32 and Ember device with one working EZSP firmware. The standard EZSP firmware have sniffing mode integrated (if not being disabled of the maker). Its not possible using the sniffer mode if the NCP is active in one network (aktive in one network as router or coordinator but doing on soft or hard reset its  not part of the network = OK).  
NXP ??  Have sniffer firmware for some hardware but i don't knowing it.  
  
### Sniffing software:
Wireshark and driver for the sniffer hardware.  
EZSP: Install the interface driver from [com.zsmartsystems.zigbee.sniffer](https://github.com/zsmartsystems/com.zsmartsystems.zigbee.sniffer) and starting the java app with your hardware parameter and its piping the traffic to wireshark.  
Its also possible using bellows for sniffing with the option `-dump` and saving all traffic in one dump file that can being open with wireshark.   
The last method is also working with network connected NCP like tuya ZBGW.
  
### IKEA GW
Onenote for people that like sniffing traffic from IKEA GW.  
Its should being possible calculating the Light Link Network Key from one sniffed touchlink pairing but Zigbee standard have many different methods for cryptating the network key. I have trying but was not getting it working.
But the GW can doing "classical pairing" ala Zigbee 3 / ZHA standard by pressing the under hood pairing key on the GW for some seconds and sniffing the pairing as normal ZHA pairing and you can finding the key if you have the right master key configuration in Wireshark (Wireshark was saying it was using the Philips HUE ZLL key in my case).