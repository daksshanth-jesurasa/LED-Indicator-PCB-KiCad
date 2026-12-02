# 5V LED Indicator PCB – KiCad

## Project Overview

This project demonstrates the design and digital verification of a 5V LED indicator printed circuit board (PCB) using KiCad 10.0.

The objective was to develop practical experience in electronics hardware design, schematic capture, PCB layout, component selection, design verification and manufacturing file preparation.

**Project status:** Digital design and verification completed. Physical manufacturing and hardware testing are pending.

## 3D PCB Model

![3D PCB Model](Screenshots/04_3D_View_Angled.png)

## Technical Specifications

| Parameter | Specification |
|---|---|
| Input voltage | 5V DC |
| Current-limiting resistor | 330 ohms |
| LED | Red, 5 mm |
| Estimated LED current | 9.1 mA |
| Input connector | 2-pin, 2.54 mm |
| Component technology | Through-hole |
| PCB routing | Front copper |
| Number of components | 3 |
| Number of nets | 3 |
| Number of pads | 6 |
| Number of vias | 0 |
| Design software | KiCad 10.0 |

## Circuit Working Principle

The circuit uses a 5V DC power supply, a 330-ohm current-limiting resistor and a red LED connected in series.

The resistor limits the current flowing through the LED.

### LED Current Calculation

Using Ohm's law:

I = (Vs - Vf) / R

Assuming a typical LED forward voltage of 2V:

I = (5 - 2) / 330

I = 0.00909 A

**Estimated LED current = 9.1 mA**

This is a theoretical calculation, not a measured hardware result.

## Schematic Design

The schematic includes the power input connector, current-limiting resistor, LED, ground connection and power flags.

![Schematic Design](Screenshots/01_Schematic.png)

## PCB Layout

The PCB layout was developed using through-hole component footprints, a rectangular board outline and front copper routing.

All required electrical connections were routed successfully.

![PCB Layout](Screenshots/02_PCB_Layout.png)

## 3D Visualisation

The KiCad 3D Viewer was used to inspect component placement, orientation and overall board appearance.

![Top View](Screenshots/03_3D_View_Top.png)

## Design Verification

Electrical Rules Check (ERC) and Design Rules Check (DRC) were performed to identify electrical connectivity and PCB layout issues.

| Verification parameter | Result |
|---|---:|
| ERC errors | 0 |
| ERC warnings | 0 |
| DRC errors | 0 |
| DRC warnings | 0 |
| Unconnected items | 0 |
| Schematic parity differences | 0 |
| Ignored ERC tests | 3 |
| Ignored DRC tests | 2 |

All enabled checks passed. The remaining ignored tests were reviewed.

### Electrical Rules Check

![ERC Results](Screenshots/07_Final_ERC.png)

### Design Rules Check

![DRC Results](Screenshots/08_Final_DRC.png)

## Manufacturing File Preparation

Gerber and Excellon drill files were generated for the PCB.

The exported files include copper layers, solder mask layers, silkscreen layers, the board outline and drill information.

![Gerber Viewer](Screenshots/05_Gerber_Viewer.png)

### Drill Alignment Verification

All six plated through-hole drill positions were visually inspected against their corresponding copper pads.

![Drill Alignment](Screenshots/09_Drill_Alignment.png)

Manufacturer-specific design requirements and physical component dimensions must be confirmed before fabrication.

## Bill of Materials

| Reference | Component | Value | Quantity |
|---|---|---|---:|
| J1 | Power input connector | 2-pin, 2.54 mm | 1 |
| R1 | Resistor | 330 ohms | 1 |
| D1 | Red LED | 5 mm | 1 |

![Bill of Materials](Screenshots/06_BOM.png)

[Download BOM CSV](Documentation/LED_Indicator_PCB_BOM.csv)

## Repository Structure

- [KiCad_Design](KiCad_Design/) - Schematic, PCB and project files.
- [Gerber](Gerber/) - Gerber and drill manufacturing files.
- [Screenshots](Screenshots/) - Design and verification evidence.
- [Documentation](Documentation/) - Engineering report and BOM.

## Engineering Skills Demonstrated

- Electronic circuit design
- Component and footprint selection
- Schematic capture
- PCB component placement
- Copper track routing
- Electrical Rules Check
- Design Rules Check
- Schematic and PCB consistency verification
- Gerber and drill file generation
- Manufacturing file inspection
- Bill of Materials preparation
- Technical documentation

## Project Report

The engineering portfolio report contains detailed project information, theoretical calculations, design screenshots and verification results.

[View Engineering Project Report](Documentation/)

## Future Improvements

- Verify physical component dimensions.
- Confirm PCB manufacturer design requirements.
- Manufacture the PCB.
- Assemble and solder the components.
- Measure LED voltage and current.
- Compare experimental results with theoretical calculations.

## Author

**Jesurasa Daksshanth**

MSc Electronic and Electrical Engineering - Distinction

University of Chester, United Kingdom

Areas of interest: Electronics Hardware, PCB Design, Embedded Systems and IoT.

[LinkedIn Profile](https://www.linkedin.com/in/daksshanth-jesurasa-6634602b6)
