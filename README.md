# Touch Switch

An ESP32 is used to evaluate the [TTP223 touch switch](https://elektro.turanis.de/html/prj280/index.html).
This ESPHome device should provide many touch options.

The easiest way is to import the content of the YAML script in [ESPHome Builder](https://esphome.io/guides/getting_started_hassio/).
And add all required **SECRET** values to the `secrets.yaml`.

Finally, you can add a device to the ESPHome integration that provides the following possibilities:
![ha_device](./docs/ha_device.png)

The "Last Touch Action" text field supports following actions:

* Short Touch
* Double Touch
* Long Touch
* Ultra Long Touch

## Prerequisites

### TTP223 Module

The codes has been written for the following module:
![module](./docs/module.png)

### To build Targen on Host

Python wih `esphome` installed globally:

```shell
pip install esphome
```

## Check configuration and run build

```shell
esphome config ./touch-switch.yaml
```

```shell
esphome run ./touch-switch.yaml
```
