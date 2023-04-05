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

### How to factory reset Philips Hue devices that have previously been added to another Zigbee solution

Philips Hue bulbs/lights that have previously been paired/added to another bridge/gateway will not show up during search in ZHA to pair/add a Zigbee device. That is because you have to first manually restore your bulbs/lights back to their factory default settings first, and just removing them from your old bridge/gateway is not enough to do so. Instead to achieve a proper device factory reset you can use one of these methods below.

Using a Philips Hue Dimmer Switch or Lutron Connected Bulb Remote is probably the easiest way to factory-reset your bulbs. For this to work, the remote does not have to be paired with your previous bridge. Also, make sure there are no other Hue bulbs nearby that have just been turned on when using this method as you otherwise risk resetting them too.

#### Philips Hue Dimmer Switch

1. Turn on your Hue bulb/light you want to reset. (It is important that the bulb has just been turned).
2. Hold the Philips Hue Dimmer Switch near your bulb (closer than 10 centimeters / 4 inches).
3. Press and hold the (I)/(ON) and (O)/(OFF) buttons on the Philips Hue Dimmer Switch. The bulb should start blinking in 10-20 seconds. The bulb will blink, then turn off, then turn on. You can now release the dimmer buttons.
4. Your bulb is now factor reset and ready for pairing. A green light on the top left of the dimmer remote indicates that your bulb has been successfully reset to factory default settings.

Note: If you are unable to reset the bulb, remove it from the Hue Bridge and retry the procedure.

#### Lutron Connected Bulb Remote

1. Turn on your Hue bulb/light you want to reset. (It is important that the bulb has just been turned).
2. Hold the Dimmer Switch near your bulb (closer than 10 centimeters / 4 inches)
3. Press and hold the 2nd (up arrow) and 4th (light off) buttons on the Lutron Connected Bulb Remote simultaneously for about 10 seconds continuously until your bulb starts to blink and the green LED on the remote should also start blink slowly.
4. Continue to hold both buttons on the remote until the green LED on it stops blinking. Your bulb should also have stopped blinking and eventually turn on again indicating that your bulb has been successfully reset to factory default settings.

#### hue-thief

Follow the instructions on [https://github.com/vanviegen/hue-thief/](https://github.com/vanviegen/hue-thief/) (EZSP-based Zigbee USB stick required)
