Zigpy loads OTA images from various manufacturers' APIs directly, with a few providers enabled by default. This list will be expanded as more providers are vetted.

Below is an example configuration that uses every provider type:

```yaml
zha:
  zigpy_config:
    ota:
      disable_default_providers: [sonoff]  # Disable the default Sonoff provider
      extra_providers:
        - type: salus
        - type: inovelli
          url: https://example.org/some-other-feed.json
          override_previous: true  # Replace the default Inovelli provider with one that uses a different URL
        - type: ikea  # Disabled by default, some updates change device functionality. A recent one bricked bulbs.
        - type: zigpy_remote # The `zigpy_remote` provider type requires a URL that points to an OTA index file
          url: https://example.org/ota.json
          manufacturer_ids: [0x1234, 0x5678]
        - type: z2m  # Disabled by default, community contributed. Points to the GitHub repository by default.
        - type: z2m
          url: https://some/other/index.json
        - type: z2m_local  # Local clone of the Z2M OTA repo
          index_file: /path/to/index.json
        - type: zigpy_local  # Look at `local_index.json` in the zigpy repo for an example
          index_file: /path/to/index.json
        - type: advanced  # !!! Please read the message below before enabling OTA updates from raw OTA files !!!
          warning: I understand I can *destroy* my devices by enabling OTA updates from
            files. Some OTA updates can be mistakenly applied to the wrong
            device, breaking it. I am consciously using this at my own risk.
          path: /path/to/folder/of/otas
```

If you want to *replace* the default OTA config instead of adding to it, use `providers` instead of `extra_providers`:

```yaml
zha:
  zigpy_config:
    ota:
      # Disable all default providers, just support this one
      providers:
        - type: ikea
```

If you want to *modify* an existing provider (change the URL, for example), add the `override_previous` key to your config entry. This will allow you to replace all earlier instances of the OTA provider with the one specified:

```yaml
zha:
  zigpy_config:
    ota:
      # Replace the default IKEA provider with the one below
      extra_providers:
        - type: ikea
          url: https://example.org/some-ikea-feed-clone.json
          override_previous: true
```

If you want to *disable* a default provider outright, you can use `disable_default_providers`:

```yaml
zha:
  zigpy_config:
    ota:
      # Keep the default OTA config but disable SONOFF
      disable_default_providers: [sonoff]
```