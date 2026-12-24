# Engineering review 0.19

[Project overview](README.md) · [Layout PDF](Amiga-PPC-Rev0.19-Layout.pdf) · [Schematic](9300-16i-study/Amiga-PPC-Rev0.19-Schematic.pdf) · [BOM](BOM/README.md)

**Review goal**

Identify any change needed to the passive PCI interface, power circuit or mechanical layout before a prototype can be considered. Record the reference or net, the evidence and the proposed change in the pull request. Leave any item that needs physical measurements open.

> [!WARNING]
> Do not fabricate, assemble or power the carrier. The review drawings omit the actual module, bracket, cables and fasteners. A clean KiCad report cannot establish timing or fit.

## 1. Electrical review from the drawings

| Check | Evidence in this revision | Decision needed |
| --- | --- | --- |
| Clock | J1 B16 to J11 pin 13 is a continuous 114.225 mm front trace. There is no R1, buffer or level conversion. | Can the exact host provide the required 3.3 V clock? Identify evidence for voltage, overshoot and loading. The 3V busboard label alone is insufficient. |
| PCI timing | The project compares the clock against 60.96 to 66.04 mm and the 48 ordinary interface paths against 38.10 mm. Those 48 routes measure 60.28 to 125.08 mm on the carrier alone. | Decide if this topology needs to change. Even the straight line between the clock endpoints is about 101.14 mm. A different fan opening alone cannot bring the clock within the reference range. |
| Signal returns | The VIO reroute eliminated 22 crossings near J11. There are still 25 by the edge fingers. Total rear signal length without adjacent ground dropped from 100.02 to 63.86 mm across the board. | Review the remaining gaps, via returns, VIO bypassing and the longer VIO feed. The sampled lengths are a geometric comparison only. |
| Interface mapping | Both variants use 56 direct signal pairs. P12-64 is open for non-monarch mode and P12-47 is grounded for 33 MHz. | Check pin numbering, arbitration, interrupts, reset, IDSEL, REQ64# and ACK64#. Review the R2 to R5 test-input bias against the module. |
| 3.3 V output | J2 pin 4 feeds F1, then U1. R6 sets the output. The slot's fixed supply rails do not feed U1. | Check the P-suffix converter footprint, trim and sense routing, input capacitance after DC bias, fuse ratings, inrush, heat and the voltage drop to J12. |
| Reset | PCI reset runs directly to P12-13. U1 power-good is unused. | Decide whether reset needs additional supervision. Establish how supply rise, loss of auxiliary power and a warm reset affect the module. |

The clock exceeds the upper reference by about **48.19 mm** before the connector and module. The measurements start at the top of each PCI finger and end at the PMC pad centre. They exclude via barrels, connector bodies and module tracks. The conventional PCI figures are the project's design references. No host-specific exception has been established.

[Pin map](9300-16i-study/Amiga-PPC-PinMap.csv) · [Signal pairs](9300-16i-study/SignalPairs.csv) · [Individual lengths](9300-16i-study/Route-lengths.csv) · [0.16 to 0.19 route changes](Route-comparison.csv) · [Ground coverage](Ground-coverage.csv)

## 2. Mechanical checks when parts arrive

Use the component side with the PCI fingers down. Measure from the top-left corner, X to the right and Y down. Record measurements in millimetres. For the bracket, confirm the printed gauge's 100 mm bar first.

| Item | Design assumption | Record from the actual part |
| --- | --- | --- |
| LSI bracket | 9300-16i at 85.00 mm pitch or 9361-8i at 53.90 mm | Bracket ID, both hole centres, tab side and depth, thread, bend, tongue and case alignment. Check the 85.40 mm reference on the 9300 gauge. |
| J11 and J12 | Two Molex 71439-0164 receptacles with a nominal 10 mm mated stack | Mating orientation, pegs, stack height, four standoff positions and clearance at U1 and the heatsink. |
| KP1 and KP2 | One mechanical post selected for the actual signalling voltage | Host VIO and module clearance holes. KP1 is 3.3 V and KP2 is 5 V. Neither post changes the voltage. |
| Fan and plate | 40 × 40 × 6.5 mm fan, 42 mm opening and 0.8 mm spacers | Frame thickness, blade clearance, heatsink gap and outer nut height. The estimated 0.09 mm front margin needs a physical check. |
| Fixings | Four M3 screws through 3.4 mm fan bores. Separate 2.8 mm plate bores. MH1 and MH2 isolated, MH3 and MH4 grounded on the bare board. | Head seating, clearance to the next card, screw lengths, standoff contact and any additional ground paths through the module. |
| Headers | Right-facing Berg input and two identical right-angle JST XH headers | J5 plug beside BR1, J2 keying, pin 1, lead colours, cable bends, fuse access and solder-tail clearance. |

[9300 gauge](9300-16i-study/Amiga-PPC-Rev0.13-9300-Fit.pdf) · [9361 gauge](Amiga-PPC/Mechanical/Amiga-PPC-Rev0.13-LSI-Fit.pdf) · [9300 mounting clearances](9300-16i-study/Mount-checks.csv) · [9361 mounting clearances](Amiga-PPC/Mount-checks.csv)

## 3. Purchasing and production review

- [ ] Confirm the 14 proposed order lines against the [assembly groups](9300-16i-study/Assembly-groups.csv). Check U1 reflow, the two PMC footprints, D1 orientation and the 0.1% R6 value.
- [ ] Resolve DigiKey UK pricing and availability for R6. Check minimum quantities, substitutions and whether the assembler can fit both sides and the three through-hole headers.
- [ ] Confirm the 1.6 mm four-layer stack, thin trace clearances, panel tabs, keyways, ENIG wear limits and the requested 45° contact bevel. The bevel is absent from the 3D model.
- [ ] Record which bracket layout is supported by measurements. Use that variant's CAD, header location and drawings together.

## 4. Evidence still needed before hardware use

| Evidence | What to review |
| --- | --- |
| Host clock and PCI interface | Actual slot revision, B16 voltage and waveform, timing margin and bus loading including the module. |
| Power and reset | Independent load test results up to the project's 4 A review point, voltage at J12, startup and shutdown behaviour, reset timing and absence of supply backfeed. U1's 6 A rating alone does not qualify the carrier. |
| Thermal and system behaviour | Cooling and connector temperatures under load, cold starts, warm resets and transfer integrity with the BFG9060 and Radeon 9250 installed. |

## Reproduce the CAD checks

KiCad 10.0.9 reported zero ERC violations, DRC violations, unconnected items and schematic parity issues for both projects. The stored and refilled copper zones were checked separately. Run the following in each project directory with the KiCad standard libraries available.

```sh
kicad-cli sch erc --exit-code-violations -o review-erc.txt Amiga-PPC.kicad_sch
kicad-cli pcb drc --schematic-parity --exit-code-violations -o review-saved.txt Amiga-PPC.kicad_pcb
kicad-cli pcb drc --schematic-parity --refill-zones --exit-code-violations -o review-refilled.txt Amiga-PPC.kicad_pcb
```

See the ignored rules at the end of the [schematic report](9300-16i-study/ERC.txt) and [board report](9300-16i-study/Board-check.txt). Check the custom footprints and mechanical envelopes independently.

### Design references

- [Motorola PrPMC8005E manual](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=45) for signalling, pin assignments and power.
- [PCI Local Bus Specification 2.2](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=171) for the trace-length comparison in section 4.4.3.1 and reset requirements in Table 4-6.
- [Project references](Amiga-PPC/README.md#references) for the Murata converter, Molex receptacles, Berg connector, fan and mechanical drawings.
