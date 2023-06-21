
Zigpy via the Home Assistant ZHA component has the ability to automatically download and perform OTA (Over-The-Air) firmware updates of Zigbee devices if the OTA firmware provider source URL for updates is available. OTA firmware updating is set to disabled (false) in the configuration by default.

Currently, OTA providers for firmware updates are only included by default in zigpy for the following manufacturers/brands:

* IKEA (Trådfri/Tradfri)
* Inovelli
* LEDVANCE/OSRAM
* SALUS/Computime
* Sonoff/ITead
* ThirdReality (3reality)

OTA updates for device of other manufacturers could possibly also be supported by ZHA dependencies in the future, if these manufacturers publish their firmware publicly.

You can also manually download firmware from other providers from the [Z2M-OTA repository](https://github.com/Koenkk/zigbee-OTA/tree/master/images) or [deconz firmware files](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/OTA-Image-Types---Firmware-versions). Place files in your specified `otau_directory` and zigpy will automatically scan and send any upgraded firmware files to your devices. You can automatically import all available firmware from zigbee-OTA by changing to your `otau_directory` and running this command `curl https://raw.githubusercontent.com/Koenkk/zigbee-OTA/master/index.json | jq -r '.[] | .url' | xargs wget --no-clobber`

### Enabling OTA Updates
To enable OTA updates in your Home Assistant `configuration.yaml` add the following: 

```yaml
zha:
  zigpy_config:
    ota:
      otau_directory: /config/zigpy_ota
      ikea_provider: true
      inovelli_provider: true
      ledvance_provider: true
      salus_provider: true
      sonoff_provider: true
      thirdreality_provider: true
```
The **otau_directory** is optional, and is the file provider for any firmware files you have locally on your system. Usually it's not required if you intend to use only official FW, they're monitored and downloaded automatically.
Pick and choose as well if you want the **ikea** or **ledvance** provider enabled.

When the IKEA provider is enabled you can override the update URL to use a custom feed for example:
```yaml
zha:
  zigpy_config:
    ota:
      ikea_provider: true
      ikea_update_url: http://fw.test.ota.homesmart.ikea.net/feed/version_info.json
```
(IKEA test feed is rolled back to one very old state and is not updated = DEAD)

Also turn up your logging `configuration.yaml` or use `logger.set_level` service in Home Assistant to temporarily increase logging level. 

```yaml
logger:
  default: info
  logs:  
    homeassistant.components.zha: debug
    zigpy: debug
```

Save file and restart Home Assistant.

### Manually initiating OTA firmware update
Devices will periodically check in to request a firmware upgrade and also then being joined in the network. 
But you canproactively ask a device to update firmware using one of this methods:
#### New GUI method:  
From device card right from "reconfigure" the three dots, `manage zigbee device`, select `OTA cluster` (id: 0x0019), click `commands`, select `image_notify` (id: 0x0000), and mark `payload_type`: `QueryJitter` and move the `query_jitter` slider so its not being at default zero. 

Note: Ignore "mandatory" `manufacturer_code`/`image_type`/`new_file_version` fields and still click grayed out "Issue Zigbee command" button.

Click `Issue Zigbee command` and waking up the device by clicking one button if its one sleeping device so it can receiving the command.

#### Old Service method:
Developer Tools, Service,  **Zigbee Home Automation: Issue zigbee cluster command** and these arguments in GUI or YAML mode:

```yaml
ieee: <device_ieee>
endpoint_id: 1 # Endpoint id for the OTA cluster.
cluster_type: out
command_type: client
cluster_id: 25
command: 0
params:
  payload_type: 0
  query_jitter: 100
```

You can find the device IEEE from device card under Zigbee info.  

### Monitoring OTA Upgrades
Currently only OTA update feedback is via the `home-assistant.log` file, if desired watch your log file. If using tail/grep use:

```ruby
$ tail -f /config/home-assistant.log | egrep 'zigpy.ota|zigpy.util|zigpy.*OTA'
```

Record your current firmware version prior to upgrade if desired - In the web UI go to **Config > Integrations > ZHA > Basic Cluster > Cluster Attributes** and look for date code, app version, stack version and sw_build_id (make sure to click "**Get zigbee attribute**" and not "**Set Zigbee attribute**")

Once a device OTA upgrade is in progress you  will see log lines such as these:

```ruby
2020-02-27 15:51:10 DEBUG (MainThread) [zigpy.zcl] [0x7813:1:0x0019] OTA query_next_image handler for 'IKEA of Sweden TRADFRI control outlet': field_control=1, manufacture_id=4476, image_type=4353, current_file_version=536974883, hardware_version=60
2020-02-27 15:51:10 DEBUG (MainThread) [zigpy.zcl] [0x7813:1:0x0019] OTA image version: 537011747, size: 204222. Update needed: True
2020-02-27 15:51:18 DEBUG (MainThread) [zigpy.zcl] [0x7813:1:0x0019] OTA image_block handler for 'IKEA of Sweden TRADFRI control outlet': field_control=0, manufacturer_id=4476, image_type=4353, file_version=537011747, file_offset=0, max_data_size=63, request_node_addr=Noneblock_request_delay=None
2020-02-27 15:51:18 DEBUG (MainThread) [zigpy.zcl] [0x7813:1:0x0019] OTA upgrade progress: 0.0
```
and when finished:
```ruby
2020-02-27 15:58:51 DEBUG (MainThread) [zigpy.zcl] [0x7813:1:0x0019] OTA upgrade_end handler for 'IKEA of Sweden TRADFRI control outlet': status=Status.SUCCESS, manufacturer_id=4476, image_type=4353, file_version=537011747
```
For some devices you may be required to factory reset and rejoin them to ZHA following upgrade. 

Verify clusters after upgrade if desired:

**Config > Integrations > ZHA > Basic Cluster > Cluster Attributes** and look for date code, app version, stack version and sw_build_id (make sure to click "Get zigbee attribute" and not "Set Zigbee attribute)

After all upgrades are complete, you can remove the extra logging and also remove **zigpy_ota** folder if you don't want automatic firmware upgrades in the future.

### Function upgrading of devices
If the OTA upgrading is changing the function of the device it can being you need deleting it, wait one minute and then adding it for the new fiction is being red and used of ZHA.  
One example updating one IKEA wireless dimmer from old ZLL to one new ZB3 firmware many cluster is not working because they is deleted or added and ZHA is not knowing that and is using the original saved in the system.  

### Downgrading your device firmware
Some time it can being god to have the possibility to downgrading the firmware of your device like getting IKEA light restoring there default scenes or reversing bad firmware.   
ZHA is  not supporting it but its possible changing the version check so it updating all firmware that is not equal as Zigpy is finding.   
**First one warning this can leading unwanted up/downgrade of devices and also uncontrolled looping up/downgrading of you devices if you is not knowing wot you is doing** :exclamation:  
  
Editing (for the moment) the line 60 in `zigpy/ota/__init__.py` from `if ver >= self.version:` to `if ver == self.version:`  
(With suplemon in HA core container `suplemon /usr/local/lib/python3.9/site-packages/zigpy/ota/__init__.py`)   
  
Disabling all OTA from remote sites like IKEA feeds and only using  local stored files is making you is getting essayer control over wot the system is doing.  
Put the firmware file you like to using for the up/down grading in the `otau_directory` configurated folder and restarting HA.  
Use the above [OTA trigger](https://github.com/zigpy/zigpy/wiki/OTA-Device-Firmware-Updates#manually-initiating-ota-firmware-update) for getting your device you like updating to requesting new firmware so they start doing the firmware up/downgrading.
```
zha:
  zigpy_config:
    ota:
      otau_directory: /config/zigpy_ota
```
Dont forgetting deleting the files in your OTA directory and disabling all OTA update functions in your config after done so your devices dont getting unwanted up/downgrades.
  

Proposal is made to the devs for implanting more advanced function in the system (forced firmware version / device IEEE) but for the moment its wot is possible to get it done but its still dangerous so using it with care and brain !!  

Not all firmware is accepting firmware downgrading but IKEA routers device looks being OK and IKEA controllers is blocked. If looking in the Zigbee certificate test protocol you can finding if its supported or blocked in the firmware.

# See also 

* https://github.com/zigpy/zigpy/wiki/OTA-Information-for-Manufacturers
* https://github.com/zigpy/zigpy/blob/dev/README.md#zigbee-device-ota-updates
* https://github.com/zigpy/zigpy/tree/dev/zigpy/ota
* https://github.com/zigpy/zigpy-cli
  * https://github.com/zigpy/zigpy-cli/blob/dev/README.md#ota

# External references

* https://www.home-assistant.io/integrations/zha#ota-firmware-updates
* https://github.com/mdeweerd/zha-toolkit/blob/main/README.md#ota_notify---downloadtrigger-device-fw-update
* https://rudd-o.com/linux-and-free-software/how-to-update-firmware-on-philips-hue-devices-using-home-assistant
* https://www.reddit.com/r/homeassistant/comments/fak430/how_to_update_your_ikea_or_ledevance_firmware
* https://community.home-assistant.io/t/zha-ota-firmware-update-upgrade/488960
* https://github.com/Koenkk/zigbee-OTA
  * https://github.com/Koenkk/zigbee-OTA/blob/master/README.md
* https://github.com/Koenkk/zigbee2mqtt.io/blob/develop/docs/guide/usage/ota_updates.md#local-ota-index-and-firmware-files