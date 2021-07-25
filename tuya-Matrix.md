### tuya Device Matrix

Some tuya devices is using "tuya cluster" (that can being hidden on the end point) for sending / receiving commands and attributes.
TZE200 and TYST11 (its in  the first part of the device Manufacturer Name) is the normal Zigbee to tya MCU tunneling modules and is normally having the Model ID TS0601 (but not always).  
Those device is always needing one "tuya quirk" for encoding tuya commands and attributes for working at all in ZHA and cant using zigbee binding for sending commands to light groups so must using automations in HA for doing that.  
  
Other devices is "very Zigbee" and is sending "normal Zigbee" commands and attributes.  
Most lights is "normal Zigbee" but can having "cosmic defects" like wrong color setting and then need one quirk for working OK.  
Also switches that is ZB and is having time cluster need getting the time cluster deactivating for not automatic turning the output off after some minutes.  
  
The matrix is showing the device type as ZB (normal Zigbee) or TC (tuya cluster).   
  
This is some of the tuya devices but not all and its no grantee they is working.
  
| Device type | Device Model | Cluster type | Need Quirk | Is supported | Commands |
|--|--|--|--|--|--|
| Light Switch 1 | TS0011 | ZB | Yes| Yes ✅ | On/Off * 1 |
| Light Switch 2 | TS0012 | ZB | Yes| Yes ✅ | On/Off * 2 |
| Light Switch 3 | TS0013 | ZB | Yes| Yes ✅ | On/Off * 3 |
| Light Switch 4 | TS0014 | ZB | Yes| Yes ✅ | On/Off * 4 |
| Scene Switch 1 | TS0041 | ZB | Yes| Yes ✅ | Short, Long Double * 1 |
| Scene Switch 2 | TS0042 | ZB | Yes| Yes ✅ | Short, Long Double * 2 |
| Scene Switch 3 | TS0043 | ZB | Yes| Yes ✅ | Short, Long Double * 3 |
| Scene Switch 4 | TS0044 | ZB | Yes| Yes ✅ | Short, Long Double * 4 |
| Dimmer Switch | TS004F | ZB | No| Yes ✅ | On/Off, Move±, Step±, Stop |
| On/Off Devices | TS011F | ZB | Yes | Yes ✅ / No ❌ | On/Off |
| Plug | TS011F | ZB | Yes | Yes ✅ | On/Off, (Metering) |
| Light Switch 1 | TS0121 | ZB | Yes | Yes ✅ / No ❌ | On/Off |
| Plug | TS0121 | ZB | Yes | Yes ✅ | On/Off, Metering |
| Light Switch / Dimmer | TS110F | ZB| No| Yes ✅ | On/Off, (Move±, Step±, Stop) |
| Covering | TS130F | ZB| Yes| Yes ✅ | UpOpen, DownCloce, Stop |
| LED Stripe controller RGB+CT | TS0501A | ZB| No | Yes ✅ | On/Off, Dim, RGB, CT |
| LED Stripe controller CT | TS0501B | ZB| Yes| Yes ✅ | On/Off, Dim, CT |
| All  | TS0601 | TC | Yes| Yes ✅ / No ❌ | tuya MCU tunneling = DP |

tuya Switches Dimmer modules look wot i have finding [here](https://github.com/MattWestb/tuya-Switches-Dimmer).  