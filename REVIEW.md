# Amiga PPC Carrier · Rev 1.0 review

> [!WARNING]
> **Active development.** Rev 1.0 with LK1 is an untested prototype. The order remains on hold pending physical checks of the PRPMC8005E-1259 and the LSI 9300-16i bracket. See the [safety notice](DISCLAIMER.md).

[Overview](README.md) · [LK1 detail](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-LK1.pdf) · [Mechanical drawing](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-Prototype-Plan.pdf) · [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf)

Record findings by reference, pin or net. Keep calculated values separate from measurements.

## Artwork and files

- [x] Check the [layer comparison](Amiga-PPC-v1.0/Checks/LK1-comparison.txt). Adding LK1 changed front copper, mask and silkscreen. Removing the extra labels beside TP5 and TP6 changed only the rear silkscreen. All six pad numbers remain visible. Moving the power warning below U1 changed only the front silkscreen.
- [x] Match all 33 front and 13 rear positions to the existing BOM. The two stencil layers and both drill files are unchanged apart from headers.
- [ ] Inspect the [silkscreen](Amiga-PPC-v1.0/Reference/Silkscreen.pdf) against the [component list](Amiga-PPC-v1.0/Assembly/Silkscreen.csv). Check D1, J5, J6, R6 and the fuse markings. Read the power warning beside the PrPMC / 32-bit PCI label before fitting the module, which covers it.
- [ ] Inspect the fabricator’s preview. Check the PCI contact windows, the exposed 0.18 mm copper bridge at LK1 and the absence of solder paste at LK1. Leave both pads connected on the first build.

## Electrical checks

Use the [current pin map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) and [schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) for this board. The W4 page references below refer to the [archived electrical analysis](https://github.com/HoodPaul/amiga-ppc-carrier/blob/9b9804771e92d74042eca8a6a73c97bfe7717a22/Amiga-PPC-v1.0/Amiga-PPC-Rev0.19-W4-Electrical-Review.pdf). Its illustrations predate LK1.

| Review | Evidence and decision |
| --- | --- |
| Clock and timing | W4 pp. 5, 9–10. B16 reaches J11-13 through the intact LK1 track. LK1 provides no voltage conversion. The 113.873 mm carrier trace exceeds the 66.04 mm reference by 47.833 mm. The 48 ordinary bus paths are 59.997–124.506 mm against 38.10 mm. These lengths omit connectors, via barrels and module tracks. Assess the impact on this Mediator and how to verify 3.3 V clock levels, overshoot and timing at the receiver. |
| Bus and returns | W4 pp. 2, 11–14 and 18–21. Check ACK64# and REQ64# inside G2, the VIO crossing area at the PCI edge, JTAG bias R2–R5, non-monarch mode at P12-64 and the direct reset path. [Ground samples](Amiga-PPC-v1.0/Reference/Ground-samples.csv) cover only the changed area. |
| Power and reset | W4 pp. 6 and 16. Review J2, U1 orientation and trim, C1/C2 under bias, the nine J12 supply contacts and isolation from fixed slot power. U1 PGOOD is unused. Check how A15 to P12-13 behaves during start-up, warm reset or loss of J2. |
| Protection | F1 is a 2.5 A fast fuse. The [Murata data sheet](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg) lists 10 A input protection. Review inrush, cable, Berg contacts, PCB current capacity and the shared J6 load together. The v1.0 fuse ratings are unchanged. |
| Parts | [BOM](Amiga-PPC-v1.0/Assembly/BOM.csv) and [placements](Amiga-PPC-v1.0/Assembly/KiCad-positions.csv). Check the 2.18 kΩ R6, D1 polarity, the P-suffix module and the 0805 and 0603 packages. C6–C30 use 47 nF, 50 V parts for the 47 nF, 16 V schematic callout. |

[Signal pairs](Amiga-PPC-v1.0/Reference/SignalPairs.csv) · [Route lengths](Amiga-PPC-v1.0/Reference/Route-lengths.csv) · [Connector map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) · [Motorola manual](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf) · [PCI 2.2 §4.4.3.1](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=171)

## Mechanical checks before the PCB order

Print pages 1–4 of the [1:1 fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Verify both 50 mm scales on each sheet. Pages 1 and 2 use the carrier’s top left as the origin, X right and Y down. Page 3 shows the module with the plugs facing up and uses the module’s own top left as the origin. Record clearances on page 4. Page 5 shows the selected Rev 1.0 warning position (option B).

- [ ] **LSI 9300-16i bracket.** BR1 and BR2 are at X3.50, Y10.17 and Y95.17. Confirm the provisional 85.00 mm pitch, tab offset, screw threads, card seating depth and J5 cable clearance.
- [ ] **PRPMC8005E-1259.** Check J11/J12 orientation, locating pegs, mated height and all four standoffs. Check U1, L3, L5, debug header, heatsink and cable clearance. MH1/MH2 are isolated on the bare carrier. MH3/MH4 are grounded.
- [ ] **Slot key.** Verify the actual VIO and module keying before fitting one post, KP1 for 3.3 V or KP2 for 5 V. These posts are mechanical. They cannot change the signalling voltage.
- [ ] **Fan mount.** Check all four 2.8 mm plate bores against the 70.75 × 46 mm pattern. Pair FM1 with FM6, FM2 with FM8, FM3 with FM5 and FM4 with FM7. The separate 3.4 mm fan holes take M3 screws on 32 mm centres. Keep the nuts on the outside.

[Fixing coordinates](Amiga-PPC-v1.0/Reference/Hardware-pads.csv) · [Track clearances](Amiga-PPC-v1.0/Reference/Mount-checks.csv) · [Aperture clearances](Amiga-PPC-v1.0/Reference/Clearances.csv)

### Fan options

The detachable plate suits a 40 mm square frame. Measure the installed thickness, including any pads. To retain the Sunon's nominal front position, increase the **total spacer height between plate and carrier** by the difference in fan thickness.

| Option | Header | Installed thickness | Trial spacer height |
| --- | --- | ---: | ---: |
| Sunon MF40060V2-1000U-A99, baseline | J5, 5 V | 6.5 mm | 0.8 mm |
| Noctua NF-A4x10 FLX, without pads | J6, 12 V | 11 mm | 5.3 mm |
| Noctua NF-A4x10 FLX, with pads | J6, 12 V | 12 mm | 6.3 mm |

The [Noctua specifications](https://www.noctua.at/en/products/nf-a4x10-flx/specifications) list a two-pin JST XHP-2 adaptor. Check the plug polarity against the [pad map](Amiga-PPC-v1.0/Assembly/Pad-map.csv) before use. The top-slot option needs a dry fit with the lid closed. Check nuts, screw ends, fan cable, blade clearance, neighbouring cards and the air path through the heatsink. The spacer figures are estimates.

## Fabrication points to resolve

| Item | Rev 1.0 drawing | Confirm before accepting the production files |
| --- | --- | --- |
| Copper | 1.6 mm FR-4, 35 µm nominal on each layer. Dielectric gaps 0.20 / 1.04 / 0.20 mm. | A 1 oz outer and 0.5 oz inner stack was also quoted. The main 12 V and 3.3 V runs are on the outside. Review ground, VIO and actual layer spacing before accepting a change. Reconcile the drawing and order notes with the selected stack. |
| Vias | Tented both sides. 130 drills at 0.25 mm and 19 at 0.30 mm. | The quote shows plugged vias and a 0.30 mm minimum. Retain the actual drills. Confirm mask treatment at the via adjacent to TP3, where the gap from hole edge to pad is 0.30 mm. Keep TP3 accessible. |
| Socket pegs | Four unplated Ø1.40 ±0.03 mm holes on 34.40 ±0.05 mm centres within each socket. | Confirm drill diameter and pitch separately from the outline tolerance. |
| Panel and edge | 214 × 100 mm, three perforated tabs and 30 unplated breakaway holes. Black mask, white legends and ENIG for occasional insertion. | Confirm panel classification and cost. Retain the attached plate without V-scoring. Check both PCI keys and the 45° bevel on both faces of the three J1 insertion edges only. Keep the bracket foot square. |

Request the fabricator's production preview. Compare it with the [fabrication drawing](Amiga-PPC-v1.0/Amiga-PPC-W4-P1-Prototype-Plan.pdf#page=1) and [drill report](Amiga-PPC-v1.0/Checks/Drills.txt) before authorising manufacture.

## Bench checks after fabrication

Build one carrier first. Keep LK1 intact. Record the [test point readings](Amiga-PPC-v1.0/Checks/Test-points.csv). Keep the processor module off during the supply checks. Load at J12 through a suitable fixture and sense at TP5/TP6. Compare with TP3/TP4 up to the 4 A review point. Check the 3.135–3.465 V range, ripple, temperature, reset and supply ramp. Establish clock compatibility before fitting the processor. Never connect or remove J2 or the module with power applied.

**LK1 repair.** To restore the clock after a cut, disconnect power and remove the carrier and PrPMC. Solder one 0 Ω 0603 (1608 metric) resistor across the two LK1 pads. Check continuity from PCI B16 to J11 pin 13 and check for shorts to adjacent contacts before reconnecting power.

## Reproduce the file checks

From a clean checkout, use KiCad 10 and its standard libraries. The reports were generated with 10.0.9. Check the [schematic](Amiga-PPC-v1.0/Checks/ERC.txt), [stored zones](Amiga-PPC-v1.0/Checks/DRC.txt) and [refilled zones](Amiga-PPC-v1.0/Checks/DRC-refill.txt) for ignored rules. These checks cannot establish electrical performance or mechanical fit.

```sh
cd Amiga-PPC-v1.0
sha256sum -c SHA256SUMS.txt
cd KiCad
kicad-cli sch erc --exit-code-violations -o ../../review-erc.txt Amiga-PPC.kicad_sch
kicad-cli pcb drc --schematic-parity --all-track-errors --exit-code-violations -o ../../review-drc.txt Amiga-PPC.kicad_pcb
kicad-cli pcb drc --schematic-parity --refill-zones --all-track-errors --exit-code-violations -o ../../review-refill.txt Amiga-PPC.kicad_pcb
```
