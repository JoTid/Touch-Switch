# Touch Switch

An ESP32 is used to evaluate the [TTP223 touch switch](https://elektro.turanis.de/html/prj280/index.html).
This ESPHome device should provide many touch options.

The easiest way is to import the content of the YAML script in [ESPHome Builder](https://esphome.io/guides/getting_started_hassio/).
And add all required **SECRET** values to the `secrets.yaml`.

Finally, you can add a device to the ESPHome integration that provides the following possibilities:
![ha_device](./docs/ha_device.png)

The "Last Touch Action" text field supports following actions:

- Short Touch
- Double Touch
- Long Touch
- Ultra Long Touch

## Prerequisites

- Successfully compile with [Python](https://www.python.org/downloads/) 3.11
- In case you build the firmware using this environment, create a **`secrets.yaml`**  file in the root folder and add the following entries, customising them to fit your home environment:

  ```yaml
  # Your private Wi-Fi SSID and password
  wifi_ssid: "MySSID"
  wifi_password: "MyPassword"
  # Your privat Variables for Touch Switch
  touch_switch_ha_api_key: "The Home Assistant API key is provided by the ESPHome Builder"
  touch_switch_ota_password: "The OTA password may be provided by the ESPHome builder"
  touch_switch_ap_password: "The AP password may be provided by the ESPHome builder"
  touch_switch_static_ip: 192.168.0.10
  touch_switch_gateway: 192.168.0.1
  touch_switch_subnet: 255.255.255.0
  ```

### TTP223 Module

The codes has been written for the following module:
![module](./docs/module.png)

## Use poetry to install required packages

1. Install [poetry](https://python-poetry.org/docs/#installing-with-the-official-installer)
1. make sure you are using python 3.11: `poetry env use "D:\devtools\Python\Python311\python.exe"`
1. install required environment: `poetry install`
1. build the project: `poetry run esphome compile ./touch-switch.yaml`

To compile and directly flash or upload the firmware to the target use:

```shell
poetry run esphome run ./touch-switch.yaml
```

## Recreating Poetry environment

Remove all environments: `poetry env remove --all`

Reinstall from Poetry's cache: `poetry install`
