## Philips Lighting N.V => Signify Netherlands B.V. = Philips HUE  
Was using ATMEL Zigbee chips and have moving to Silabs EFR32MG chips.  

Pro:   
- Great product and good support all over the world.  
- Is 110% Zigbee Light Link compatible device (paring with touch link) (touch link is one Philips patent adopted by Zigbee).  
- New devices can being commissioned and getting firmware update with Bluetooth.  
- Is updating devices (OTA) for fixing bugs and adding futures. 

Cons:  
- Lights is not reporting attribute changes and need being pulled (not Ziggbee (3) standard way) [Not attribute reporting devices](https://github.com/zigpy/zigpy/wiki/Not-attribute-reporting-devices-(Lights)).  
- Routers is not aging out children and neighbors as Zigbee (3) standard is enforcing [Philips HUE lights / Router device dont aging out children](https://github.com/zigpy/zigpy/discussions/714).  
- Light that is paired with one HUE bridge cant being pared with other system if not being retested with touch link that is only enable shortly after the device is being re powered.   
- OTA is closed and can only being made with native hub / APP or "sniffed" firmware and is supported in ZHA.  
- Is one of the most expensive devices on the marker (but have **Q**uality).  

