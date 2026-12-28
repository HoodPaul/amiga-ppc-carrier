# Amiga PPC Carrier v1.0

UK Computing Ltd and JMC · 28 December 2026 · Rev 1.0

This is the approved W4-P1-S1 artwork for the first prototype. Check the actual PRPMC8005E-1259 and LSI 9300-16i bracket before ordering. The carrier has yet to be built and tested.

## Files to use

| Task | File |
| --- | --- |
| Check the lettering | [Silkscreen proof](Amiga-PPC-W4-P1-S1-Silkscreen.pdf). Print pages 1 and 3 at 100% on A4 landscape. Compare the 50 mm scale with a ruler. Page 2 enlarges the power and socket areas. |
| Identify a part | [All 46 references](Assembly/Silkscreen.csv), [bill of materials](Assembly/BOM.csv) and [placement notes](Assembly/Assembly-notes.txt). The front has 33 parts and the rear has 13. |
| Edit the board | Open [Amiga-PPC.kicad_pro](KiCad/Amiga-PPC.kicad_pro) in KiCad 10 with the standard libraries installed. Keep the local libraries and models alongside the project. The added rectangular frames are board graphics. Move them with the associated parts when editing. |
| Confirm physical fit | Print page 2 of the [prototype plan](Amiga-PPC-W4-P1-Prototype-Plan.pdf) at actual size. Check the [fixing positions](Reference/Hardware-pads.csv), connector pegs and standoffs against the hardware. |
| Review the circuit | [Electrical review](Amiga-PPC-Rev0.19-W4-Electrical-Review.pdf), [schematic](Assembly/Schematic.pdf), [pin map](Reference/Amiga-PPC-PinMap.csv) and [current layer plots](Checks/Plot-review.pdf). |
| Request a bare-board quote | Use [Amiga-PPC-v1.0-Gerbers.zip](Amiga-PPC-v1.0-Gerbers.zip) with the [drawing](P1-Fabrication-Drawing.pdf) and [fabricator notes](Fabricator-notes.txt). The 11 files are also unpacked in Fabrication. Paste layers are separate in Assembly/Paste. |
| Check the first build | Follow page 5 of the prototype plan and keep [test readings](Checks/Test-points.csv). Confirm the supplies and PCI clock before fitting the module. |

## How to read the revision numbers

The board says **Rev 1.0**. The KiCad board and Gerbers retain the approved engineering identifier **0.19-W4-P1-S1**. The schematic retains **0.19-W4-P1**. This preserves the checked source files and artwork exactly.

W4 documents the circuit and routing. P1 sets the profile, mask and perforations. S1 supplies the final component references, values, outlines and polarity markings. Use the S1 proof for lettering wherever an earlier illustration differs.

The [comparison report](Checks/Comparison.txt) records the change from P1. All four copper layers, both solder masks, both paste layers, the profile and both drill files match P1 apart from export headers. The IPC-D-356 netlist and placement list match byte for byte. [P1 verification](Checks/P1-verification.txt) records the earlier mechanical checks. These checks cover the files. Physical fit, PCI timing, power under load and thermal performance still require hardware.

Use `sha256sum -c SHA256SUMS.txt` from this directory to check the files after downloading.
