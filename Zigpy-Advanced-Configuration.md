Zigpy Advanced Configuration placeholder



## DRAFT !!

Some debug / logging setting in HA config:

```yaml
logger:
  default: info
  logs:
    homeassistant.core: info
    homeassistant.components.zha: info
    zigpy: info
    zigpy.zdo: info
    zigpy.application: info
    bellows.zigbee.application: info
    bellows.ezsp: info
    bellows.uart: info
    zigpy_cc: debug
    zigpy_znp: debug
    zigpy_znp.logger: debug
    zigpy_deconz.zigbee.application: debug
    zigpy_deconz.api: debug
    zigpy_deconz.uart: debug
    zigpy_xbee.zigbee.application: debug
    zigpy_xbee.api: debug
    zigpy_zigate: debug
    zhaquirks: info
    zhaquirks.tuya: debug
```
The options for one parameters is: Info, debug and ???

More debug / logging setting that is useful is wellcome so pleas adding them please.