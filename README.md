# Amiga PPC Carrier | Engineering revision 0.19

**Layout review only. Do not fabricate, assemble or power.** The physical board retains the Rev 1.0 legend. This hobby project targets an Amiga 4000D with a BFG9060, an Elbox Mediator PCI 4000 MK-IV interface, a 4000Di 3V busboard and a Motorola PrPMC8005E-1259.

**Rear artwork in 0.19.** Page 1 shows the rear of the 9300-16i carrier. Both bracket layouts now have the UK Computing logo above JMC at the lower left of the main PCB when viewed from behind. The front logos, components, wiring and board outline match 0.18. Pages 5 and 7 show each rear face at actual size.

**Ground beneath the PCI signals.** Moving the VIO signalling supply to the outside of the PMC connectors restores ground at all 22 former crossings near J11. The 25 crossings near the PCI fingers remain. The total rear signal length without adjacent ground falls from 100.02 to 63.86 mm. The direct clock is unchanged at 114.225 mm. The longer VIO route and the PCI timing still need hardware checks.

**Wiring and hardware.** J2 is marked RED, BLK, BLK, YEL on both sides, for +5 V, GND, GND, +12 V respectively. Fit both fan headers and connect the 5 V Sunon to J5 only. Use M3 flat-head screws for the fan with nuts on the outer face of the detachable plate. The separate plate mounting holes remain 2.8 mm.

**Clock input requires 3.3 V.** The Mediator drives the module directly through the carrier. There is no clock isolation, series link or voltage conversion. A 5 V clock could damage the module. The 33 MHz setting and the presence of a 3.3 V supply do not establish the slot clock voltage. Confirm the B16 output level for the specific host revision and validate overshoot, timing and loading before connecting the module. The direct connection assumes compatibility for layout review only.

## Review the design

1. Open the [layout PDF](Amiga-PPC-Rev0.19-Layout.pdf). Page 2 compares the 0.16 and 0.19 ground fill at J11 and the PCI edge. Page 3 covers wiring and fan hardware.
2. Extract the complete archive. Open Amiga-PPC.kicad_pro from one bracket folder in KiCad 10 with the standard libraries installed. Keep that folder's support files together.
3. Check the actual donor bracket against the included fit gauge. Both projects retain the 0.13 mechanical templates.

| Bracket | Nominal mounting pitch | Project information |
| --- | ---: | --- |
| LSI 9300-16i, preferred pending measurements | 85.00 mm | [9300-16i-study](9300-16i-study/README.md) |
| LSI 9361-8i, alternative | 53.90 mm | [Amiga-PPC](Amiga-PPC/README.md) |

The two projects differ in BR1 and J5 positions. Both have their own schematic PDF, netlist, placement and signal tables, board images, drawings and KiCad reports. See [common electrical notes](Amiga-PPC/README.md) for power, connector and assembly details.

## Verification

KiCad 10.0.9 reported zero ERC or DRC violations, unconnected items or schematic parity issues for both projects under the supplied settings. Each folder includes the check reports and the list of ignored rules. [Route comparison](Route-comparison.csv) covers all 56 signal paths. [Ground coverage](Ground-coverage.csv) compares samples from the adjacent planes.

The carrier exceeds conventional PCI clock and shared signal length limits. Clock voltage and waveform, timing, power sequencing, load capacity, temperature, module and bracket fit have not been validated on hardware. No production files are included.

[Motorola PrPMC8005E manual, PCI signalling](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf#page=45) · [PCI 2.2, section 4.4.3.1](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf#page=171)
