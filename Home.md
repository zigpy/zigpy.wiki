# zigpy

[![Build](https://github.com/zigpy/zigpy/workflows/CI/badge.svg?branch=dev)](https://github.com/zigpy/zigpy/workflows/CI/badge.svg?branch=dev)
[![Coverage](https://coveralls.io/repos/github/zigpy/zigpy/badge.svg?branch=dev)](https://coveralls.io/github/zigpy/zigpy?branch=dev)

**[zigpy](https://github.com/zigpy/zigpy)** is **[Zigbee protocol stack](https://en.wikipedia.org/wiki/Zigbee)** integration project to implement the **[Zigbee Home Automation](https://www.zigbee.org/)** standard as a Python 3 library and is used by **[Home Assistant](https://www.home-assistant.io)** (Python based open source home automation software) as part of its **[ZHA integration component](https://www.home-assistant.io/integrations/zha/)**.  
For more information please see the **[README](https://github.com/zigpy/zigpy/README.md)**

## Index
_Make one new Wiki page and putting the link here in the proper section: `[Link text](Link)`_
- **Zigbee Coordinator:**
  - [Coordinator Backup and Migration](/zigpy/zigpy/wiki/Coordinator-Backup-and-Migration)
  - [Coordinator Firmware Updates](/zigpy/zigpy/wiki/Coordinator-Firmware-Updates)
    - [Zigbee adapters recovery from bricked hardware after failed update](/zigpy/zigpy/discussions/642)
  - Coordinator hardware:
    - Silicon Labs EFR32 and EM35X (uses the [bellows](/zigpy/bellows) radio library for Silabs EmberZNet / EZSP).
    - Texas Instruments CC13xx, CC25xx and CC26xx (uses the [zigpy-znp](/zigpy/zigpy-znp) radio library for TI Z-Stack ZNP).
    - Dresden Elektronik ConBee and RaspBee (uses the [zigpy-deconz](/zigpy/zigpy-deconz) radio library for deCONZ firmware).
    - Digi XBee (uses the [zigpy-xbee](/zigpy/zigpy-xbee)) radio library for Digi XBee Zigbee stack).
    - ZiGate (uses the ([zigpy-zigate](/zigpy/zigpy-zigate)) radio library for ZiGate firmware).
    - Nordic Semi nRF52/nRF52840 and nRF53/nRF5340 (using [zigpy-zboss](https://github.com/kardia-as) radio library for ZBOSS) - Note! Requires experimental third-party radio library for zigpy.
    - Espressif ESP32-C6 and ESP32-H2 (using [zigpy-espzb](https://github.com/lhespress/zigpy-espzb) radio library for Espressif ZNSP) - Note! Requires experimental third-party radio library for zigpy.

- **Zigbee devices (Zigbee Router and Zigbee End-Device type products):**
  - OTA (Over-The-Air) firmware image updates:
    - [OTA Information for Manufacturers](/zigpy/zigpy/wiki/OTA-Information-for-Manufacturers)
    - [OTA Device Firmware Updates (automatic and manual update options for end users)](/zigpy/zigpy/wiki/OTA-Device-Firmware-Updates)
  - [ZHA Supported Devices](/zigpy/zigpy/wiki/ZHA-Supported-Devices)
  - [Loading local quirk in ZHA](https://github.com/zigpy/zha-device-handlers/discussions/693#discussioncomment-857274)
  - [Zigpy exception and deviation handling](/zigpy/zigpy/wiki/Zigpy-exception-and-deviation-handling)
  - [Zigbee Device that dont like all other devices](/zigpy/zigpy/discussions/575)
  - [Not attribute reporting devices (Lights)](https://github.com/zigpy/zigpy/wiki/Not-attribute-reporting-devices-(Lights))
  - Device vendors:
    - IKEA  _TRÅDFRI / Home smart_
    - [Tuya Device Matrix](/zigpy/zigpy/wiki/tuya-Device-Matrix) 
    - Xiaomi _Mi / Aqara / Opple_
    - [Philips = Philips Lighting N.V => Signify Netherlands B.V. _Philips HUE_](https://github.com/zigpy/zigpy/wiki/Philips-HUE---Signify)
    - OSRAM / SYLVANIA => Ledvance _Lightify_  

- **Network:**
  - [Generic best practice tips on improving Zigbee network range and general stability](/zigpy/zigpy/wiki/Generic-best-practice-tips-on-improving-Zigbee-network-range-and-general-stability)
  - [Zigbee Changing channel](/zigpy/zigpy/wiki/Zigbee---Changing-channel)
  - [Zigbee Scanning for best channel](/zigpy/zigpy/wiki/Zigbee---Scanning--for-best-channel)
  - [Sniffing Zigbee traffic](/zigpy/zigpy/wiki/Sniffing-Zigbee-traffic)

- **ZHA Configuration:**
  - [Zigpy Advanced Configuration](/zigpy/zigpy/wiki/Zigpy-Advanced-Configuration)

- **Developer documentation:**

  - [Contributing and testing Zigpy](https://github.com/zigpy/zigpy/blob/dev/CONTRIBUTING.md)
  - [ZHA Device Handlers / ZHA Quirks documentation](https://github.com/zigpy/zha-device-handlers/edit/dev/README.md)
  - [Zigbee Stack docks and other Zigbee docks](/zigpy/zigpy/discussions/595)
  - [Documenting zigpy API a kind of developer guide](https://github.com/zigpy/zigpy/pull/477/files)
  - [Zigbee Boot Camp](https://github.com/MarkDing/IoT-Developer-Boot-Camp/wiki/Zigbee-Boot-Camp)
  - [Zigbee PRO 2017 (R22) Protocol Specification](https://zigbeealliance.org/wp-content/uploads/2019/11/docs-05-3474-21-0csg-zigbee-specification.pdf)
  - [Zigbee Cluster Library (R8)](https://zigbeealliance.org/wp-content/uploads/2021/10/07-5123-08-Zigbee-Cluster-Library.pdf)
  - [Zigbee Base Device Behavior Specification (V1.0)](https://zigbeealliance.org/wp-content/uploads/zip/zigbee-base-device-behavior-bdb-v1-0.zip)
  - [Zigbee Lighting & Occupancy Device Specification (V1.0)](https://zigbeealliance.org/wp-content/uploads/2019/11/docs-15-0014-05-0plo-Lighting-OccupancyDevice-Specification-V1.0.pdf)
  - [Zigbee Primer](https://docs.smartthings.com/en/latest/device-type-developers-guide/zigbee-primer.html)

Please note that help is technical writer help is wanted with development documentation of API and application examples from outside developers other than the information available in [Contributing and testing Zigpy](https://github.com/zigpy/zigpy/blob/dev/CONTRIBUTING.md) and the [ZHA Device Handlers / ZHA Quirks documentation](https://github.com/zigpy/zha-device-handlers/edit/dev/README.md) there is currently no developer guide or specific application examples. Though note that some specific zigpy development pointers have been posted by developers in issues and discussions as seen here:

  - https://github.com/zigpy/zigpy/discussions/709
  - https://github.com/zigpy/zigpy-znp/issues/108
  - https://github.com/zigpy/zigpy-znp/issues/77
  - https://github.com/zigpy/zigpy-znp/issues/152
  - https://github.com/zigpy/zigpy-znp/issues/25
  - https://github.com/zigpy/zigpy/issues/452
  - https://github.com/zigpy/zigpy/issues/469
  - https://github.com/zigpy/zigpy/issues/471 
  - https://github.com/zigpy/zigpy/issues/715
  - https://github.com/zigpy/zigpy/issues/7
  - https://github.com/zigpy/zigpy-znp/issues/166
  - https://github.com/zigpy/zigpy/discussions/595

Also, other than the [ZHA integration component code for Home Assistant](https://github.com/home-assistant/core/tree/dev/homeassistant/components/zha) as reference might also want to look at the code of the [Zigbee Plugin for Domoticz](https://github.com/zigbeefordomoticz/Domoticz-Zigbee/tree/dev) and the [Zigbee Plugin for Jeedom](https://doc.jeedom.com/en_US/plugins/automation%20protocol/zigbee/) (competing open-source home automation software) which both partially implements [zigpy libraries](https://github.com/zigpy/) as dependencies, (To get to code of  [Zigbee Plugin for Jeedom](https://doc.jeedom.com/en_US/plugins/automation%20protocol/zigbee/) you need to buy and install that plugin (which once installed will give you access to their Phyton code) as they do not distribute the plugin code directly via a Git repository, also [read their blog post about the Zigbee Plugin for Jeedom implementation](https://blog.jeedom.com/5183-tout-ce-quil-faut-savoir-sur-le-plugin-officiel-zigbee/)).