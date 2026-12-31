# Mains DIN Transformer AC 240V/8-12-24V 8W

[Catalogue home](Home.md) · [All accessories](Accessory-Index.md) · [Transformers](Category-Transformers.md) · [Board compatibility](Board-Accessory-Compatibility.md)

[View in shop](https://ditronix.net/products/mains-din-transformer-ac-240v-8-12-24v-8w)

## Product details

| Field | Details |
|---|---|
| Name | Mains DIN Transformer AC 240V/8-12-24V 8W |
| SKU / product code | Mains-DIN-Transformer-ABTR |
| Category | [Transformers](Category-Transformers.md) |
| Suitable for | [IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) |
| Size | 35.5 × 86 × 68 mm |
| Listed weight | 380 g |
| Commodity / HS code | 8504901300 |
| Country of origin | United Kingdom |
| Shop | [View in shop](https://ditronix.net/products/mains-din-transformer-ac-240v-8-12-24v-8w) |
| Listing status | Shop listing available |

## Overview

A FuseBox ABTR DIN transformer with selectable low-voltage AC taps for a compatible mains-sensing circuit.

## Specifications

- 220–250 V AC listed input; 8 W maximum listed rating
- Nominal 8 V / 1 A, 12 V / 0.67 A and 24 V / 0.33 A taps
- 35.5 × 86 × 68 mm; cable capacity up to 4 mm² listed
- Recorded 8 V and 12 V taps: 5.16% and 5.38% estimated sensing-path THD
- Use the tested 8 V or 12 V AC taps with IPEM and EPEM boards; the 24 V tap is unsuitable for all of these boards

## Product image

![Mains DIN Transformer AC 240V/8-12-24V 8W](../assets/products/mains-din-transformer-ac-240v-8-12-24v-8w.png)

## Performance

![Recorded FuseBox ABTR nominal 8 V and 12 V tap comparisons; estimated THD 5.16% and 5.38%, respectively.](../assets/performance/FUSEBOX_ABTR_both_taps_comparison.png)

Recorded FuseBox ABTR nominal 8 V and 12 V tap comparisons; estimated THD 5.16% and 5.38%, respectively.

These are complete sensing-path snapshots, not certified transformer-only THD or metering-accuracy tests. See the [test conditions, limitations and full comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis).

## Compatibility and connections

### Do not use the 24 V tap

Use the **8 V AC or 12 V AC tap** with all IPEM and EPEM boards. **Do not connect the 24 V AC tap**: it can damage the board. Damage caused by using the 24 V tap is not covered by warranty.

[IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor)

[Board and accessory compatibility matrix](Board-Accessory-Compatibility.md). Check the board's permitted sensing RMS/peak input, actual off-load output and calibration. Use the appropriate isolated source for each separately measured phase and the correct mains-primary rating. Mains connections require isolation, protection and competent installation.

## Gain settings quick reference

These are recorded IPEM S3-AI / ATM90E36A examples. Calibrate your own transformer, board and channels against a reference meter. PGA is the analogue gain multiplier. The final column is Ugain A divided by the 52800 reset value; it is not the transformer voltage ratio or a universal software voltage multiplier. Do not copy the values unchanged to other IPEM or EPEM hardware.

| Secondary tap | PGA multiplier | Ugain A / B / C | A / default 52800 |
|---|---|---|---:|
| 8 V | 1x | 63558 / 63957 / 63910 | 1.2038 |
| 12 V | 1x | 45015 / 45317 / 45310 | 0.8526 |
| 24 V | DO NOT USE | Unsuitable for all IPEM / EPEM boards | Not applicable |

[Gain settings and calibration in the transformer analysis](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#gain-settings-and-calibration).

## Related guides

- [Transformer analysis and measured THD](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis)
- [Transformer catalogue](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Voltage-Transformers)
- [Voltage sensing and input limits](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Voltage-Sense-Input)
- [Catalogue information and template](Catalogue-Guide.md)

| Board | Repository | Wiki |
|---|---|---|
| IPEM | [GitHub](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/wiki) |
| IPEM PiHat | [GitHub](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki) |
| IPEM Plus | [GitHub](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki) |
| IPEM SIX | [GitHub](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki) |
| IPEM S3-AI | [GitHub](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki) |
| IPEM NB-IoT | [GitHub](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki) |
| EPEM | [GitHub](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) | [Wiki](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki) |

---

Product details reviewed 31 December 2026. Listed weight and customs fields reproduce the shop record; [source and measurement notes](Catalogue-Guide.md).

DitroniX.net
