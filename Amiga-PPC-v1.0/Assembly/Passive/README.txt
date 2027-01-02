Amiga PPC Carrier | Rev 1.0 | Unbuffered alternative

Use only with a verified 3.3 V PCI clock. LK1 passes the slot clock directly to the PrPMC. It provides no voltage conversion.

Fit the common components and one 0 ohm 0603 resistor at LK1. Leave U2, R8 and C31 to C35 empty. Fit C3 and leave C36 (100u OPT) empty as on the buffered build. Keep paste off both C36 pads. Never fit both LK1 and R8. For hand-link instructions see ../Assembly-notes.txt.

Use BOM-upload-Passive.csv, SMT-placement-Passive.csv and both stencil plots in this folder's Paste directory. There are 31 top and 13 bottom SMT placements. Fit the same three headers as the buffered version using ../Through-hole-headers.csv. Do not combine the two sets of assembly files.

BOM-Passive.csv gives quantities for one and two unbuffered boards. The Mouser and DigiKey lists each cover one buffered and one unbuffered board. The Farnell-UK.csv reference lists LK1 as 9233130 for this build. Leave all optional capacitors empty. Check voltages, clock and timing before fitting the processor. See ../Assembly-notes.txt for all assembly and inspection steps.
