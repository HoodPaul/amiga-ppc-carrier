# Amiga PPC Carrier v1.0

A four-layer, 32-bit PCI carrier for the **Motorola / Emerson PRPMC8005E-1259** PowerPC module. The target system is an Amiga 4000D with a BFG9060, Elbox Mediator PCI 4000 MK-IV interface, 4000Di 3V busboard and Radeon 9250.

> [!WARNING]
> **Active development · Rev 1.0 is an untested prototype**
>
> We are still working on this carrier. We have yet to build it, check the module and bracket fit, or test power, cooling and PCI timing in the A4000D. The design and parts list may change.
>
> **Use these files for review and quotations only.** Please wait for hardware test results before ordering boards or connecting hardware. See the [review checklist](REVIEW.md) and [safety notice](DISCLAIMER.md).

**Hobbyist project. Build and use at your own risk.** We developed the design with AI assistance under human guidance. Check the files independently before manufacturing or assembly.

**28 December 2026** · We approved the S1 silkscreen for the first prototype. The next step is to check the PRPMC8005E-1259 and LSI 9300-16i bracket against the full-size template.

[Download the Rev 1.0 review files](Amiga-PPC-v1.0.zip) · [Silkscreen proof](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-S1-Silkscreen.pdf) · [Review checklist](REVIEW.md) · [Electrical review](Amiga-PPC-v1.0/Amiga-PPC-Rev0.19-W4-Electrical-Review.pdf) · [Fit template](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-Prototype-Plan.pdf)

![Front silkscreen of the Rev 1.0 carrier and detachable plate](Amiga-PPC-v1.0/Reference/Front.png)

All **46 fitted components** have a reference and a value, part number or function on their assembly side. The [component list](Amiga-PPC-v1.0/Assembly/Silkscreen.csv) matches the 33 front and 13 rear positions to the BOM. The small 0603 values sit beside their pads. The large sockets and converter carry their part numbers inside the outlines.

## Start here

| For this task | Use these files |
| --- | --- |
| Review the circuit | [P1 schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf), [pin map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) and [trace lengths](Amiga-PPC-v1.0/Reference/Route-lengths.csv). Read pages 5 and 6 of the W4 electrical review first. |
| Check physical fit | Print **page 2** of the [P1 plan](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-Prototype-Plan.pdf) on landscape A4 at actual size. Check both 50 mm scales. Compare with the [fixing coordinates](Amiga-PPC-v1.0/Reference/Hardware-pads.csv). |
| Open the editable design | Extract the [v1.0 pack](Amiga-PPC-v1.0.zip) and open [Amiga-PPC.kicad_pro](Amiga-PPC-v1.0/KiCad/Amiga-PPC.kicad_pro) in KiCad 10 with its standard libraries. Keep the local libraries and models together. |
| Check parts for two carriers | [BOM](Amiga-PPC-v1.0/Assembly/BOM.csv), [Mouser](Amiga-PPC-v1.0/Assembly/Mouser-two-carriers.csv), [DigiKey](Amiga-PPC-v1.0/Assembly/DigiKey-two-carriers.csv) and [separate hardware](Amiga-PPC-v1.0/Assembly/Hardware-for-two.csv). Both supplier lists cover the same parts. All 14 electronic lines were ordered for two boards, 46 placements each. |
| Inspect the proposed build | [Fabrication drawing](Amiga-PPC-v1.0/P1-Fabrication-Drawing.pdf), [copper and mask plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf), [assembly notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt) and [verification results](Amiga-PPC-v1.0/Checks/Comparison.txt). Use the [Gerber and drill ZIP](Amiga-PPC-v1.0/Amiga-PPC-v1.0-Gerbers.zip) for quotation and review only. |

## Layout and routing

- The rectangular **70.75 × 46 mm** fixing pattern lines up G2 with G1 and P2. ACK64# and REQ64# run inside G2, each 1.525 mm from its copper ring. The fan centre sits on the module centreline at X65, Y52.5 mm.
- The **52 × 76.75 mm** plate detaches from the 214 × 100 mm panel. Turn it 90° anticlockwise as viewed from the front and mount it behind the carrier with the air opening towards the bracket.
- CLK runs directly from J1 B16 to J11 pin 13 on the front layer. The W4 route measures **113.873 mm** with no vias. Both the clock and the ordinary bus routes exceed the project's PCI length references. The actual host clock level and timing remain open.
- P1 retains the W4 circuit, routing, parts and profile. It opens the solder mask across each PCI contact bank and increases the material between breakaway holes to 0.36 mm. S1 changes only the silkscreen artwork.

## Power and cooling

J2 supplies the module from the host PSU. The **12 V** lead feeds F1 and the Murata U1 converter. Its **3.3 V** output feeds J12. The slot provides PCI signalling voltage (VIO). The fixed slot 3.3 V rail remains separate from the module supply. Ground is common.

| Header | Feed | Fan option |
| --- | --- | --- |
| J5 | J2 pin 1, +5 V via F2 | Sunon MF40060V2-1000U-A99, 6.5 mm thick, with 0.8 mm plate spacers |
| J6 | J2 pin 4, +12 V via F1 and F3 | Optional Noctua NF-A4x10 FLX for the top slot, subject to clearance checks |

Fit both headers. Use the one matching the fan voltage. Both accept a two-pin JST XH plug at 2.50 mm pitch. Pin 1 is ground and pin 2 is positive. Verify the actual lead polarity. See the [fan fit checks](REVIEW.md#fan-options) before changing the spacers.

![Rear of the v1.0 panel before separating the fan plate](Amiga-PPC-v1.0/Reference/Rear.png)

## Version history

The [v1.0 file guide](Amiga-PPC-v1.0/README.md) explains the W4, P1 and S1 engineering identifiers. The board, Gerbers and schematic keep their original identifiers for traceability. The [S1 comparison](Amiga-PPC-v1.0/Checks/Comparison.txt) and [file checksums](Amiga-PPC-v1.0/SHA256SUMS.txt) document the approved project.

The [W4 engineering archive](history/Amiga-PPC-Rev0.19-W4-9300-16i-KiCad.zip) and [earlier 0.19 studies](https://github.com/HoodPaul/amiga-ppc-carrier/tree/b6154aec726773396c563c783a5b8781399996a4) are historical references. Use the **Amiga-PPC-v1.0** folder for this build.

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
