# Mains Transformer AC 240V/8-12V DAT01A

[Catalogue home](Home.md) · [All accessories](Accessory-Index.md) · [Transformers](Category-Transformers.md) · [Board compatibility](Board-Accessory-Compatibility.md)

[View in shop](https://ditronix.net/products/mains-transformer-ac-240v-8-12v-dat01a)

## Product details

| Field | Details |
|---|---|
| Name | Mains Transformer AC 240V/8-12V DAT01A |
| SKU / product code | Mains-Transformer-DAT01 |
| Category | [Transformers](Category-Transformers.md) |
| Suitable for | [IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) |
| Size | 76 × 54 × 41 mm |
| Listed weight | 380 g |
| Commodity / HS code | 8504901300 |
| Country of origin | United Kingdom |
| Shop | [View in shop](https://ditronix.net/products/mains-transformer-ac-240v-8-12v-dat01a) |
| Listing status | Shop listing available |

## Overview

A Greenbrook DAT01A tapped AC transformer used as a low-voltage mains reference in the recorded energy-monitoring comparisons.

## Specifications

- 220–250 V AC listed input
- Nominal 4 / 8 / 12 V AC taps; select the tap for the board input range
- 76 × 54 × 41 mm listed dimensions
- Off-load output can exceed the nominal tap marking
- Recorded 12 V-tap baseline: 18.6 V secondary and 4.96% estimated sensing-path THD

## Product image

![Mains Transformer AC 240V/8-12V DAT01A](../assets/products/mains-transformer-ac-240v-8-12v-dat01a.png)

## Performance

![Recorded DAT01A waveform and harmonic comparisons; the calibrated 12 V-tap baseline has an estimated 4.96% sensing-path THD.](../assets/performance/DAT01A_CAL_comparison.png)

Recorded DAT01A waveform and harmonic comparisons; the calibrated 12 V-tap baseline has an estimated 4.96% sensing-path THD.

These are complete sensing-path snapshots, not certified transformer-only THD or metering-accuracy tests. See the [test conditions, limitations and full comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis).

## Compatibility and connections

The **4 V, 8 V and 12 V AC taps** work with IPEM and EPEM boards. Use the gain and calibration appropriate to the selected tap. Numeric examples below are only the recorded runs.

[IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor)

[Board and accessory compatibility matrix](Board-Accessory-Compatibility.md). Check the board's permitted sensing RMS/peak input, actual off-load output and calibration. Use the appropriate isolated source for each separately measured phase and the correct mains-primary rating. Mains connections require isolation, protection and competent installation.

## Gain settings quick reference

These are recorded IPEM S3-AI / ATM90E36A examples. Calibrate your own transformer, board and channels against a reference meter. PGA is the analogue gain multiplier. The final column is Ugain A divided by the 52800 reset value; it is not the transformer voltage ratio or a universal software voltage multiplier. Do not copy the values unchanged to other IPEM or EPEM hardware.

| Secondary tap | PGA multiplier | Ugain A / B / C | A / default 52800 |
|---|---|---|---:|
| 4 V | 2x | 59507 / 59943 / 59916 | 1.1270 |
| 4 V | 4x | 29999 / 30237 / 30224 | 0.5682 |
| 8 V | Not recorded | Compatible tap; calibrate your own setup | Not recorded |
| 12 V (CAL baseline) | 1x | 39638 / 39909 / 39898 | 0.7507 |
| 12 V (switched setup) | 1x | 39405 / 39676 / 39662 | 0.7463 |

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
