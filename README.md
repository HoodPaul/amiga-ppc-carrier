# Amiga PPC Carrier

A four-layer, 32-bit PCI carrier for the **Motorola / Emerson PRPMC8005E-1259** PowerPC module. The intended system is an Amiga 4000D with a BFG9060, an Elbox Mediator PCI 4000 MK-IV interface, a 4000Di 3V busboard and a Radeon 9250.

> [!WARNING]
> **Engineering review 0.19 · 24 December 2026 · Do not fabricate, assemble or power.**
> The PCB legend reads **Rev 1.0**. The clock now runs directly from the PCI slot to the module. The host clock level, bus timing, supply sequencing and mechanical fit remain unverified.

[Review checklist](REVIEW.md) · [Layout drawings](Amiga-PPC-Rev0.19-Layout.pdf) · [Schematic](9300-16i-study/Amiga-PPC-Rev0.19-Schematic.pdf) · [Bill of materials](BOM/README.md) · [Supplier workbook](BOM/Amiga-PPC-Rev0.19-BOM.xlsx)

![Component side of the 9300-16i layout showing the fan opening, power input, J11 and J12 and the detachable fan plate](9300-16i-study/Mechanical/Amiga-PPC-Rev0.19-9300-16i.png)

## Start the review

1. Open the [layout PDF](Amiga-PPC-Rev0.19-Layout.pdf). Page 2 compares the ground planes. Page 3 shows the power input and fan mounting. The remaining sheets show both sides of each layout.
2. Read the [three schematic sheets](9300-16i-study/Amiga-PPC-Rev0.19-Schematic.pdf) alongside the [PCI to PMC pin map](9300-16i-study/Amiga-PPC-PinMap.csv). Start with the clock, reset and local 3.3 V rail.
3. Use the [review checklist](REVIEW.md) to record decisions. The [BOM](BOM/README.md) includes both UK supplier options and exact quantities for one or five boards.

For the editable design, download the complete branch or clone it. Open one **Amiga-PPC.kicad_pro** at a time in KiCad 10 with its standard libraries installed. Keep the selected folder together with its local symbols, footprints and models.

| Donor bracket | Hole centres | KiCad project | Fit gauge | Silkscreen |
| --- | ---: | --- | --- | --- |
| LSI 9300-16i, preferred pending measurement | 85.00 mm | [9300-16i-study](9300-16i-study/Amiga-PPC.kicad_pro) | [A4 gauge](9300-16i-study/Amiga-PPC-Rev0.13-9300-Fit.pdf) | [Both sides](9300-16i-study/Mechanical/Amiga-PPC-Rev0.19-9300-16i-Silkscreen.pdf) |
| LSI 9361-8i, alternative | 53.90 mm | [Amiga-PPC](Amiga-PPC/Amiga-PPC.kicad_pro) | [A4 gauge](Amiga-PPC/Mechanical/Amiga-PPC-Rev0.13-LSI-Fit.pdf) | [Both sides](Amiga-PPC/Mechanical/Amiga-PPC-Rev0.19-9361-8i-Silkscreen.pdf) |

Both layouts use the same circuit and BOM. The upper bracket fixing BR1 and the 5 V fan header J5 move between layouts. The **0.13** gauges remain applicable because the hole patterns are unchanged. Print at 100% on A4 landscape and measure the 100 mm reference bar before comparing the bracket.

## What changed since 0.13

- **Clock.** R1 and the open link have gone. The 114.225 mm trace connects J1 B16 directly to J11 pin 13 on the front layer, with no vias or voltage conversion. The project requires confirmation of a 3.3 V clock on the actual Mediator.
- **Ground return.** The PCI signalling supply now passes outside the PMC connectors. This restores adjacent ground at 22 crossings near J11. The 25 crossings by the PCI fingers remain. The [ground coverage table](Ground-coverage.csv) compares 0.16 and 0.19.
- **Labelling.** Both faces identify the expected Berg wire colours and fan polarity. The board title now reads “Amiga PPC Carrier”. The UK Computing and JMC marks appear on the front and rear. The rear artwork added in 0.19 leaves the 0.18 copper unchanged.
- **Costing.** The [Mouser and DigiKey comparison](BOM/README.md) covers 14 part numbers and 46 fitted components. The fan, plug, bracket and fixing hardware are listed separately.

## Power and cooling

The PCI signals pass directly through the carrier. The processor supply comes from the four-pin Berg input J2. U1 is a Murata OKL-T/6-W12P-C rated at 6 A before derating. The design has no connection between the converter output and the slot's fixed 3.3 V supply. The ground is shared.

| Connection | Route | Purpose |
| --- | --- | --- |
| J2 pin 1, red | +5 V through F2 | J5 for the 5 V Sunon fan |
| J2 pins 2 and 3, black | Common ground | Supply return |
| J2 pin 4, yellow | +12 V through F1 to U1 | Local 3.3 V for the nine J12 supply contacts |
| J2 pin 4, yellow | +12 V through F1 and F3 | J6 for a 12 V fan only |
| PCI VIO | Slot signalling reference to J11 | Independent of the local 3.3 V output |

Both right-angle fan headers are fitted. **The 5 V Sunon goes on J5 only.** The same plug fits J6. Pin 1 is ground on both headers. Verify J2 orientation and polarity independently of the wire colours.

The 52 mm snap-off plate carries the recessed 40 mm fan on the rear of the carrier. The design uses 0.8 mm insulating spacers, four M3 flat-head fan screws with the nuts facing outwards, and separate plate fixings through 2.8 mm bores. The assumed worst-case front clearance is only **0.09 mm**.

![Rear view of the preferred layout with UK Computing and JMC logos and the fan plate still attached](9300-16i-study/Mechanical/Amiga-PPC-Rev0.19-9300-16i-Rear.png)

## Verification and design records

KiCad 10.0.9 reported zero electrical-rule violations, board-rule violations, unconnected items or schematic mismatches on both variants under the supplied settings. The project reports list the ignored checks. The PCI trace lengths exceed the reference limits in the [electrical review](REVIEW.md). Hardware compatibility remains open.

| Evidence | 9300-16i | 9361-8i |
| --- | --- | --- |
| Project notes | [Bracket and fit](9300-16i-study/README.md) | [Shared electrical notes and references](Amiga-PPC/README.md) |
| KiCad reports | [ERC](9300-16i-study/ERC.txt) · [DRC](9300-16i-study/Board-check.txt) | [ERC](Amiga-PPC/ERC.txt) · [DRC](Amiga-PPC/Board-check.txt) |
| Revision checks and PCB checksums | [9300 checks](9300-16i-study/Revision-checks.txt) | [9361 checks](Amiga-PPC/Revision-checks.txt) |
| Signal lengths | [9300 routes](9300-16i-study/Route-lengths.csv) | [9361 routes](Amiga-PPC/Route-lengths.csv) |
| Panel drawings | [9300 DXF](9300-16i-study/Carrier-panel.dxf) | [9361 DXF](Amiga-PPC/Mechanical/Carrier-panel.dxf) |

The intended finish is black solder mask, white silkscreen and ENIG for limited insertion cycles. The requested 45° contact bevel still needs fabricator confirmation. No Gerbers or production release are included.
