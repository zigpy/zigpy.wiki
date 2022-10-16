Changing Zigbee channel (placeholder)

Please redo, move, or update this wiki page with relevant information but don't delete it, as it provides some good information.

## WiFi and Zigbee channels

Reference chart of overlapping Zigbee and WiFi channels:  
![Zigbee-WiFi](https://user-images.githubusercontent.com/32448665/100830367-b49aa980-348d-11eb-9f0b-0a92d6809e0d.png)

Channel 16, 17 and 18 can get interference from subcarrier and are better avoided. 
[ZigBee and WiFi Coexistence](https://www.metageek.com/training/resources/zigbee-wifi-coexistence.html) further describes the interference between WiFi and Zigbee channels.

The "default" primary Zigbee Light Link channels are 11, 15, 20 and 25. They are used when searching for new devices via Touch Link. 

## Changing the Zigbee channel (ZHA)

To change the Zigbee channel with an existing network, you can use zigpy-cli: https://github.com/zigpy/zigpy-cli#changing-the-network-channel

To use an alternative Zigbee channel when forming your network, follow these instructions:
Make sure your devices support the Zigbee channel you want to change to. (For example, Konke devices only support channels 15, 20 and 25).

Advanced configuration is provided here: https://github.com/zigpy/zigpy/wiki/Zigpy-Advanced-Configuration#advanced-network-config-and-source-routing

Configuration to use ZHA with channel 15 (default):  
```
zha:
  zigpy_config:
    network:
      channel: 15
```
Note: Simply adding this will *not* change the channel if a Zigbee network is already formed on the stick.

Further information to add to this wiki page:  
- Changing Zigbee channel / reforming the network (bellows) commands: https://github.com/zigpy/bellows/issues/191#issuecomment-537766245
- Experimental option to change Zigbee channel without re-forming the network: https://github.com/zigpy/zigpy-znp/issues/31#issuecomment-691651792
- https://github.com/zigpy/zigpy-cli