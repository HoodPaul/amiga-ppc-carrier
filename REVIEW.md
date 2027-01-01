# Amiga PPC Carrier · Rev 1.0 review

> [!WARNING]
> **Untested prototype.** The PCB order remains on hold pending physical checks of the PRPMC8005E-1259 and the LSI 9300-16i bracket. Neither clock option has been tested with the Mediator. Read the [safety notice](DISCLAIMER.md).

[Overview](README.md) · [Clock options](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Clock-Options.pdf) · [1:1 mechanical fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) · [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf)

Record the board revision, assembly option, host, slot, test conditions and results. Identify each finding by reference, pin or net. Keep calculated values separate from measurements.

## Electrical checks

### Clock selection

The [PrPMC800 manual, PDF page 45](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=45) specifies a **3.3 V-only PCI clock** at P11 pin 13, which mates with J11 pin 13. The other PCI I/O supports 3.3 V and 5 V signalling. U2 affects CLK only. The slot key, oscillator marking, logic chip supplies and Mediator 3V label do not establish the B16 waveform.

- [ ] Establish the actual slot key and VIO. Arrange an oscilloscope check of B16 and the receiver end at J11 pin 13 using a suitable load and low-capacitance probe. A multimeter cannot establish clock peaks, overshoot, duty cycle or timing. Keep the processor off until the clock and power are verified.
- [ ] With all power removed and the board disconnected, check that the two LK1 pads are separate on the bare PCB. The [bare-board netlist](Amiga-PPC-v1.0/Checks/Amiga-PPC.d356) must keep CLK_IN and CLK_PMC separate. **Do not cut a trace or bridge the pads with solder.**
- [ ] Select **one** of the following assemblies. Follow the [assembly notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt) when changing modes. Remove the carrier and module first. Never fit both LK1 and R8. With neither resistor fitted the PrPMC receives no clock.

| Assembly | Fit | Unpowered check |
| --- | --- | --- |
| Passive | LK1, 0 Ω 0603. Leave U2, R8 and C31 to C35 empty. | Check B16 to J11 pin 13 for continuity and adjacent contacts for shorts. LK1 provides no level conversion. |
| Buffered | U2 Renesas 2305-1DCG, C31 100 nF X7R 0603 and R8 0 Ω 0603. Leave LK1 and C32 to C35 empty. | Check B16 to U2 pin 1 and U2 pin 7 through R8 to J11 pin 13. Verify that LK1 remains open and that the input and output have no direct short. |

### Timing and feedback

The [clock measurements](Amiga-PPC-v1.0/Reference/Clock-lengths.csv) start at the top of the PCI contact where applicable. Each route is on F.Cu with zero vias. Lengths include the fitted resistor's pad spacing and exclude the open branches, device delay, connectors and module tracks.

| Path | Length | Open branch to include in signal checks |
| --- | ---: | --- |
| B16 through LK1 to J11 pin 13 | 119.196 mm | 2.203 mm to U2 pin 1 |
| B16 to U2 pin 1, REF | 65.983 mm | 5.016 mm to LK1 pad 1 |
| U2 pin 7, CLK4, through R8 to J11 pin 13 | 46.290 mm | 9.719 mm to LK1 pad 2 |

- [ ] Compare the [ordinary PCI routes](Amiga-PPC-v1.0/Reference/Route-lengths.csv) and clock with [PCI 2.2 §4.4.3.1](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=171). The 48 ordinary paths span 59.997 to 124.506 mm against a 38.10 mm reference. The passive clock exceeds the 66.04 mm upper reference by **53.156 mm**. The buffered input ends at REF. Assess its loading and the independently driven output. Adding their lengths cannot predict PLL phase or prove compliance.
- [ ] Verify the [Renesas 2305 data sheet](https://www.renesas.com/en/document/dst/2305-datasheet?language=en#page=3) against the exact fitted part. Pin 1 REF accepts a valid 3.3 V input and is 5 V tolerant when powered. Its +5.5 V absolute maximum is a damage limit. Check transients, the supply ramp and any slot clock present before local power. Do not assume isolation or protection against backfeeding with J2 disconnected. Pin 6 uses local PMC_3V3, pin 4 is ground and C31 provides local bypassing.
- [ ] Check CLK4 on **pin 7** under representative load. **Pin 8, CLKOUT, provides the PLL feedback.** C35 connects this output to ground when fitted. Leave it unpopulated in both initial builds. C32, C33 and C34 are also empty. They allow loading adjustments on CLK2 (pin 2), CLK1 (pin 3) and CLK3 (pin 5).
- [ ] Measure phase, jitter, skew and edge quality before assigning any capacitor value. Account for the receiver, tracks, open branches, pads and probe. Renesas specifies equal total output loading for nominal zero I/O delay. A different load on CLKOUT changes phase. Use the manufacturer's load-difference graph and measurements if adjustment is needed. Recheck every affected timing margin after any change.
- [ ] At the 33 MHz target, allow up to 1 ms for PLL lock after the supply and reference are valid. Check [PCI 2.2 reset timing](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=148), including at least 100 µs of stable clock before reset release. There is no added reset delay or supervisor. Verify cold start, warm reset, clock restart, setup and hold at the receiver. A suitable 3.3 V slot clock needs no level conversion. A fitted PLL still needs to lock.

### Bus, power and parts

Use the current [signal pairs](Amiga-PPC-v1.0/Reference/SignalPairs.csv), [connector map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) and [schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf). The [archived W4 electrical analysis](https://github.com/HoodPaul/amiga-ppc-carrier/blob/9b9804771e92d74042eca8a6a73c97bfe7717a22/Amiga-PPC-v1.0/Amiga-PPC-Rev0.19-W4-Electrical-Review.pdf) gives background on the bus and power circuits. Its clock layout predates both options.

- [ ] Review ACK64# and REQ64# inside G2, the VIO crossing at the PCI edge, return paths, JTAG bias R2 to R5, non-monarch mode at P12 pin 64 and direct reset from A15 to P12 pin 13. Check how reset behaves if J2 power is late or lost. U1 PGOOD is unused.
- [ ] Check J2 polarity, U1 orientation and P suffix, 2.18 kΩ trim resistor R6, C1 and C2 under bias, all nine J12 supply contacts and separation of the fixed slot and local 3.3 V rails. Verify the D1 cathode at pad 1, footprints and [parts list](Amiga-PPC-v1.0/Assembly/BOM.csv). The 47 nF parts ordered for C6 to C30 are rated at 50 V against a 16 V schematic callout.
- [ ] Review the **2.5 A fast fuse F1** against inrush, the shared J6 load, Berg contacts, cable rating, PCB current capacity and fault protection. The [Murata data sheet](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg#page=3) lists a 10 A external input fuse. U1 has a 6 A output rating. Neither figure establishes the carrier's safe continuous load. Retain the specified protection pending a full review.

## Mechanical checks before the PCB order

Print the [four-page fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Disable scaling and verify both 50 mm bars on each sheet. Pages 1 and 2 use the carrier's top left as origin, X right and Y down. Page 3 shows the module with plugs facing up and uses the module's top left. Record clearances on page 4.

- [ ] **Bracket.** BR1 and BR2 are at X3.50, Y10.17 and Y95.17 mm. Verify the provisional 85.00 mm pitch, tab offsets, threads, seating depth and J5 cable clearance on the LSI 9300-16i bracket.
- [ ] **PrPMC.** Confirm J11 and J12 orientation, locating pegs, mated height and all four standoffs. MH1 and MH2 are isolated on the bare board. MH3 and MH4 are grounded. Check U1, L3, L5, the debug header, heatsink, wiring and screws. Measure clearance under the module over U2 and its neighbours, including solder height, before approving the buffered assembly.
- [ ] **Slot key.** Confirm VIO and the module key before fitting one mechanical post, KP1 for 3.3 V or KP2 for 5 V. The posts cannot change the voltage.
- [ ] **Fan plate.** Verify the four 2.8 mm fixing bores on a 70.75 × 46 mm pattern. Pair FM1 with FM6, FM2 with FM8, FM3 with FM5 and FM4 with FM7. The 3.4 mm fan holes take flat-head M3 screws on 32 mm centres. Keep the nuts on the outside. Check the [fixing coordinates](Amiga-PPC-v1.0/Reference/Hardware-pads.csv) and [track clearances](Amiga-PPC-v1.0/Reference/Mount-checks.csv). ACK64# and REQ64# each pass 1.525 mm from the G2 copper ring.

### Fan options

Fit both JST XH headers. Verify polarity using the [pad map](Amiga-PPC-v1.0/Assembly/Pad-map.csv) before connecting one fan. Measure its thickness including any pads. To keep the Sunon's nominal front position, increase the **total spacer height between plate and carrier** by the difference in installed fan thickness.

| 40 mm fan | Header | Installed thickness | Trial spacer height |
| --- | --- | ---: | ---: |
| Sunon MF40060V2-1000U-A99 | J5, 5 V | 6.5 mm | 0.8 mm |
| Noctua NF-A4x10 FLX without pads | J6, 12 V | 11 mm | 5.3 mm |
| Noctua NF-A4x10 FLX with pads | J6, 12 V | 12 mm | 6.3 mm |

The [Noctua specifications](https://www.noctua.at/en/products/nf-a4x10-flx/specifications) list a two-pin JST XHP-2 adaptor. The spacer figures are estimates. Dry-fit the top-slot option with the lid closed. Check nuts, screw ends, wiring, blade clearance, adjacent cards and the air path through the heatsink.

## Fabrication and assembly checks

Request the fabricator's production preview. Compare it with the [fabricator notes](Amiga-PPC-v1.0/Fabricator-notes.txt), [drill report](Amiga-PPC-v1.0/Checks/Drills.txt) and [layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf) before releasing an order.

| Item | What to verify |
| --- | --- |
| Stack | 1.6 mm FR-4, F.Cu / In1.Cu / In2.Cu / B.Cu, nominal 35 µm copper on all layers and dielectric gaps of 0.20 / 1.04 / 0.20 mm. A quotation also offered 1 oz outer and 0.5 oz inner copper. Review ground, VIO and layer spacing before accepting any change. |
| Vias | Check 130 drills at 0.25 mm and 24 at 0.30 mm. Retain the actual drill sizes. The earlier quote specified plugged vias and a 0.30 mm minimum. Confirm tenting on both faces or agree the alternative. Keep TP3 accessible beside the via with 0.30 mm hole-edge to pad clearance. |
| Socket pegs | Four unplated holes of Ø1.40 ±0.03 mm on 34.40 ±0.05 mm centres within each socket. Confirm drill diameter and pitch separately from the outline tolerance. |
| Panel and edge | 214 × 100 mm, three perforated tabs and 30 unplated breakaway holes. Confirm panel classification and price. Retain the plate without V-scoring. Check both PCI keys, black mask, white legends, ENIG for occasional insertion and a 45° bevel on both faces of the three J1 insertion edges only. Keep the bracket foot square. |
| Legends and assembly | Inspect the [silkscreen](Amiga-PPC-v1.0/Reference/Silkscreen.pdf) against the [component list](Amiga-PPC-v1.0/Reference/Components.csv). Check D1, J5, J6, R6, fuses, pin 1 of the rotated U2 and the LK1 / R8 legend. Read the power warning below U1 before the module covers it. Check all six TP numbers. |
| Clock pads | Check the [clock pad map](Amiga-PPC-v1.0/Assembly/Clock-pad-map.csv) and [option BOM](Amiga-PPC-v1.0/Assembly/PLL-option-BOM.csv). LK1 is at X92.120, Y50.198 mm from the carrier top left. Confirm separate copper and mask openings and the correct 45° rotation. |
| Paste and placement | Use the [passive stencil](Amiga-PPC-v1.0/Assembly/Paste/) with [passive placements](Amiga-PPC-v1.0/Assembly/SMT-placement.csv), or the [buffered stencil](Amiga-PPC-v1.0/Assembly/Buffered/Paste/) with [buffered placements](Amiga-PPC-v1.0/Assembly/Buffered/SMT-placement-PLL.csv). Check paste at LK1 alone for passive or at U2, C31 and R8 for buffered. Omit C32 to C35 in both sets. |

## Bench checks after fabrication

1. Build one carrier first. Disconnect all power before changing the module, J2 lead or clock parts. Inspect the assembly and verify the chosen clock path with the carrier out of the host.
2. Keep the processor off for supply checks. Verify J2 pin order (+5 V, ground, ground, +12 V) and use the same switched PSU as the host. Record fused 12 V at TP1 and auxiliary 5 V at TP2 against ground.
3. Load J12 through a suitable fixture. Compare TP5/TP6 at J12 with TP3/TP4 at U1 up to the 4 A review point. Check the 3.135 to 3.465 V range, ripple, ramp, reset and temperatures. Record load, readings and deviations.
4. Complete the clock checks above under representative load before fitting the PrPMC. If the levels or timing cannot be established, leave the module disconnected. During subsequent system testing, verify cooling, airflow and stability under load.

## Reproduce the file checks

Start in the GitHub checkout root with KiCad 10 and the standard libraries. The reports use KiCad 10.0.9. Check [ERC](Amiga-PPC-v1.0/Checks/ERC.txt), [stored zones](Amiga-PPC-v1.0/Checks/DRC.txt), [refilled zones](Amiga-PPC-v1.0/Checks/DRC-refill.txt), [buffered assembly DRC](Amiga-PPC-v1.0/Checks/DRC-buffered-model.txt) and the [clock checks](Amiga-PPC-v1.0/Checks/Clock-review.txt). The commands below check the supplied default project. Review ignored rules separately. Design-rule checks cannot establish electrical performance or mechanical fit.

```sh
cd Amiga-PPC-v1.0
sha256sum -c SHA256SUMS.txt
cd KiCad
kicad-cli sch erc --exit-code-violations -o ../../review-erc.txt Amiga-PPC.kicad_sch
kicad-cli pcb drc --schematic-parity --all-track-errors --exit-code-violations -o ../../review-drc.txt Amiga-PPC.kicad_pcb
kicad-cli pcb drc --schematic-parity --refill-zones --all-track-errors --exit-code-violations -o ../../review-refill.txt Amiga-PPC.kicad_pcb
```
