# Amiga PPC Carrier | LSI 9300-16i bracket study

**Engineering revision 0.19 | 24 December 2026 | Do not drill, fabricate, assemble or power.**

Open Amiga-PPC.kicad_pro in KiCad 10 with standard libraries installed. Keep the complete project folders separate. The 9300-16i is the preferred bracket pending measurement. The sibling Amiga-PPC README contains shared electrical and assembly information. Its BR1 and J5 locations are for the 9361-8i only.

## Check the actual bracket

The seller’s image gives 120 mm overall and 85 mm between hole centres. The [PCI Local Bus 3.0 drawing, figure 5-2](https://0x04.net/~mwk/doc/pci/PCI%20Local%20Bus%20Specification%20Revision%203.0.pdf#page=184) shows an 85.40 mm reference pitch. The [9300-16i guide, section 5.4](https://docs.broadcom.com/doc/12353308#page=6) shows the adapter without dimensioning the hole spacing. The donor may differ from the PCI drawing.

Use Amiga-PPC-Rev0.13-9300-Fit.pdf as a mechanical reference. The mounting geometry remains unchanged. Print page 1 at 100% on A4 landscape and check the 100 mm reference. Measure the actual pitch with callipers. Locate each tab independently in the case relative to a seated, unpowered 1.6 mm mock-up. Record X and Y from the top-left corner on the component side, X right and Y down. Also verify tab side, depth, screw size, bend, bracket tongue and clearance around J5, the adjacent solder pads, fan plug and cable. The scale strips show the hole centres and a simplified left edge only.

## Differences between bracket layouts

| Feature | 9361-8i layout | 9300-16i layout |
| --- | --- | --- |
| Upper BR1 centre, mm | 3.50, 41.27 | 3.50, 10.17 |
| Lower BR2 centre, mm | 3.50, 95.17 | 3.50, 95.17 |
| Grounded holes | 53.90 mm pitch | 85.00 mm pitch |
| J5 pin 1, mm | 9.00, 8.75 | 11.00, 8.75 |
| F2 centre, mm | 25.00, 13.45 | 25.00, 13.45 |

If the actual pitch proves to be 85.40 mm and BR2 is correctly placed, BR1 would be at Y 9.77 mm. Neither measurement is confirmed. Do not drill the main PCB. Use the correctly positioned grounded pad and keepout for the chosen bracket.

BR1, its keepout and fabrication circle move upwards together. Both bracket pads are round, grounded, 6 mm outside diameter with 3.175 mm holes. J5 moves 2 mm to the right. Its nominal plastic spans X 8.70 to 20.20 mm. The next header begins at X 33.20 mm, 22.20 mm from the J5 pin row. Both faces identify polarity beside J5 and J6 and the supply voltage underneath. Both fan plugs still face right.

## Rear artwork in 0.19

The rear artwork sits directly behind the front pair and reads left to right from the back. The 17 mm UK Computing monitor and cogs (LOGO3) sit above the 22.5 mm JMC mark (LOGO4). Their centres are 14.75 mm from the left of the main board as seen from the rear, at 71.65 mm and 85.20 mm from the top. JMC clears the side by 3.50 mm and the lower board outline by 4.365 mm. The fan plate is unchanged.

Both additions use the existing artwork library. They have no pads or copper, are excluded from the parts and placement lists and bring the KiCad footprint count to 107. The 46 proposed assembly placements are unchanged.

## Silkscreen retained from 0.18

The name **Amiga PPC Carrier** retains the 3.10 mm type size and the centre of the fan fixing pattern. Both faces of both boards show + for fan pin 2 and − for fan pin 1. Voltage captions remain below the headers. The 0.17 board outline, copper, components, pin assignments and mounting pattern are unchanged.

## Ground routing retained from 0.17

This four-layer hobby carrier targets the Amiga 4000D with the BFG9060, Elbox Mediator PCI 4000 MK-IV interface and 4000Di 3V busboard. The physical board still reads **Rev 1.0**. Both bracket options have the same revised signal and power paths.

| Feature | 0.16 | 0.17 |
| --- | ---: | ---: |
| Rear signals crossing VIO on the adjacent layer near J11 | 22 | 0 |
| Rear signals crossing VIO near the PCI fingers | 25 | 25 |
| Total length of rear signals without adjacent ground | 100.02 mm | 63.86 mm |
| Direct clock on F.Cu | 114.225 mm | 114.225 mm |
| Track segments | 829 | 862 |
| Vias | 146 | 149 |
| Board footprints | 105 | 105 |
| Proposed placements | 46 | 46 |

Compared with 0.16, the 0.17, 0.18 and 0.19 layouts have the same improvements. Page 2 of the [layout review](../Amiga-PPC-Rev0.19-Layout.pdf) compares the two areas. AD11 and AD13 each gain 0.414 mm. AD15 and AD30 now bend around the opposite side of a via at the same length. All other PCI tracks, all signal vias, the 3.3 V supply from U1 and the hole pattern are unchanged. See the [56 signal lengths](../Route-comparison.csv) and [ground coverage estimates](../Ground-coverage.csv). The latter sample track centrelines every 0.05 mm or less against the filled ground immediately below each signal layer. The 36.1% reduction describes aggregate length without adjacent ground. It does not predict a percentage change in signal quality.

## Assembly choices

- **J2.** Both sides show RED, BLK, BLK, YEL alongside +5V, GND, GND, +12V. Read from pin 1 at the top with the PCI fingers below. Verify the lead voltage and orientation before use. Other silkscreen decisions remain open for the print review.
- **Fan headers.** Populate both J5 and J6. The planned 5 V Sunon fan connects to J5 only. Keep J6 available for a 12 V fan. The plugs share a key.
- **Fan hardware.** Four M3 flat-head screws go through the fan and the 3.4 mm holes FN1 to FN4, with the nuts on the outer side of the plate. Check seating in the fan frame. The plate-to-carrier holes FM1 to FM8 are a separate 2.8 mm pattern with 0.8 mm spacers. No holes have been enlarged or countersunk.

## Four-layer power and return paths

- **Fixed slot supplies.** Each of the eight 5 V and twelve 3.3 V contacts has its own 47 nF capacitor to ground. The carrier has no positive-rail links between these fixed contacts. The schematic uses an individual net for each contact and capacitor, such as `5V_A5` and `3V3_B25`. Retain these separate nets when editing the schematic or updating the PCB.
- **Signalling reference.** The five VIO_SLOT fingers remain connected to the four P11 signalling pins. The main run leaves the edge on the front and passes outside J12. Four vias feed four rear branches to J11. This longer path restores the adjacent ground in the connector area. Check VIO drop, local bypassing and noise on hardware. VIO is separate from the 3.3 V processor supply.
- **PCI edge.** The 0.56 mm VIO route on In2.Cu steps from Y 91.04 to 91.60 mm where the keyways allow. This brings ground closer to the start of the PCI contacts. The 25 remaining intersections are at the finger end, with no VIO crossing left beneath rear signals in the connector area. Verify edge, bevel and keyway clearances with the fabricator.
- **Processor supply.** J2 pin 4 supplies 12 V through F1 to U1. The converter supplies 3.3 V to all nine P12 power contacts. Neither fixed PCI supply powers the processor. J2 pin 1 supplies the 5 V fan circuit.

## Fuse and test pad positions

All positions below are footprint centres in mm from the upper left of the carrier, looking at the component side. X increases to the right and Y downwards.

| Part | X | Y | Position and function |
| --- | ---: | ---: | --- |
| F2 | 25.00 | 13.45 | 5 V fan fuse, left of F3. Input pad on the right. |
| F3 | 31.50 | 13.45 | 12 V fan fuse. Its supply via sits between the two fuses. |
| F1 | 97.00 | 11.25 | 12 V input fuse directly under TP1, fed by a straight 1.35 mm track from J2 pin 4. |
| TP2 | 93.00 | 3.75 | 5 V input, before F2. |
| TP1 | 97.00 | 3.75 | 12 V rail, after F1. |

The nearest edge of the F2 pads is 12.575 mm from the top of the board and 0.875 mm beyond the nominal J5 plug envelope. The edge of TP2 is 1.75 mm beyond the 30 mm plug access allowance for J2. Check the actual housing, plug and cable bends. TP1 and TP2 are flat test pads.

The 12 V feed via between F2 and F3 is at X 28.25, Y 13.45. The two fan headers share the same mechanical key. Check the voltage and polarity markings before connecting a fan. The vertical Amiga PPC Carrier title is centred at X 32, Y 44 between the plate fixings at Y 21 and 67.

See Mechanical/Amiga-PPC-Rev0.19-9300-16i-Silkscreen.pdf for the 1:1 silkscreen proofs. Amiga-PPC-Rev0.19-Layout.pdf in the archive root summarises the revision. This folder contains Amiga-PPC-Rev0.19-Schematic.pdf, a netlist and the project checks in Board-check.txt, ERC.txt, Verification.txt and Revision-checks.txt.

## Electrical limits and bench checks

**Clock input requires 3.3 V.** The Mediator drives the module directly through the carrier. There is no clock isolation, series link or voltage conversion. A 5 V clock could damage the module. The 33 MHz setting and the presence of a 3.3 V supply do not establish the slot clock voltage. Confirm the B16 output level for the specific host revision and validate overshoot, timing and loading before connecting the module. The direct connection assumes compatibility for layout review only.

- **Signal lengths.** The 48 ordinary 32-bit interface paths measure 60.28 to 125.08 mm on the carrier. PCI 2.2 §4.4.3.1 specifies 38.10 mm maximum from the top of the edge fingers to the device. The continuous clock trace measures 114.23 mm, 48.19 mm above the upper end of the 60.96 to 66.04 mm range. The straight-line distance from the top of PCI finger B16 to J11 pin 13 is already 101.14 mm. Moving the fan alone cannot bring the clock within that range. These lengths exclude via barrels, connector paths and module traces. Review loading, reflections, setup and hold on the complete system. An active bridge would require separate host software and DMA checks.
- **Power and reset.** U1 power-good is unused. PCI reset goes directly from the slot to P12-13. Check the 3.3 V rail on a separate bench fixture with a suitable dummy load up to 4 A. Capture reset, supply and clock together. PCI 2.2 Table 4-6 requires reset to remain asserted for at least 1 ms after power settles and 100 µs after the clock stabilises. Check both conditions, including on a cold start. Review sequencing, auxiliary power loss and backfeed before fitting the module.
- **Compatibility.** The target is the A4000D with BFG9060, Elbox Mediator MK-IV, 4000Di 3V busboard and Radeon 9250. After electrical and mechanical qualification, check slot topology, cold boots, resets, sustained transfers and data integrity under graphics load. A clean design-rule report cannot establish host compatibility.

## Mechanical limits

“12V IN / 3.3V OUT” describes U1. The 12 V supply comes from J2 pin 4 through F1. U1 feeds the local 3.3 V rail. The +5 V feed on J2 pin 1 supplies the 5 V fan via F2. “40 x 40 x 6.5 FAN / 0.8 GAP” identifies the Sunon fan and the spacer thickness in mm. The assumed worst-case fan clearance is only 0.09 mm. Check the actual stack with the PRPMC8005E-1259.

The clock path runs directly from B16 to J11 pin 13. PCI bus and clock route lengths exceed the target limits. The connector fit, power capacity and thermal behaviour under load, signal integrity and case alignment remain unverified. No fabrication files are supplied.
