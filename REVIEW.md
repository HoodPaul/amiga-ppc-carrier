# Amiga PPC Carrier · Rev 1.0 review

> [!WARNING]
> **Untested prototype.** The PCB order remains on hold pending physical checks of the PRPMC8005E-1259 and the LSI 9300-16i bracket. Neither clock option has been tested with the Mediator. Read the [safety notice](DISCLAIMER.md).

[Overview](README.md) · [Clock options](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Clock-Options.pdf) · [1:1 mechanical fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) · [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf)

Record the board revision, assembly option, host, slot, test conditions and results. Identify each finding by reference, pin or net. Keep calculated values separate from measurements.

## Electrical checks

### PCI bridge compatibility

The target is a **32-bit, 33 MHz** PCI slot on the Elbox Mediator PCI 4000 MK-IV with the 4000Di 3V busboard. The [PRPMC8005E-1259 is a 33 MHz module](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=16). Rev 1.0 grounds M66EN at J1 B49 and J12 pin 47.

The [PrPMC800 manual](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=45) specifies **3.3 V or 5 V PCI signalling** for the Harrier address, data and control lines. These connect directly to the slot. **CLK at J11 pin 13 is 3.3 V only.** U2 conditions only CLK. The [Elbox 3V designation](https://www.elbox.com/news_15_12_16.html) confirms a 3.3 V power rail. Check the actual slot signalling supply (VIO) and clock waveform separately.

| Host bridge | Rev 1.0 status |
| --- | --- |
| Mediator PCI 4000 MK-IV with 4000Di 3V busboard | Primary development system. Neither clock assembly has been tested. |
| Other Elbox Mediators | Untested. Check the specific busboard, slot key, VIO, clock and available clearance. |
| Firebird | Untested. Confirm firmware, PCI library and DMA support on the actual system. |
| Prometheus-Resurrector with FireStorm | Untested. The [project documents DMA and PCI bridge support](https://github.com/shanshe/Prometheus-Resurrector). Firmware support does not establish VIO or CLK levels. |
| Original Matay Prometheus | Untested. The [PowerPCAmiga developers flag missing DMA in the original firmware](https://github.com/Sakura-IT/PowerPCAmiga/issues/5). Check the firmware and software requirements before considering a build. |

### Non-Monarch mode

Leave **J12 pin 64 (MONARCH#)** open. The [module's internal pull-up](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=44) selects non-Monarch mode. The Amiga host enumerates the PCI bus and handles interrupts. [Grounding pin 64](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=50) would select the PrPMC as system controller and could cause a conflict. [J12 pin 23 carries AD24](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=49) and must never be strapped to ground.

With the carrier out of the slot, all power disconnected and the PrPMC removed, check the [pin map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) against the bare board.

- [ ] Confirm J12 pin 64 is isolated from adjacent ground pin 63.
- [ ] Confirm continuity from J12 pin 23 to J1 A25 and check that AD24 is clear of ground.

### Clock selection

Use the **buffered assembly first**. Only use the unbuffered link after verifying a 3.3 V-compatible slot clock. The slot key, oscillator marking and logic chip supplies cannot establish the B16 waveform.

- [ ] Establish the actual slot key and VIO. Arrange an oscilloscope check of B16 and the receiver end at J11 pin 13 using a suitable load and low-capacitance probe. A multimeter cannot establish clock peaks, overshoot, duty cycle or timing. Keep the processor off until the clock and power are verified.
- [ ] With all power removed, check both link footprints on the bare PCB. The [bare-board netlist](Amiga-PPC-v1.0/Checks/Amiga-PPC.d356) must keep CLK_IN, CLK_PMC and the PLL output separate. The 0603 pads need no track cutting.
- [ ] Select one assembly. See the [assembly notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt) for the hand-solder bridge option. Disconnect power and remove the carrier and PrPMC before rework. Never close both R8 and LK1. Leaving both open disconnects the module clock.

| Assembly | Fit | Unpowered check |
| --- | --- | --- |
| **Buffered (recommended)** | U2 Renesas 2305-1DCG, R8 0 Ω, C31 100 nF X7R and C35 15 pF C0G. Leave LK1 and C32–C34 empty. | Check B16 to U2 pin 1 and U2 pin 7 through R8 to J11 pin 13. Confirm that LK1 remains open and the input and output have no direct short. |
| Unbuffered (secondary) | LK1 0 Ω. Omit U2, R8 and C31–C35. | Check B16 to J11 pin 13 for continuity and adjacent contacts for shorts. LK1 passes the clock directly. Use only with a verified 3.3 V clock. |

### Timing and feedback

The [clock measurements](Amiga-PPC-v1.0/Reference/Clock-lengths.csv) start at the top of the PCI contact where applicable. See the [clock input detail](Amiga-PPC-v1.0/Reference/Clock-input.png) for the split at U2 and LK1. Each route is on F.Cu with zero vias. Lengths include the fitted resistor's pad spacing and exclude the open branches, device delay, connectors and module tracks.

| Path | Length | Open branch to include in signal checks |
| --- | ---: | --- |
| B16 through LK1 to J11 pin 13 | 119.196 mm | 2.825 mm to U2 pin 1 |
| B16 to U2 pin 1, REF | 65.983 mm | 5.638 mm to LK1 pad 1 |
| U2 pin 7, CLK4, through R8 to J11 pin 13 | 46.290 mm | 9.719 mm to LK1 pad 2 |

- [ ] Compare the [ordinary PCI routes](Amiga-PPC-v1.0/Reference/Route-lengths.csv) and clock with [PCI 2.2 §4.4.3.1](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=171). The 48 ordinary paths span 59.997 to 124.506 mm against a 38.10 mm reference. The passive clock exceeds the 66.04 mm upper reference by **53.156 mm**. The buffered input ends at REF. Assess its loading and the independently driven output. Adding their lengths cannot predict PLL phase or prove compliance.
- [ ] Verify the [Renesas 2305 data sheet on SiTime](https://clocks.sitime.com/support/resource-library/datasheets/2305-datasheet) against the fitted 2305-1DCG. Use [PDF page 3 for the pinout](https://clocks.sitime.com/sites/default/files/gated/REN_2305_DST_20250107.pdf#page=3) and pages 4 and 5 for the limits (R31DS0233EU0100, Rev. 1.00, 7 January 2025). Pin 1 REF accepts a valid 3.3 V input and is 5 V tolerant when powered. Its +5.5 V absolute maximum is a damage limit. Check transients, the supply ramp and any slot clock present before local power. Do not assume isolation or protection against backfeeding with J2 disconnected. Pin 6 uses local PMC_3V3, pin 4 is ground and C31 provides local bypassing.
- [ ] Check CLK4 on pin 7 under representative load. **C35 at CLKOUT (pin 8) starts at 15 pF C0G on the buffered build.** Leave C32, C33 and C34 empty. These are optional load positions on CLK2, CLK1 and CLK3 respectively.
- [ ] Measure phase, skew, jitter and edge quality. Account for the receiver, tracks, open branches, pads and probe. Renesas specifies equal total output loading for nominal zero I/O delay. The preliminary capacitor value cannot establish actual skew. Consult the [Output Load Difference graph, section 3, PDF page 8](https://clocks.sitime.com/sites/default/files/gated/REN_2305_DST_20250107.pdf#page=8) and recheck timing after any adjustment.
- [ ] At the 33 MHz target, allow up to 1 ms for PLL lock after the supply and reference are valid. Check [PCI 2.2 reset timing](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=148), including at least 100 µs of stable clock before reset release. There is no added reset delay or supervisor. Verify cold start, warm reset, clock restart, setup and hold at the receiver. A suitable 3.3 V slot clock needs no level conversion. A fitted PLL still needs to lock.

### Bus, power and parts

> [!WARNING]
> **Connect J2 before switching on the Amiga. Never connect or disconnect it under power.** If the lead is missing, switch off and disconnect the mains before correcting it.
>
> Without J2, U1 cannot supply the nine 3.3 V contacts on J12 or U2. Both fan headers lose power. The PCI slot still supplies VIO at J11 pins 19, 31, 45 and 57 and can drive the bus. With LK1 fitted, B16 reaches J11 pin 13 directly. With U2 fitted and LK1 open, B16 reaches the unpowered REF input instead. The data sheet gives no powered-off leakage guarantee for a driven REF input.
>
> Current through unpowered inputs could partially energise circuitry or overload a bus driver. The host receives no warning from U1 when the local supply is missing. See [PCI 2.2 section 4.3.2 on rail failure and reset](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=153). Do not test either assembly with J2 unplugged.

Use the current [signal pairs](Amiga-PPC-v1.0/Reference/SignalPairs.csv), [connector map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) and [schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf). The [archived W4 electrical analysis](https://github.com/HoodPaul/amiga-ppc-carrier/blob/9b9804771e92d74042eca8a6a73c97bfe7717a22/Amiga-PPC-v1.0/Amiga-PPC-Rev0.19-W4-Electrical-Review.pdf) gives background on the bus and power circuits. Its clock layout predates both options.

- [ ] **Check the Mediator's 32-bit slot.** REQ64# runs from A60 to J11 pin 64 and ACK64# from B60 to J12 pin 61. The [PrPMC800 manual, page 43 of the PDF](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=43) requires the baseboard to provide PCI pull-ups. On this direct connection, the [PCI host provides them](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=124). [PCI 2.2 §4.4.3.4](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=172) rules out adding them to the carrier on this bus.
  - Unplug the mains, remove the PCI cards and confirm the rails have discharged. Measure resistance from A60 to A59 and B60 to B59 on the empty slot. Both reference pins are VIO. Do not assume VIO is 5 V.
  - Record the readings. Parallel paths can affect them. Investigate an open circuit or near short before fitting the PrPMC. A resistance reading alone cannot verify reset timing. REQ64# must be high when RST# rises for a 32-bit slot. Check the idle level of ACK64# as well.
- [ ] Review ACK64# and REQ64# inside G2, the VIO crossing at the PCI edge, return paths, JTAG bias R2 to R5 and direct reset from A15 to P12 pin 13. Check how reset behaves if J2 power is late or lost. U1 PGOOD is unused.
- [ ] Check J2 polarity, U1 orientation and P suffix, 2.18 kΩ trim resistor R6, C1 and C2 under bias, all nine J12 supply contacts and separation of the fixed slot and local 3.3 V rails. Verify the D1 cathode at pad 1, footprints and [parts list](Amiga-PPC-v1.0/Assembly/BOM.csv). The 47 nF parts ordered for C6 to C30 are rated at 50 V against a 16 V schematic callout.
- [ ] **U1 and R6.** The 12 pad centres match the [Murata P83 drawing, figure 3](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg#page=11). The nine 1.15 mm square pads and three 1.90 × 4.16 mm pads are within its limits. Confirm pin 1 on the part before reflow. Murata specifies [2.18 kΩ for 3.3 V](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg#page=13) and [no output overvoltage protection](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg#page=3). A solder bridge across R6 can cause damaging overvoltage. The output with a shorted trim resistor is unspecified.
- [ ] Review the **2.5 A fast fuse F1** against inrush, the shared J6 load, Berg contacts, cable rating, PCB current capacity and fault protection. The [Murata data sheet](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg#page=3) lists a 10 A external input fuse. U1 has a 6 A output rating. Neither figure establishes the carrier's safe continuous load. Retain the specified protection pending a full review.

## Mechanical checks before the PCB order

Print the [four-page fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Disable scaling and verify both 50 mm bars on each sheet. Pages 1 and 2 use the carrier's top left as origin, X right and Y down. Page 3 shows the module with plugs facing up and uses the module's top left. Record clearances on page 4.

- [ ] **Bracket.** BR1 and BR2 are at X3.50, Y10.17 and Y95.17 mm. Verify the provisional 85.00 mm pitch, tab offsets, threads, seating depth and J5 cable clearance on the LSI 9300-16i bracket.
- [ ] **PrPMC.** With the PCI fingers down and the component side facing you, pad 1 of each socket is at the top left. Odd pads face the bracket. Check both rows against the actual P11 and P12 plugs before applying power. Confirm locating pegs, mated height and all four standoffs. MH1 and MH2 are isolated on the bare board. MH3 and MH4 are grounded. Check U1, L3, L5, the debug header, heatsink, wiring and screws. Measure clearance under the module over U2 and its neighbours, including solder height, before approving the buffered assembly.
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
| Vias | Check 130 drills at 0.25 mm and 25 at 0.30 mm. Retain the actual drill sizes. The earlier quote specified plugged vias and a 0.30 mm minimum. Confirm tenting on both faces or agree the alternative. Keep TP3 accessible beside the via with 0.30 mm hole-edge to pad clearance. |
| Socket pegs | Four unplated holes of Ø1.40 ±0.03 mm on 34.40 ±0.05 mm centres within each socket. Confirm drill diameter and pitch separately from the outline tolerance. |
| Panel and edge | 214 × 100 mm, three perforated tabs and 30 unplated breakaway holes. Confirm panel classification and price. Retain the plate without V-scoring. Check both PCI keys, black mask, white legends, ENIG for occasional insertion and a 45° bevel on both faces of the three J1 insertion edges only. Keep the bracket foot square. |
| Top edge | C1 and C2 sit perpendicular to the routed top edge. Both centres are 8.05 mm inboard and the nearest pads retain 5.90 mm clearance. Allow for board flex during handling. Check the nominal 2.40 mm gap between the C2 pads and U1 body on the first assembly. The [12 V feed](Amiga-PPC-v1.0/Reference/Top-Routing.pdf) runs directly from C2 pad 1 to U1 pad 2 at 45°. The [TDK capacitor](https://product.tdk.com/en/search/capacitor/ceramic/mlcc/info?part_no=CGA6P3X7R1E226M250AB) uses a 2.10 mm pad gap and 1.10 × 2.40 mm pads. Check the footprint before substituting any other 1210 part. U1 and C3 retain their positions. Their nearest pads are 2.428 mm and 2.550 mm from the edge respectively. Confirm clamp clearance. The 12.20 mm U1 body leaves 1.45 mm to the nominal PrPMC outline. Check the actual module for overhang before fabrication. |
| Panel support | The 214 × 100 mm design has no integral assembly rails or optical fiducials. For automated double-sided assembly, agree tooling, clearances and fiducials on both faces with the assembler. Request a panel drawing showing the PCI bevel and tab removal. [JLCPCB recommends 5 mm process edges](https://jlcpcb.com/help/article/specifications-for-adding-process-edges-and-positioning-holes). Keep tabs away from the capacitors. For hand assembly support both pieces, cut the three fan-plate tabs before fitting parts and remove debris. [Avoid bending the PCB near ceramic capacitors](https://product.tdk.com/en/contact/faq/capacitors-0089.html). |
| PCI keyways | The nearest In2.Cu VIO copper is 0.420 mm from each routed keyway, measured to the edge of the 0.560 mm trace. Confirm the finished routing tolerance and registration with the fabricator. Keep the keyway walls square and free of bevels. See [routed-edge capabilities](https://jlcpcb.com/capabilities/pcb-capabilities/). |
| Hand soldering | On each inner ground plane, J2 pins 2 and 3 each have four 0.40 mm spokes. J5 pin 1 and J6 pin 1 each have four 0.30 mm spokes. All four pads have a 0.35 mm thermal gap. Inspect solder wetting and barrel fill on the first board. For U1, use solder paste and controlled reflow. A hot air station with board preheating is an option if the joint temperatures follow Murata’s profile. See the [assembly notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt). |
| Legends and assembly | Inspect the [silkscreen](Amiga-PPC-v1.0/Reference/Silkscreen.pdf) against the [component list](Amiga-PPC-v1.0/Reference/Components.csv). Check D1, J5, J6, R6, fuses, pin 1 of the rotated U2 and the LK1 / R8 legend. Check **AUX POWER REQUIRED** below J2 on the front, followed by **12V IN / 3.3V OUT** and **NO SLOT 3V3**. Check the rear reminder beside the J2 pin labels and the vertical **PrPMC / 32-bit PCI** legend to the left of the fan opening. Check all six TP numbers. |
| Clock pads | Check the [clock pad map](Amiga-PPC-v1.0/Assembly/Clock-pad-map.csv) and [option BOM](Amiga-PPC-v1.0/Assembly/PLL-option-BOM.csv). LK1 is at X92.120, Y50.198 mm from the carrier top left. Confirm separate copper and mask openings and the correct 45° rotation. |
| Paste and placement | Check C1 at X 141.500 mm and C2 at X 145.299 mm, both at Y −53.050 mm with 90° rotation. U1 remains at Y −52.950 mm and C3 at Y −49.000 mm. Use the [buffered stencil](Amiga-PPC-v1.0/Assembly/Paste/) with [47 SMT placements](Amiga-PPC-v1.0/Assembly/SMT-placement.csv) or the [unbuffered stencil](Amiga-PPC-v1.0/Assembly/Passive/Paste/) with [44 SMT placements](Amiga-PPC-v1.0/Assembly/Passive/SMT-placement-Passive.csv). Confirm paste at U2, R8, C31 and C35 for buffered or LK1 alone for unbuffered. Omit C32–C34 and C36 from both paste and placement sets. Verify two exposed pads at C36 on the front, with pin 1 (+) on `PMC_3V3` and pin 2 on ground. |

For [issue #3](https://github.com/HoodPaul/amiga-ppc-carrier/issues/3), compare the [buffered ZIP](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Buffered-Gerbers-Paste.zip) and [unbuffered ZIP](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Unbuffered-Gerbers-Paste.zip). Each contains all 11 files from the bare-board ZIP plus the selected front and rear paste files. The buffered pair has 208 front and 26 rear apertures. The unbuffered pair has 196 front and 26 rear apertures. Match the C1/C2 lands in the copper, mask and stencil before ordering. Some earlier Rev 1.0 front stencils, including the first vertical layout, do not match these lands.

## Bench checks after fabrication

1. Build one carrier first. Disconnect all power before changing the module, J2 lead or clock parts. Inspect the assembly and verify the chosen clock path with the carrier out of the host. Check the value of R6 and inspect for solder bridges before applying power and after any U1 or R6 rework.
2. Leave the carrier out of the slot and the PrPMC disconnected. Verify J2 pin order (+5 V, ground, ground, +12 V). Reversing the lead sends 12 V to TP2 and through F2 to J5, and 5 V through F1 towards U1 and J6. Use a current-limited bench supply for the initial test, preferably before fitting U2 as it shares the local rail. Measure TP5 against TP6 for 3.3 V and repeat after any U1 or R6 rework. TP1 is fused 12 V. **TP2 is unfused 5 V** upstream of F2. Use insulated probe tips. For operation in the Amiga, use the same switched PSU as the host.
3. With C3 fitted and C36 empty, load J12 through a suitable fixture. Compare TP5/TP6 at J12 with TP3/TP4 at U1 up to the 4 A review point. Check the 3.135 to 3.465 V range, ripple, ramp, reset and temperatures. Record load, readings and deviations.
4. **Optional C36 test.** If the rail dips or rings during load changes, first check the supply lead and voltage drop between U1 and J12. If extra filtering is warranted, review [Murata’s output filter guidance](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg#page=13) and [capacitive load limits](https://www.murata.com/-/media/webrenewal/products/power/appnote/dcan-58.ashx?cvid=20201014090810000000&la=en-us). Account for the module’s input capacitance and the capacitors’ equivalent series resistance. With power disconnected, check polarity and hand-fit a 47 µF polymer capacitor at C36 for comparison. Try 100 µF only if needed. Keep C3 fitted. Repeat the start-up and load tests after each change and check for slower start-up, overshoot or ringing.
5. Complete the clock checks above under representative load before fitting the PrPMC. If the levels or timing cannot be established, leave the module disconnected. During subsequent system testing, verify cooling, airflow and stability under load.

## Reproduce the file checks

Start in the GitHub checkout root with KiCad 10 and standard libraries. Reports were produced with KiCad 10.0.9. See [buffered ERC](Amiga-PPC-v1.0/Checks/ERC.txt), [stored zones](Amiga-PPC-v1.0/Checks/DRC.txt), [refilled zones](Amiga-PPC-v1.0/Checks/DRC-refill.txt), [unbuffered ERC](Amiga-PPC-v1.0/Checks/ERC-passive-model.txt), [unbuffered DRC](Amiga-PPC-v1.0/Checks/DRC-passive-model.txt) and [clock checks](Amiga-PPC-v1.0/Checks/Clock-review.txt). These commands check the buffered project. Review the ignored checks separately. Bench verification is still required.

```sh
cd Amiga-PPC-v1.0
sha256sum -c SHA256SUMS.txt
cd KiCad
kicad-cli sch erc --exit-code-violations -o ../../review-erc.txt Amiga-PPC.kicad_sch
kicad-cli pcb drc --schematic-parity --all-track-errors --exit-code-violations -o ../../review-drc.txt Amiga-PPC.kicad_pcb
kicad-cli pcb drc --schematic-parity --refill-zones --all-track-errors --exit-code-violations -o ../../review-refill.txt Amiga-PPC.kicad_pcb
```
