## Philips Lighting N.V => Signify Netherlands B.V. = Philips HUE  
Was using ATMEL Zigbee chips and have been moving to Silabs EFR32MG chips.  

Pro:   
- Great product and good support all over the world
- Is 110% Zigbee Light Link compatible device (paring with touch link) (touch link is one Philips patent adopted by Zigbee).  
- New devices can be commissioned and get firmware updates with Bluetooth
- New devices can use Bluetooth as a backup
- OTA devices add new features and fix bugs ([Z2M repo with links to Philips Hue updates](https://github.com/Koenkk/zigbee-OTA/blob/master/index.json))

Cons:  
- Older lights are not reporting attribute changes and need to be polled (deviating from Ziggbee specifications) [Not attribute reporting devices](https://github.com/zigpy/zigpy/wiki/Not-attribute-reporting-devices-(Lights))
- Older lights are not aging out children and neighbors, as the Zigbee (3) standard mentions [Philips HUE lights / Router device dont aging out children](https://github.com/zigpy/zigpy/discussions/714)
- Lights with older firmware cannot be reset using multiple power cycles (but only with a TouchLink reset)
- OTA updates are closed and need to be found by the community
- Expensive devices (but with good quality)
