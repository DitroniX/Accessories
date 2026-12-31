# Shared interfaces and accessory selection

[Catalogue home](Home.md) · [All accessories](Accessory-Index.md) · [Board compatibility](Board-Accessory-Compatibility.md)

## 12-way expansion looms

- Choose JST SH 1.0 mm pitch, the correct pin count and the documented pin-to-pin wiring.
- A 12-way to 12-way loom connects matching headers; a 12-way open loom supports a custom endpoint.
- Expansion headers can carry supply, I2C, buttons, LEDs and USB-related signals. Use the exact board/peripheral drawing; do not assume every revision has the same assignments.

## 6-way SPI looms

- The matching 6-way JST SH loom carries the documented SPI/peripheral connection.
- Check chip-select assignment, supply level and shared-bus use before adding a device.
- Open-ended leads need a verified pinout and insulation appropriate to the application.

## RTC battery backup

- A DS3231 or other battery-backed RTC identifies a use for backup power, not the connector specification.
- Check battery input voltage, polarity, connector pitch and whether the board has any charging arrangement.
- Use a non-rechargeable CR2032 only where the circuit supports it. The switched holder is not a main board power supply.

## Antenna connections

- Check MHF1 / U.FL, MHF3 and MHF4 at the actual radio module; these are different mating sizes.
- Check SMA versus RP-SMA as well as connector sex. Do not force a connection.
- Match the antenna band to the radio and its configured operating region.
- Active GNSS antennas need the correct receiver port and DC bias. They are not Wi-Fi antennas.
- Matching/VSWR plots are useful evidence, but do not measure radiation pattern, efficiency or end-to-end range.

## 1-Wire temperature probes

- Use a documented 1-Wire GPIO, supply and pull-up with firmware support.
- Multiple probes can share a suitable bus; identify them by their individual device addresses.
- Confirm probe model and lead functions. The retained legacy illustration's SDA wording refers to its data lead, not an I2C interface.

## Enclosures and mains-sensing accessories

- Check board outline, mounting holes, terminal apertures, panel format and cable clearance.
- Check actual transformer off-load output against the monitor input limits and calibrate the installation.
- Isolate supplies before changing connections. Mains protection and safe installation are required independently of the choice of enclosure or firmware.

DitroniX.net
