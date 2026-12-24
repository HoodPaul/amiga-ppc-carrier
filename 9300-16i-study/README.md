# Amiga PPC – Rev 1.0 | LSI 9300-16i bracket study

**Engineering draft 0.13 | 24 December 2026 | Do not drill, fabricate, assemble or power.**

Open Amiga-PPC.kicad_pro in KiCad 10 with the standard libraries installed. Keep both project folders separate. The 13-page engineering review in the sibling Amiga-PPC folder covers the original bracket and the shared electrical design. Use Amiga-PPC-Rev0.13-9300-Fit.pdf in this folder for this alternative.

## Check the actual bracket

The seller’s image gives 120 mm overall and 85 mm between hole centres. The [PCI Local Bus 3.0 drawing, figure 5-2](https://0x04.net/~mwk/doc/pci/PCI%20Local%20Bus%20Specification%20Revision%203.0.pdf#page=184) shows an 85.40 mm reference pitch. The [9300-16i guide, section 5.4](https://docs.broadcom.com/doc/12353308#page=6) shows the adapter without dimensioning the hole spacing. The donor may differ from the PCI drawing.

Print page 1 at 100% on A4 landscape and check the 100 mm reference. Measure the actual pitch with callipers. Locate each tab independently in the case relative to a seated, unpowered 1.6 mm mock-up. Record X and Y from the top-left corner on the component side, X right and Y down. Also verify tab side, depth, screw size, bend, bracket tongue and clearance around J5, the adjacent solder pads, fan plug and cable. The scale strips show the hole centres and a simplified left edge only.

## What changed

| Feature | Main 9361-8i layout | Trial 9300-16i layout |
| --- | --- | --- |
| Upper BR1 centre, mm | 3.50, 41.27 | 3.50, 10.17 |
| Lower BR2 centre, mm | 3.50, 95.17 | 3.50, 95.17 |
| Grounded holes | 53.90 mm pitch | 85.00 mm pitch |
| J5 pin 1, mm | 9.00, 8.75 | 11.00, 8.75 |
| F2 centre, mm | 25.00, 13.45 | 25.00, 13.45 |

If the actual pitch proves to be 85.40 mm and BR2 is correctly placed, BR1 would be at Y 9.77 mm. Neither measurement is confirmed. Do not drill the main PCB. Use the correctly positioned grounded pad and keepout for the chosen bracket.

BR1, its keepout and fabrication circle move upwards together. Both bracket pads are round, grounded, 6 mm outside diameter with 3.175 mm holes. J5 moves 2 mm to the right. Its nominal plastic spans X 8.70 to 20.20 mm. The next header begins at X 33.20 mm, 22.20 mm from the J5 pin row. The front J5 markings show polarity beside the pins and the voltage underneath. The rear retains +5V and GND. Both fan plugs still face right.

## Power and fan layout in 0.13

All positions below are footprint centres in mm from the upper left of the carrier, looking at the component side. X increases to the right and Y downwards.

| Part | X | Y | Position and function |
| --- | ---: | ---: | --- |
| F2 | 25.00 | 13.45 | 5 V fan fuse, left of F3. Input pad on the right. |
| F3 | 31.50 | 13.45 | 12 V fan fuse. Its supply via sits between the two fuses. |
| F1 | 97.00 | 11.25 | 12 V input fuse directly under TP1, fed by a straight 1.35 mm track from J2 pin 4. |
| TP2 | 93.00 | 3.75 | 5 V input, before F2. |
| TP1 | 97.00 | 3.75 | 12 V rail, after F1. |

The nearest edge of the F2 pads is 12.575 mm from the top of the board and 0.875 mm beyond the nominal J5 plug envelope. The edge of TP2 is 1.75 mm beyond the 30 mm plug access allowance for J2. Check the actual housing, plug and cable bends. TP1 and TP2 are flat test pads.

The dot previously beside F3 was a 0.30 mm drill in the 12 V feed via. The two fan fuses now flank that via at X 28.25, Y 13.45. The fan identification bars are gone on both faces. Read the voltage and polarity labels before plugging in a fan. The connectors share the same key. “Amiga PPC” sits at X 32, Y 44 on both faces, midway in height between the plate fixings at Y 21 and 67.

Revision-checks.txt compares this board with the matching 0.12 project. Only AUX_5, FAN_5, AUX_12 and FUSED_12 were rerouted. Both boards have 903 segments and 163 vias after refilling the zones. All PCI and clock segments and vias are unchanged. The three schematic sheets retain the same circuit. R1 remains open. The bracket, module and cooling fit, PCI timing and loaded power supply all need further work.

See Mechanical/Amiga-PPC-Rev0.13-9300-16i-Silkscreen.pdf for the two 1:1 plots. The PCB and schematic checks are in Board-check.txt and ERC.txt.

## Release conditions

“12V IN / 3.3V OUT” describes U1. The 12 V supply comes from J2 pin 4 through F1. U1 feeds the local 3.3 V rail. The +5 V feed on J2 pin 1 supplies the 5 V fan via F2. “40 x 40 x 6.5 FAN / 0.8 GAP” identifies the Sunon fan and the spacer thickness in mm. The assumed worst-case fan clearance is only 0.09 mm. Check the actual stack with the PRPMC8005E-1259.

R1 is intentionally unpopulated, leaving the clock path open. PCI bus and clock route lengths exceed the target limits. The connector fit, power capacity and thermal behaviour under load, signal integrity and case alignment remain unverified. No fabrication files are supplied.
