# Amiga PPC carrier

A four-layer PCI carrier for the **Motorola / Emerson PRPMC8005E-1259** PowerPC module, designed for an Amiga 4000D with a Mediator 4000Di.

> [!WARNING]
> **Engineering draft 0.13 · 24 December 2026. Do not fabricate, assemble or power this design.**
> The board carries the intended hardware marking **Rev 1.0**. The clock link R1 is deliberately open. PCI signal and clock trace lengths exceed the design limits. Both bracket patterns and the module fit still need physical checks.

![Amiga PPC carrier and detachable fan plate with the 9300-16i bracket pattern](9300-16i-study/Mechanical/Amiga-PPC-Rev0.13-9300-16i.png)

[Layout, power details and full-size silkscreen proofs](Amiga-PPC-Rev0.13-Layout.pdf) · [Engineering review and schematics](Amiga-PPC/Amiga-PPC-Rev0.13-Review.pdf)

## Open the design

Clone the repository or use **Code → Download ZIP** and extract the complete archive. Open one project at a time in KiCad 10 with its standard libraries installed. Each project has its own local library tables, footprints and 3D models.

| Bracket donor | Provisional hole spacing | KiCad project | Fit template |
| --- | ---: | --- | --- |
| LSI 9300-16i | 85.00 mm | [9300-16i-study](9300-16i-study/Amiga-PPC.kicad_pro) | [9300-16i gauge](9300-16i-study/Amiga-PPC-Rev0.13-9300-Fit.pdf) |
| LSI 9361-8i | 53.90 mm | [Amiga-PPC](Amiga-PPC/Amiga-PPC.kicad_pro) | [9361-8i gauge](Amiga-PPC/Mechanical/Amiga-PPC-Rev0.13-LSI-Fit.pdf) |

Both layouts use the same schematic. The upper bracket fixing and 5 V fan header differ in position. The engineering review shows the 9361-8i layout. For the 9300-16i, use its own mounting drawing and check the advertised hole spacing against the 85.40 mm reference on the gauge. Print the templates at 100% on A4 landscape and measure the 100 mm reference before checking the hardware.

## Revision 0.13

- F2 sits to the left of F3, with the 12 V feed via between the fuses.
- F1 lines up with the 12 V input on the four-pin Berg connector. TP1 sits directly above F1, with TP2 to its left.
- Both sides retain the fan voltage and polarity labels. The board name is centred vertically between the fan mounting holes.
- The PCI, clock and local 3.3 V routes are unchanged from 0.12.

## Verification and outstanding work

The saved KiCad 10.0.9 checks report zero board-rule violations, unconnected items, schematic mismatches or electrical-rule violations under the project settings. The [9300-16i checks](9300-16i-study/Revision-checks.txt) and [9361-8i checks](Amiga-PPC/Revision-checks.txt) record the changes.

Before a hardware release, resolve the PCI timing and clock path, check the actual module, connectors, bracket, fan and cable clearances, and validate the power supply and cooling under load. The component lists are provisional.

[9300-16i design notes](9300-16i-study/README.md) · [9361-8i design notes and references](Amiga-PPC/README.md) · [Pin mapping](Amiga-PPC/Amiga-PPC-PinMap.csv) · [Route lengths](Amiga-PPC/Route-lengths.csv)
