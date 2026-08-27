# Manufacturer OTA Firmware Update Support

Zigpy is capable of providing OTA updates to devices on the network. The recommended way to submit firmware updates is by using the zigpy-ota repo.

## zigpy-ota repo

A central firmware repo is set up here: https://github.com/zigpy/zigpy-ota. All Home Assistant Core instances configured with the Zigbee integration (ZHA) automatically provide firmware submitted there out-of-the-box.

Please check if this meets your needs and fill out [the issue form](https://github.com/zigpy/zigpy-ota/issues/new/choose) to submit your firmware. More information is available in the README, and you can also open a discussion in that repo for any questions.

## Custom zigpy OTA providers

Alternatively to the recommended way of using the zigpy-ota repo, a custom OTA provider can also be added to zigpy.

Note: Except for the "Testing" part in Home Assistant, the information below is only relevant when manually adding a new custom OTA provider to zigpy, not when using the zigpy-ota repo.

When a custom zigpy OTA provider is configured, zigpy periodically downloads firmware metadata from a manufacturer-hosted static JSON endpoint.

## Index file format
We expect the format of the JSON response to match this schema:

```javascript
{
  "firmwares": [
      {
        "binary_url": "https://example.org/path/to/firmware1.bin",
        "file_version": 4294967295,
        "image_type": 1234,
        "manufacturer_id": 5678,
        "changelog": "Text explaining what changed in this release",
        "checksum": "sha3-256:<hash-of-contents-encoded-as-hex>",

        // If your OTA file is restricted to certain hardware versions, include one or both keys
        "min_hardware_version": 1,
        "max_hardware_version": 3,

        // If your OTA file can only be applied to a device running a specific range of software versions, include one or both keys
        "min_current_file_version": 100000,
        "max_current_file_version": 9294967295,

        // If your devices cannot be distinguished except by their model or manufacturer names, include one or both keys
        "manufacturer_names": ["Test Manuf 1", "Test Manuf 2"],
        "model_names": ["Test Model 1", "Test Model 2"],
    },
    {
        "binary_url": "https://example.org/path/to/firmware2.bin",
        ...
    }
  ]
}
```

### Recognized fields

| Field                      | Type     | Mandatory/Optional |
|----------------------------|----------|--------------------|
| `file_version`             | integer  | Mandatory          |
| `file_size`                | integer  | Mandatory          |
| `image_type`               | integer  | Mandatory          |
| `manufacturer_id`          | integer  | Mandatory          |
| `checksum`                 | string   | Mandatory          |
| `binary_url`               | string   | Optional/Mandatory |
| `path`                     | string   | Optional/Mandatory |
| `manufacturer_names`       | array    | Optional           |
| `model_names`              | array    | Optional           |
| `changelog`                | string   | Optional           |
| `release_notes`            | string   | Optional           |
| `min_hardware_version`     | integer  | Optional           |
| `max_hardware_version`     | integer  | Optional           |
| `min_current_file_version` | integer  | Optional           |
| `max_current_file_version` | integer  | Optional           |

The `binary_url` field is required when the index file is hosted on a web server using the `zigpy_remote` provider.
For the `zigpy_local` provider, this field is optional, but the `path` must be specified.

The keys in the firmware schema correspond to the metadata contained in the Zigbee OTA header, which allows us to quickly match OTA images to devices based on the fields in their sent `OTA:QueryNextImageCommand` (cluster *0x0019*, command *0x01*).  The OTA files themselves are downloaded on-demand.

**Note**: ensure the OTA file's `file_version` (and thus the metadata's `file_version`) is always greater than the device's `current_file_version`! Otherwise, the update will be considered a downgrade and ignored.

## Creation
To help programatically generate this JSON metadata, we've created an [example script](https://github.com/zigpy/zigpy-cli/blob/dev/zigpy_cli/ota.py) to create this basic JSON structure from a list of `.ota` files. Note that you will still need to fill in changelog information and other metadata about min/max versions if necessary:

```console
$ pip install zigpy-cli
$ zigpy ota generate-index --ota-url-root="https://example.org/fw" path/to/firmwares/**/*.ota
```

Make sure your OTA files are properly parsed by this tool, as it parses them using zigpy. Proprietary OTA wrappers will either need to be stripped, or the OTA parsing in zigpy updated to account for the wrapper.

## Testing
You can test the OTA provider yourself by configuring ZHA to use your OTA index:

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
      extra_providers:
        # You can test the index file locally, replace
        # `binary_url` with `path` in your index and
        # point to the OTA file directly
        - type: zigpy_local
          index_file: /path/to/index.json

        # Or with a direct URL for final testing
        - type: zigpy_remote
          url: https://example.org/path/to/index.json
```

Once you restart Home Assistant, you can check for updates directly: [![Open your Home Assistant instance and manage your pending updates.](https://my.home-assistant.io/badges/updates.svg)](https://my.home-assistant.io/redirect/updates/).

<img width="556" alt="image" src="https://github.com/user-attachments/assets/301f1b29-dfd7-4aea-9264-1f33304bcebb" />

If the metadata is correctly filled out, updates will appear. If they do not, please look at the debug log and compare the information present in the device's `ImageNotifyCommand` with the metadata in the JSON.

Devices with available updates will show as such on their device page:

<img width="265" alt="image" src="https://github.com/user-attachments/assets/d9c120bd-6185-4553-a608-eb2aa9b9bd2e" />

Devices that are already up-to-date will appear like so:

<img width="274" alt="image" src="https://github.com/user-attachments/assets/a1d97786-893f-40af-9476-91ded920f455" />

Devices for which there are no known firmware updates will be shown as "unknown":

<img width="277" alt="image" src="https://github.com/user-attachments/assets/c88f12af-94b7-45e1-8c28-80c001d5b124" />

If your index is formatted correct, your device will either be "Up-to-date" or "Update available", not "Unknown".

Please reach out if you have any questions or open a discussion on the zigpy repository directly: https://github.com/zigpy/zigpy/discussions/new?category=q-a