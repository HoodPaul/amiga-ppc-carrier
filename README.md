# Amiga PPC Carrier · Rev 1.0

A four-layer, 32-bit PCI carrier for the **Motorola / Emerson PRPMC8005E-1259** PowerPC module. The target system is an Amiga 4000D with a BFG9060, Elbox Mediator PCI 4000 MK-IV interface, 4000Di 3V busboard and Radeon 9250.

> [!WARNING]
> **Active development · Rev 1.0 is an untested prototype**
>
> We are still working on this carrier. We have yet to build it, check the module and bracket fit, or test power, cooling and PCI timing in the A4000D. The design and parts list may change.
>
> **Use these files for review and quotations only.** Please wait for hardware test results before ordering boards or connecting hardware. See the [review checklist](REVIEW.md) and [safety notice](DISCLAIMER.md).

**Hobbyist project. Build and use at your own risk.** We developed the design with AI assistance under human guidance. Check the files independently before manufacturing or assembly.

**LK1 on a new board.** Leave the copper bridge above PCI contact B16 intact. Fit no component and apply no paste. The bridge carries the PCI clock directly to J11 pin 13.

**If LK1 has been cut**, disconnect power and remove the carrier and PrPMC. To restore the original clock path, solder **one 0 Ω 0603 (1608 metric) resistor** across the two LK1 pads. Check continuity from B16 to J11 pin 13 and check for shorts before reconnecting power. The resistor is for repair only. The 46-part BOM is unchanged.

[**1:1 bracket and PrPMC fit check (PDF)**](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) · [Download the Rev 1.0 project](Amiga-PPC-v1.0.zip) · [LK1 close-up](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-LK1.pdf) · [Fabrication drawing](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-Prototype-Plan.pdf) · [Review checklist](REVIEW.md)

![Front of the Rev 1.0 panel with the LK1 rework pads and detachable fan plate](https://raw.githubusercontent.com/HoodPaul/amiga-ppc-carrier/932c4c45e43d03829af5f4dc96ec9ff29648b9b4/Amiga-PPC-v1.0/Reference/Front.png)

## Current files

The [Amiga-PPC-v1.0](Amiga-PPC-v1.0/) folder contains the current design. The project ZIP contains the same files, including the Gerber ZIP for quotations.

| Task | Files |
| --- | --- |
| Check the bracket and PrPMC | Print pages 1–4 of the [fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Check both 50 mm bars on each sheet. Enter the measurements in the PDF or on paper. Page 5 compares the published silkscreen with two proposed alternatives. See [fixing coordinates](Amiga-PPC-v1.0/Reference/Hardware-pads.csv). |
| Edit the design | Extract the project and open [Amiga-PPC.kicad_pro](Amiga-PPC-v1.0/KiCad/Amiga-PPC.kicad_pro) in KiCad 10. Keep the local footprints, symbols and models together. |
| Review the circuit | [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Pin map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) · [Track lengths](Amiga-PPC-v1.0/Reference/Route-lengths.csv) · [Layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf) |
| Assemble a prototype | [BOM](Amiga-PPC-v1.0/Assembly/BOM.csv) · [Silkscreen](Amiga-PPC-v1.0/Reference/Silkscreen.pdf) · [Placement notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt) · [Hardware](Amiga-PPC-v1.0/Assembly/Hardware-for-two.csv) |
| Check the parts for two boards | The [Mouser](Amiga-PPC-v1.0/Assembly/Mouser-two-carriers.csv) and [DigiKey](Amiga-PPC-v1.0/Assembly/DigiKey-two-carriers.csv) lists are alternatives for the same 14 lines. All 46 placements per board are covered. |
| Obtain a bare-board quotation | Use the [Gerbers and drills](Amiga-PPC-v1.0/Amiga-PPC-v1.0-Gerbers.zip), [drawing on page 1](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-Prototype-Plan.pdf#page=1) and [fabricator notes](Amiga-PPC-v1.0/Fabricator-notes.txt) together. Manufacture is on hold. |
| Verify the download | [File guide](Amiga-PPC-v1.0/README.md) · [LK1 comparison](Amiga-PPC-v1.0/Checks/LK1-comparison.txt) · [SHA-256 checksums](Amiga-PPC-v1.0/SHA256SUMS.txt) |

## Layout and routing

- CLK runs directly from B16 to J11 pin 13 on the front layer. The **113.873 mm** path has no vias. LK1 leaves the clock voltage unchanged. Both the clock and ordinary bus routes exceed the project's PCI length references. The Mediator clock level and timing still need checking.
- The link centre lies 2.15 mm inside the nominal PrPMC outline. Disconnect power and remove the carrier and module before rework. See the [link detail](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-LK1.pdf).
- The fan centre is X65, Y52.5 mm. The four plate fixings form a 70.75 × 46 mm rectangle. ACK64# and REQ64# run inside the lower right fixing, each 1.525 mm from its copper ring.
- Detach the 52 × 76.75 mm plate from the 214 × 100 mm panel. Viewed from the front, turn it 90° anticlockwise and fit it behind the carrier with the opening towards the bracket.

## Power and cooling

J2 supplies the module from the host PSU. The **12 V** lead feeds F1 and the Murata U1 converter. Its **3.3 V** output feeds J12. The slot provides PCI signalling voltage (VIO). The fixed slot 3.3 V rail remains separate from the module supply. Ground is common.

All six pads carry just their TP numbers. Use the [test point sheet](Amiga-PPC-v1.0/Checks/Test-points.csv) to record readings.

| Side | Test points |
| --- | --- |
| Front, near F1 | TP1 is the fused +12 V rail. TP2 is the auxiliary +5 V input. |
| Front, near the converter | TP3 is the local +3.3 V rail. TP4 is ground. |
| Rear, near J12 | TP5 is the same +3.3 V rail at the module connector. TP6 is ground. |

| Header | Feed | Fan option |
| --- | --- | --- |
| J5 | J2 pin 1, +5 V via F2 | Sunon MF40060V2-1000U-A99, 6.5 mm thick, with 0.8 mm plate spacers |
| J6 | J2 pin 4, +12 V via F1 and F3 | Optional Noctua NF-A4x10 FLX for the top slot, subject to clearance checks |

Fit both headers. Use the one matching the fan voltage. Both accept a two-pin JST XH plug at 2.50 mm pitch. Pin 1 is ground and pin 2 is positive. Verify the actual lead polarity. See the [fan fit checks](REVIEW.md#fan-options) before changing the spacers.

![Rear of the Rev 1.0 panel before separating the fan plate](https://raw.githubusercontent.com/HoodPaul/amiga-ppc-carrier/932c4c45e43d03829af5f4dc96ec9ff29648b9b4/Amiga-PPC-v1.0/Reference/Rear.png)

## Earlier studies

The [pre-LK1 snapshot](https://github.com/HoodPaul/amiga-ppc-carrier/tree/9b9804771e92d74042eca8a6a73c97bfe7717a22) retains the earlier board layouts, LSI bracket studies, drawings and parts lists. Use the files above for Rev 1.0. The [review checklist](REVIEW.md) links to the original electrical analysis.

## Reproduction

You may make this board or have it made for **personal and non-commercial use only**. We charge no licence fee. Please [contact us](https://ukcomputing.co.uk/contact-us/) for permission before selling boards or kits or making any other commercial use of the design. See the [reproduction terms](NOTICE.md#permission-to-reproduce).

## Attribution

Project collaboration: **Paul, UK Computing Limited; Jon, JMC Electronics; and AI assistance through Codex**. The collaborators ask that the UK Computing and JMC artwork remains in its existing positions on shared versions and manufactured boards derived from this design, with the project and template credits retained. See [attribution and supplied artwork](NOTICE.md).

## Related projects

- [A4000D build diary](https://hoodpaul.github.io/amiga-builds/builds/a4000d.html) · Follow the Mediator build this carrier is intended for.
- [Amiga 4000D IDE expansion](https://github.com/HoodPaul/amiga-4000d-ide-expansion) · Add two IDE headers and retain the floppy connection in the same desktop build.
- [Amiga 72-pin FPM SIMM (1M×16)](https://github.com/HoodPaul/amiga-72pin-fpm-simm-1mx16) · Compare 4 MB and 8 MB SIMMs for the A4000 motherboard.
- [Amiga case fittings](https://github.com/HoodPaul/amiga-3d-prints) · Find drive trays, port brackets and mounting parts for the A4000D.

[Browse all our public Amiga projects on GitHub](https://github.com/search?q=user%3AHoodPaul+topic%3Aamiga+fork%3Atrue+is%3Apublic&type=repositories)
