# zigpy

[![Build](https://github.com/zigpy/zigpy/workflows/CI/badge.svg?branch=dev)](https://github.com/zigpy/zigpy/workflows/CI/badge.svg?branch=dev)
[![Coverage](https://coveralls.io/repos/github/zigpy/zigpy/badge.svg?branch=dev)](https://coveralls.io/github/zigpy/zigpy?branch=dev)

**[zigpy](https://github.com/zigpy/zigpy)** is **[Zigbee protocol stack](https://en.wikipedia.org/wiki/Zigbee)** integration project to implement the **[Zigbee Home Automation](https://www.zigbee.org/)** standard as a Python 3 library and is used by **[Home Assistant](https://www.home-assistant.io)** (Python based open source home automation software) as part of its **[ZHA integration component](https://www.home-assistant.io/integrations/zha/)**.  
For more information please see the **[README](https://github.com/zigpy/zigpy/README.md)**

## Index
_Make one new Wiki page and putting the link here in the proper section: `[Link text](Link)`_
- **Coordinator:**
  - [Coordinator Backup and Migration](/zigpy/zigpy/wiki/Coordinator-Backup-and-Migration)
  - [Coordinator Firmware Updates](/zigpy/zigpy/wiki/Coordinator-Firmware-Updates)
  - Coordinator hardware:
    - Silicon Labs EFR32 / EM35X EZSP ([bellows](/zigpy/bellows))
    - Texas Instruments Z-Stack ([zigpy-znp](/zigpy/zigpy-znp) [zigpy-cc](/zigpy/zigpy-cc))
    - dresden Rasp / CornBee I / II [zigpy-deconz](/zigpy/zigpy-deconz) 
    - ZiGate [zigpy-zigate](/zigpy/zigpy-zigate)
    - Digi XBee [zigpy-xbee](/zigpy/zigpy-xbee)
  - [Zigbee adapters on RIP WH settings](/zigpy/zigpy/discussions/642) 

- **Devices:**
  - [OTA Device Firmware Updates](/zigpy/zigpy/wiki/OTA-Device-Firmware-Updates)
  - [ZHA Supported Devices](/zigpy/zigpy/wiki/ZHA-Supported-Devices)
  - [Loading local quirk in ZHA](https://github.com/zigpy/zha-device-handlers/discussions/693#discussioncomment-857274)
  - [Zigpy exception and deviation handling](/zigpy/zigpy/wiki/Zigpy-exception-and-deviation-handling)
  - [Zigbee Device that dont like all other devices](/zigpy/zigpy/discussions/575)
  - [Not attribute reporting devices (Lights)](https://github.com/zigpy/zigpy/wiki/Not-attribute-reporting-devices-(Lights))
  - Device vendors:
    - IKEA  _TRÅDFRI / Home smart_
    - Tuya
      - [Tuya Device Matrix](/zigpy/zigpy/wiki/tuya-Matrix) 
      - [Tuya TRV](/zigpy/zigpy/discussions/653#discussioncomment-314395) 
    - Xiaomi _Mi / Aqara / Opple_
    - [Philips = Philips Lighting N.V => Signify Netherlands B.V. _Philips HUE_](https://github.com/zigpy/zigpy/wiki/Philips-HUE---Signify)
    - OSRAM / SYLVANIA => Ledvance _Lightify_  

- **Network:**
  - [General tips on improving Zigbee network range](/zigpy/zigpy/wiki/General-tips-on-improving-Zigbee-network-range)
  - [Zigbee Changing channel](/zigpy/zigpy/wiki/Zigbee---Changing-channel)
  - [Zigbee Scanning for best channel](/zigpy/zigpy/wiki/Zigbee---Scanning--for-best-channel)
  - [Sniffing Zigbee traffic](/zigpy/zigpy/wiki/Sniffing-Zigbee-traffic)

- **ZHA Configuration:**
  - [Zigpy Advanced Configuration](/zigpy/zigpy/wiki/Zigpy-Advanced-Configuration)

- **Dev docks:**
  - [Contributing and testing Zigpy](https://github.com/zigpy/zigpy/blob/dev/CONTRIBUTING.md)
  - [Zigbee Stack docks and other Zigbee docks](/zigpy/zigpy/discussions/595)
  - [Documenting zigpy API a kind of developer guide](https://github.com/zigpy/zigpy/pull/477/files)