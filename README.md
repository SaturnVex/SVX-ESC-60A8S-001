<p align="center"><strong>SATURNVEX · MOTOR DRIVE</strong></p>

<!-- Full-width cover image; GitHub constrains content to the README panel width. -->
<p align="center"><img src="assets/images/SVX-ESC-60A8S-001-Cover.jpg" width="100%" alt="SVX-ESC-60A8S-001 ESC 8S / 60 A Power Stage overview and features"></p>

# SVX-ESC-60A8S — ESC 8S / 60 A Power Stage

*SaturnVex™ — embedded hardware, firmware and Edge AI platforms*

A three-phase BLDC / PMSM inverter power stage for 8S battery systems. It carries six MOSFETs, a smart gate driver with SPI configuration, three low-side shunts for FOC current feedback and voltage sensing for the DC bus and each phase. All control and sense signals are brought out on two 2 × 7 headers, so the board pairs with an external MCU controller running the FOC firmware.

This is a power-stage board: it has no MCU and no firmware of its own. The repository contains the feature list, the real product photographs and the mechanical CAD data.

## Product photographs

<p align="center">
  <img src="assets/images/SVX-ESC-60A8S-001-Photo-1.jpg" width="48%" alt="SVX-ESC-60A8S-001 real product photo, component side">
  <img src="assets/images/SVX-ESC-60A8S-001-Photo-2.jpg" width="48%" alt="SVX-ESC-60A8S-001 real product photo, bus-capacitor side">
</p>

## Product specifications

| Item | Specification |
|---|---|
| Product code | `SVX-ESC-60A8S-001` |
| Product category | Three-phase BLDC / PMSM ESC power stage |
| Design target | 8S battery, 60 A continuous (design rating) |
| Power MOSFETs | 6 × Infineon IAUCN08S7N019T, 80 V, R<sub>DS(on)</sub> ≤ 1.94 mΩ at V<sub>GS</sub> = 10 V |
| Gate driver | 6 – 60 V operating range, SPI, 6x / 3x / 1x PWM modes, three current-sense amplifiers, integrated 600 mA buck |
| Current sensing | 3 × 0.5 mΩ low-side shunts |
| Voltage sensing | DC bus (VSENBUS) and three phase voltages (VSENA/B/C) |
| DC bus | 2 × 1000 µF / 100 V bulk capacitors, local ceramic decoupling, 5.0SMDJ48A TVS clamp |
| Logic supply | 3.3 V from the driver buck regulator |
| Controller interface | H6 (2 × 7): INHx / INLx, SDO / SDI / SCLK / SCS_GAIN, ENABLE, 3V3, PGND · H5 (2 × 7): ISENA/B/C, VSENBUS, VSENA/B/C, FAULT, CAL, LED, supply |
| Power connections | BAT+ / BAT− and MA / MB / MC solder pads |
| Protection (driver) | MOSFET V<sub>DS</sub> and shunt over-current, supply / charge-pump undervoltage, gate fault, over-temperature; fault reported on nFAULT and SPI |
| Board | 48.5 × 51.5 mm, 6-layer PCB |

## Documentation

| Resource | File |
|---|---|
| **Product feature list** | [Open PDF](docs/SaturnVex_SVX-ESC-60A8S-001_Feature_List_EN.pdf) |
| **Product photographs** | [Component side](assets/images/SVX-ESC-60A8S-001-Photo-1.jpg) · [Bus-capacitor side](assets/images/SVX-ESC-60A8S-001-Photo-2.jpg) |
| **Mechanical CAD (48.5 × 51.5 mm)** | [CAD files / STEP](cad/README.md) |
| **Download all available documentation and CAD** | [Download complete package](downloads/SVX-ESC-60A8S-001_Complete_Resources.zip) |


## CAD data

**Nominal PCB dimensions: 48.5 × 51.5 mm.** Download the original [STEP model](cad/SVX_ESC_60A8S_001.step) for mechanical integration.

<p align="center"><img src="cad/SVX_ESC_60A8S_001_CAD_3D_View.jpg" width="50%" alt="SVX-ESC-60A8S-001 mechanical CAD rendering"></p>

## Complete download

[**Download the feature list, STEP CAD, cover image and product photographs**](downloads/SVX-ESC-60A8S-001_Complete_Resources.zip).

You can alternatively use **Code → Download ZIP** in GitHub to download the repository.

## Notes

- “8S / 60 A” is the design target. Continuous current, thermal behaviour and bus over-voltage margins must be verified in the complete system before they are quoted as ratings.
- The gate driver has no DC-bus over-voltage shutdown: the controller firmware must limit regenerative braking using the bus-voltage measurement, coordinated with the battery / BMS limits.
- Hold all PWM inputs low before driving ENABLE low, and configure over-current protection for latched shutdown.

---
© 2026 **SaturnVex™** · [www.saturnvex.com](https://www.saturnvex.com)
