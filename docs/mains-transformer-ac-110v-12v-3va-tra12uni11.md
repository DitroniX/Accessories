# Mains Transformer AC 110V/12V 3VA TRA12UNI11

[Catalogue home](Home.md) · [All accessories](Accessory-Index.md) · [Transformers](Category-Transformers.md) · [Board compatibility](Board-Accessory-Compatibility.md)

[View in shop](https://ditronix.net/products/mains-transformer-ac-110v-12v-3va-tra12uni11)

## Product details

| Field | Details |
|---|---|
| Name | Mains Transformer AC 110V/12V 3VA TRA12UNI11 |
| Manufacturer | CAREL |
| Calculated nominal secondary current | 250 mA (3 VA / 12 V AC) |
| SKU / product code | Mains-Transformer-TRA12UNI11 |
| Category | [Transformers](Category-Transformers.md) |
| Suitable for | [IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) |
| Size | 58 × 47 × 33 mm |
| Listed weight | 200 g |
| Commodity / HS code | 8504901300 |
| Country of origin | Italy |
| Shop | [View in shop](https://ditronix.net/products/mains-transformer-ac-110v-12v-3va-tra12uni11) |
| Listing status | Shop listing available |

## Overview

The 110 V primary model in the PMA transformer family. This version is available through the shop but has not been bench-tested in the comparison series.

## Specifications

- Manufacturer: CAREL
- Calculated nominal secondary current: 3 VA / 12 V AC = 0.25 A (250 mA). Use the nominal secondary rating, not the measured off-load voltage.

- 110 V AC primary; 3 VA; 50/60 Hz listed family
- Catalogue secondary 12 V nominal; photographed label states 11.2 V
- 58 × 47 × 33 mm; approximately 200 g
- Chassis mounting; IP20 listed
- Output specification and bench performance await confirmation

## Product image

![Mains Transformer AC 110V/12V 3VA TRA12UNI11](../assets/products/mains-transformer-ac-110v-12v-3va-tra12uni11.png)

## Performance

No waveform or THD result is assigned to this untested 110 V model. The 240 V model's measured result is not transferred to it. [Transformer comparison](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-pma).

## Compatibility and connections

[IPEM](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor) · [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) · [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) · [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) · [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) · [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) · [EPEM](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor)

[Board and accessory compatibility matrix](Board-Accessory-Compatibility.md). Check the board's permitted sensing RMS/peak input, actual off-load output and calibration. Use the appropriate isolated source for each separately measured phase and the correct mains-primary rating. Mains connections require isolation, protection and competent installation.

## Gain settings quick reference

These are recorded IPEM S3-AI / ATM90E36A examples. Calibrate your own transformer, board and channels against a reference meter. PGA is the analogue gain multiplier. The final column is Ugain A divided by the 52800 reset value; it is not the transformer voltage ratio or a universal software voltage multiplier. Do not copy the values unchanged to other IPEM or EPEM hardware.

| Secondary tap | PGA multiplier | Ugain A / B / C | A / default 52800 |
|---|---|---|---:|
| 12 V catalogue / 11.2 V label | Not recorded | 110 V primary model; no measured gain example | Not recorded |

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

