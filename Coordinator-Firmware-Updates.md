Coordinator firmware updates are available for supported radio types. These updates are usually intended to fix low level bugs, or increase compatibility.

#  Instructions for EZSP Radios

### Nortek GoControl HUSBZB-1 and Telegesis 

See directions from [husbzb-firmware repository.](https://github.com/walthowd/husbzb-firmware). Stock firmware on Nortek GoControl is `5.4.1` (EZSPv4) and can be updated to `6.7.x` (EZSPv8). Please note that the chip utlized by the HUSBZB-1 (EM3581) has been deprecated by Silicon Labs and support has been dropped in future releases of EmberZNet (EZSP).

### Elelabs Adapters (ELU013 and ELR023)

Elelab adapaters can be updated with the [Elelabs EZSP firmware update utility](https://github.com/Elelabs/elelabs-zigbee-ezsp-utility). EZSPv6 and EZSPv8 images are available with the utility but flashing with [zha-ng EZSP firmware](https://github.com/zha-ng/EZSP-Firmware) is highly recommended as this fixes both some low level bugs and increases capacity of the adapter. 

For ELU013/ELR023 use `efr32mg13p-v8-6820-115200.gbl` or `efr32mg13p-v8-676-sw-115200.gbl` from zha-ng and then follow the directions with the ELelabs utility for [generic flashing](https://github.com/Elelabs/elelabs-zigbee-ezsp-utility#flash--perform-firmware-update-on-the-generic-ezsp-product). 

### Sonoff ZBBRdige

The Sonoff Zigbee bridge's ESP8266 and Zigbee Coordinator need to be flashed to work with zigpy. Please follow the steps in [Digiblur's Flashing Guide](https://www.digiblur.com/2020/07/how-to-use-sonoff-zigbee-bridge-with.html)

### EByte-E180-Z120B

Flashing the EByte-E180-Z120B requires a SWD Flasher instructions and FW are available from [zha-ng](https://github.com/zha-ng/EZSP-Firmware/tree/master/EByte-E180-Z120B)

#  Instructions for ZNP Radios

### CC2531

See the [zigbee2mqtt guide for flashing](https://www.zigbee2mqtt.io/information/flashing_the_cc2531.html) or [alternative flashing methods](https://www.zigbee2mqtt.io/information/alternative_flashing_methods.html). Recommended firmware is [Z-Stack 1.2](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin) due to the limited memory on the CC2531. 

### CC2652P/CC2652R/CC2652RB, CC1352P/CC1352R 

See the [zigbee2mqtt guide for flashing](https://www.zigbee2mqtt.io/information/supported_adapters.html) for your particular radio type and manufacturer. Latest Z-Stack 3.x release is recommended. 



