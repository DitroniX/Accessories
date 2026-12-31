# DS18B20 external temperature probe

[Catalogue home](Home.md) · [All accessories](Accessory-Index.md) · [Temperature sensors](Category-Temperature-sensors.md) · [Board compatibility](Board-Accessory-Compatibility.md)

No shop listing mapped

## Product details

| Field | Details |
|---|---|
| Name | DS18B20 external temperature probe |
| SKU / product code | Not assigned in the current shop catalogue |
| Category | [Temperature sensors](Category-Temperature-sensors.md) |
| Suitable for | [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [CWX](https://github.com/DitroniX/CWX-Compact-Weather-Station) · [AQIX](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station) · [AQIL](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station) |
| Size | Probe and cable dimensions not recorded |
| Listed weight | Not recorded |
| Commodity / HS code | Not recorded |
| Country of origin | Not recorded |
| Shop | No shop listing mapped |
| Listing status | Source-folder reference — no shop listing mapped |

## Overview

A stainless-cased digital temperature probe for a compatible 1-Wire interface. More than one sensor can share the bus when each device is identified and the wiring is appropriate.

## Specifications

- DS18B20 identified in the retained product graphic
- 1-Wire digital data interface; each device has a unique address
- Use a suitable pull-up and the documented board supply voltage
- Confirm the sensor identity and lead functions before connection; cable colours alone are not sufficient

## Product image

![DS18B20 external temperature probe](../assets/products/ds18b20-external-temperature-probe.png)

## Performance

No probe-specific calibration trace is retained. The graphic describes the sensor family; verify the assembled probe over the temperatures required by the application.

## Compatibility and connections

[IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [CWX](https://github.com/DitroniX/CWX-Compact-Weather-Station) · [AQIX](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station) · [AQIL](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station)

[Board and accessory compatibility matrix](Board-Accessory-Compatibility.md). Use a documented 1-Wire-capable GPIO, suitable supply and pull-up, plus firmware that supports the sensor. Check lead functions and sensor address; this is not an I2C probe.

## Related guides

- [1-Wire on IPEM S3-AI](https://docs.ditronix.net/projects/ipem-s3-ai/OneWire)
- [Catalogue information and template](Catalogue-Guide.md)

| Board | Repository | Wiki |
|---|---|---|
| IPEM S3-AI | [GitHub](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki) |
| CWX | [GitHub](https://github.com/DitroniX/CWX-Compact-Weather-Station) | [Wiki](https://github.com/DitroniX/CWX-Compact-Weather-Station/wiki) |
| AQIX | [GitHub](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station) | [Wiki](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station/wiki) |
| AQIL | [GitHub](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station) | [Wiki](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki) |

**Detail to confirm:** The source filename says DS18S20 but the graphic identifies DS18B20 and labels data as SDA. Treat that as 1-Wire data, not I2C; no shop SKU, price, commodity code or product-specific calibration is available.

---

Product details reviewed 31 December 2026. Listed weight and customs fields reproduce the shop record; [source and measurement notes](Catalogue-Guide.md).

DitroniX.net
