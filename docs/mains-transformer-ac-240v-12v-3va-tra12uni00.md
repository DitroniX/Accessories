# Mains Transformer AC 240V/12V 3VA TRA12UNI00

[Catalogue home](Home.md) · [All accessories](Accessory-Index.md) · [Transformers](Category-Transformers.md) · [Board compatibility](Board-Accessory-Compatibility.md)

[View in shop](https://ditronix.net/products/mains-transformer-ac-240v-12v-3va-tra12uni00)

## Product details

| Field | Details |
|---|---|
| Name | Mains Transformer AC 240V/12V 3VA TRA12UNI00 |
| Manufacturer | CAREL |
| Calculated nominal secondary current | 250 mA (3 VA / 12 V AC) |
| SKU / product code | Mains-Transformer-TRA12UNI00 |
| Category | [Transformers](Category-Transformers.md) |
| Suitable for | [IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) |
| Size | 58 × 47 × 33 mm |
| Listed weight | 200 g |
| Commodity / HS code | 8504901300 |
| Country of origin | Italy |
| Shop | [View in shop](https://ditronix.net/products/mains-transformer-ac-240v-12v-3va-tra12uni00) |
| Listing status | Shop listing available |

## Overview

A compact encapsulated PMA transformer for a compatible AC voltage-sensing circuit, with the lowest recorded THD estimate in the current transformer comparison.

## Specifications

- Manufacturer: CAREL
- Calculated nominal secondary current: 3 VA / 12 V AC = 0.25 A (250 mA). Use the nominal secondary rating, not the measured off-load voltage.

- 240 V AC primary; nominal 12 V AC secondary; 3 VA
- 50/60 Hz rated family; this bench capture uses 50 Hz
- 58 × 47 × 33 mm; approximately 200 g
- Resin encapsulated; chassis mounting; IP20 listed
- Recorded secondary 14.03 V at DMM 243.32 V; estimated sensing-path THD 3.76%

## Product image

![Mains Transformer AC 240V/12V 3VA TRA12UNI00](../assets/products/mains-transformer-ac-240v-12v-3va-tra12uni00.png)

## Performance

![PMA versus the DAT01A baseline: recorded voltage waveform and harmonic estimates. PMA V1 estimate 3.76%, at 243.32 V primary / 14.03 V secondary, 50 Hz.](../assets/performance/PMA_TRA12UNI00_comparison.png)

PMA versus the DAT01A baseline: recorded voltage waveform and harmonic estimates. PMA V1 estimate 3.76%, at 243.32 V primary / 14.03 V secondary, 50 Hz.

These are complete sensing-path snapshots, not certified transformer-only THD or metering-accuracy tests. See the [test conditions, limitations and full comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis).

## Compatibility and connections

[IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor)

[Board and accessory compatibility matrix](Board-Accessory-Compatibility.md). Check the board's permitted sensing RMS/peak input, actual off-load output and calibration. Use the appropriate isolated source for each separately measured phase and the correct mains-primary rating. Mains connections require isolation, protection and competent installation.

## Gain settings quick reference

These are recorded IPEM S3-AI / ATM90E36A examples. Calibrate your own transformer, board and channels against a reference meter. PGA is the analogue gain multiplier. The final column is Ugain A divided by the 52800 reset value; it is not the transformer voltage ratio or a universal software voltage multiplier. Do not copy the values unchanged to other IPEM or EPEM hardware.

| Secondary tap | PGA multiplier | Ugain A / B / C | A / default 52800 |
|---|---|---|---:|
| 12 V nominal | 1x | 53645 / 53988 / 53952 | 1.0160 |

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

