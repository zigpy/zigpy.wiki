# Manufacturer OTA Firmware Update Support

Zigpy is capable of providing OTA updates to devices on the network.  Currently, this is done by periodically downloading firmware metadata from a manufacturer-hosted static JSON endpoint in response to device `OTA:QueryNextImageCommand` commands.

## Index file format
We expect the format of the JSON response to match this schema:

```javascript
[
    {
        "binary_url": "https://example.org/path/to/firmware1.bin",
        "file_version": 4294967295,
        "image_type": 1234,
        "manufacturer_id": 5678,
        "changelog": "Text explaining what changed in this release",
        "checksum": "sha3-256:<hash-of-contents-encoded-as-hex>",

        // If your OTA file is not restricted to certain hardware versions, omit these keys
        "min_hardware_version": 1,
        "max_hardware_version": 3
    },
    {
        "binary_url": "https://example.org/path/to/firmware2.bin",
        ...
```

The keys in the firmware schema correspond to the metadata contained in the Zigbee OTA header, which allows us to quickly match OTA images to devices based on the fields in their sent `OTA:QueryNextImageCommand` (cluster *0x0019*, command *0x01*).  The OTA files themselves are downloaded on-demand.

**Note**: ensure the OTA file's `file_version` (and thus the metadata's `file_version`) is always greater than the device's `current_file_version`! Otherwise, the update will be considered a downgrade and ignored.

## Creation
To help programatically generate this JSON metadata, we've created an [example script](https://github.com/zigpy/zigpy-cli/blob/dev/zigpy_cli/ota.py) to create this JSON structure from a list of `.ota` files:

```console
$ pip install zigpy-cli
$ zigpy ota generate-index --ota-url-root="https://example.org/fw" path/to/firmwares/**/*.ota
```

Make sure your OTA files are properly parsed by this tool, as it parses them using zigpy. Proprietary OTA wrappers will either need to be stripped, or the OTA parsing in zigpy updated to account for the wrapper.

## Testing
Before an OTA provider is included in zigpy, test your OTA files with ZHA by placing them into a directory specified in your Home Assistant `configuration.yaml` file:

```yaml

logger:
  default: info
  logs:
    homeassistant.core: debug
    homeassistant.components.zha: debug
    zigpy: debug
    bellows: debug
    zigpy_znp: debug
    zigpy_deconz: debug
    zhaquirks: debug

zha:
  zigpy_config:
    ota:
      otau_directory: /path/to/.homeassistant/zigpy_ota/
```

After ZHA is reloaded and is aware of the OTA file, you will then be able to send an image notification command to the device. Zigpy will log the OTA progress, or a reason for why it refused to send the image:

<img width="492" alt="image" src="https://user-images.githubusercontent.com/32534428/218809669-ba7299db-8817-4218-b056-1c7209e87ebd.png">
