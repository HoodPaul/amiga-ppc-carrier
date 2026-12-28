# Amiga PPC Carrier

A four-layer, 32-bit PCI carrier for the **Motorola / Emerson PRPMC8005E-1259**. The target system is an Amiga 4000D with a BFG9060, Elbox Mediator PCI 4000 MK-IV interface, 4000Di 3V busboard and Radeon 9250.

> [!IMPORTANT]
> **W4-P1 · 28 December 2026 · Frozen for prototype review.** The board is marked **Rev 1.0**. The PCB order is on hold until the actual module and LSI 9300-16i bracket have been checked. No hardware tests have been completed.

[Review checklist](REVIEW.md) · [Electrical review, 25 pages](Amiga-PPC-Rev0.19-W4-Electrical-Review.pdf) · [Prototype plan and fit template](Amiga-PPC-W4-P1/Amiga-PPC-W4-P1-Prototype-Plan.pdf) · [Downloadable prototype pack](Amiga-PPC-W4-P1-Prototype-Pack.zip)

![W4-P1 component side with the black carrier, PCI fingers and snap-off fan plate](Amiga-PPC-W4-P1/Reference/P1-top.png)

## Start here

| For this task | Use these files |
| --- | --- |
| Review the circuit | [P1 schematic](Amiga-PPC-W4-P1/Assembly/Schematic.pdf), [pin map](Amiga-PPC-W4-P1/Reference/Amiga-PPC-PinMap.csv) and [trace lengths](Amiga-PPC-W4-P1/Reference/Route-lengths.csv). Read pages 5 and 6 of the W4 electrical review first. |
| Check physical fit | Print **page 2** of the [P1 plan](Amiga-PPC-W4-P1/Amiga-PPC-W4-P1-Prototype-Plan.pdf) on landscape A4 at actual size. Check both 50 mm scales. Compare with the [fixing coordinates](Amiga-PPC-W4-P1/Reference/Hardware-pads.csv). |
| Open the editable design | Extract the [P1 pack](Amiga-PPC-W4-P1-Prototype-Pack.zip) and open [Amiga-PPC.kicad_pro](Amiga-PPC-W4-P1/KiCad/Amiga-PPC.kicad_pro) in KiCad 10 with its standard libraries. Keep the local libraries and models together. |
| Check parts for two carriers | [BOM](Amiga-PPC-W4-P1/Assembly/BOM.csv), [Mouser](Amiga-PPC-W4-P1/Assembly/Mouser-two-carriers.csv), [DigiKey](Amiga-PPC-W4-P1/Assembly/DigiKey-two-carriers.csv) and [separate hardware](Amiga-PPC-W4-P1/Assembly/Hardware-for-two.csv). Both supplier lists cover the same parts. All 14 electronic lines were ordered for two boards, 46 placements each. |
| Inspect the proposed build | [Fabrication drawing](Amiga-PPC-W4-P1/P1-Fabrication-Drawing.pdf), [copper and mask plots](Amiga-PPC-W4-P1/Checks/Plot-review.pdf), [assembly notes](Amiga-PPC-W4-P1/Assembly/Assembly-notes.txt) and [verification results](Amiga-PPC-W4-P1/Checks/Verification.txt). Use the [Gerber and drill ZIP](Amiga-PPC-W4-P1/Amiga-PPC-W4-P1-Gerbers.zip) for quotation and review only. |

## What changed

- The rectangular **70.75 × 46 mm** fixing pattern lines up G2 with G1 and P2. ACK64# and REQ64# run inside G2, each 1.525 mm from its copper ring. The fan centre sits on the module centreline at X65, Y52.5 mm.
- The **52 × 76.75 mm** plate detaches from the 214 × 100 mm panel. Turn it 90° anticlockwise as viewed from the front and mount it behind the carrier with the air opening towards the bracket.
- CLK runs directly from J1 B16 to J11 pin 13 on the front layer. The W4 route measures **113.873 mm** with no vias. Both the clock and the ordinary bus routes exceed the project's PCI length references. The actual host clock level and timing remain open.
- P1 retains the W4 circuit, routing, parts and profile. It opens the solder mask across each PCI contact bank and increases the material between breakaway holes to 0.36 mm. Use P1 for the mask and drill details.

## Power and cooling

J2 supplies the module from the host PSU. The **12 V** lead feeds F1 and the Murata U1 converter. Its **3.3 V** output feeds J12. The slot provides PCI signalling voltage (VIO). The fixed slot 3.3 V rail remains separate from the module supply. Ground is common.

| Header | Feed | Fan option |
| --- | --- | --- |
| J5 | J2 pin 1, +5 V via F2 | Sunon MF40060V2-1000U-A99, 6.5 mm thick, with 0.8 mm plate spacers |
| J6 | J2 pin 4, +12 V via F1 and F3 | Optional Noctua NF-A4x10 FLX for the top slot, subject to clearance checks |

Fit both headers. Use the one matching the fan voltage. Both accept a two-pin JST XH plug at 2.50 mm pitch. Pin 1 is ground and pin 2 is positive. Verify the actual lead polarity. See the [fan fit checks](REVIEW.md#fan-options) before changing the spacers.

![Rear of the W4-P1 panel before separating the fan plate](Amiga-PPC-W4-P1/Reference/P1-bottom.png)

## Revision history

The [W4 source archive](history/Amiga-PPC-Rev0.19-W4-9300-16i-KiCad.zip) accompanies the 25-page electrical review. The [P1 file guide](Amiga-PPC-W4-P1/README.md) and [checksums](Amiga-PPC-W4-P1/SHA256SUMS.txt) identify the frozen prototype files. The [previous 0.19 review](https://github.com/HoodPaul/amiga-ppc-carrier/tree/b6154aec726773396c563c783a5b8781399996a4) covers the earlier [9300-16i](9300-16i-study/README.md) and [9361-8i](Amiga-PPC/README.md) studies and [price comparison](BOM/README.md). Keep each carrier with its own fan plate and drawings.
