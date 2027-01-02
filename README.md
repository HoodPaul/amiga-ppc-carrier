# Amiga PPC Carrier · Rev 1.0

A four-layer, 32-bit PCI carrier for the **Motorola / Emerson PRPMC8005E-1259** PowerPC module. The target system is an Amiga 4000D with a BFG9060, Elbox Mediator PCI 4000 MK-IV interface, 4000Di 3V busboard and Radeon 9250.

> [!WARNING]
> **Rev 1.0 is an unbuilt prototype. Use these files for review and quotations only.** The bracket, module fit, supply under load, cooling and PCI timing still need hardware checks. Please wait for those results before ordering boards or connecting hardware.
>
> **The PrPMC needs a 3.3 V PCI clock.** Neither the Mediator's 3V marking nor the slot key establishes the clock voltage. Verify the waveform before fitting the processor. See the [review checklist](REVIEW.md) and [safety notice](DISCLAIMER.md).

[**Download Rev 1.0**](Amiga-PPC-v1.0.zip) · [Browse project files](Amiga-PPC-v1.0/) · [Clock options](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Clock-Options.pdf) · [1:1 fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) · [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Review checklist](REVIEW.md)

![Rev 1.0 with the buffered clock fitted next to the fan window and the fan plate attached](Amiga-PPC-v1.0/Reference/Front.png)

## One board, two clock options

**Buffered is the recommended build.** The Renesas 2305-1DCG accepts a 5 V clock at REF when powered and drives a new clock from the local 3.3 V supply. This avoids feeding a possible 5 V slot clock directly into the PrPMC. It affects CLK only. Check power sequencing, PLL lock and timing on the intended host. The secondary direct path requires a verified 3.3 V clock.

| Build | Fit | Leave empty | Clock path |
| --- | --- | --- | --- |
| [**Buffered**](Amiga-PPC-v1.0/Reference/LK1-buffered.png) (default) | U2 Renesas 2305-1DCG, R8 0 Ω, C31 100 nF X7R, C35 15 pF C0G | LK1, C32–C34 and C36 | PCI B16 feeds U2 pin 1. CLK4 on pin 7 drives J11 pin 13 through R8. |
| [Unbuffered](Amiga-PPC-v1.0/Reference/LK1-passive.png) (passive alternative) | LK1 0 Ω | U2, R8, C31–C35 and C36 | PCI B16 feeds J11 pin 13 directly through LK1. |

**FIT ONE ONLY** refers to the two clock paths. Use one 0603 zero-ohm resistor at R8 or LK1. The [assembly notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt) also cover a manual solder bridge at the selected position. Never close both links. With both open there is no module clock. Disconnect power and remove the carrier and module before changing options.

**C35 is a provisional 15 pF C0G capacitor** at the CLKOUT feedback pin (U2 pin 8) on the buffered assembly. Validate the phase under load before considering a different value. Leave C32, C33 and C34 empty in both assemblies.

**Match the front stencil to the board.** Several layouts carry the Rev 1.0 marking. In this download C1 and C2 sit vertically, with both centres 8.05 mm below the top edge. The [12 V feed from C2 to U1](Amiga-PPC-v1.0/Reference/Top-Routing.pdf) is a single 45° trace. Front stencils and placement files from layouts with different C1 and C2 positions will misalign the capacitors. Use the files in this download for your chosen clock option.

The [clock routes](Amiga-PPC-v1.0/Reference/Clock-lengths.csv) stay on the front layer with no vias. The buffered input measures **65.983 mm** to REF and the output **46.290 mm** from CLK4 to J11. The direct route measures **119.196 mm**. Neither path has been timed on the hardware. See [electrical checks](REVIEW.md#electrical-checks) for test conditions.

## Project files

| Task | Files |
| --- | --- |
| Check the bracket and PrPMC | Print the [four-page fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Verify both 50 mm scales on each page. Use the [fixing coordinates](Amiga-PPC-v1.0/Reference/Hardware-pads.csv) alongside it. |
| Edit the design | Extract the package and open [Amiga-PPC.kicad_pro](Amiga-PPC-v1.0/KiCad/Amiga-PPC.kicad_pro) in KiCad 10. Keep the local symbols, footprints and models together. Sheet 4 covers the clock. Crosses mark parts omitted from the buffered build. |
| Review the circuit | [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Pin map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) · [Signal pairs](Amiga-PPC-v1.0/Reference/SignalPairs.csv) · [Track lengths](Amiga-PPC-v1.0/Reference/Route-lengths.csv) · [Layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf) · [Power routing](Amiga-PPC-v1.0/Reference/Top-Routing.png) |
| Compare the parts | [Clock option differences](Amiga-PPC-v1.0/Assembly/PLL-option-BOM.csv) · [Silkscreen](Amiga-PPC-v1.0/Reference/Silkscreen.pdf) · [Hardware for two](Amiga-PPC-v1.0/Assembly/Hardware-for-two.csv) · [Three through-hole headers](Amiga-PPC-v1.0/Assembly/Through-hole-headers.csv) |
| **Buffered (recommended)** | [BOM](Amiga-PPC-v1.0/Assembly/BOM.csv) · [Assembly upload](Amiga-PPC-v1.0/Assembly/BOM-upload.csv) · [**Gerbers + both paste layers**](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Buffered-Gerbers-Paste.zip) · [Paste only](Amiga-PPC-v1.0/Assembly/Paste/) · [47 SMT placements](Amiga-PPC-v1.0/Assembly/SMT-placement.csv) |
| Unbuffered (secondary) | [BOM](Amiga-PPC-v1.0/Assembly/Passive/BOM-Passive.csv) · [Assembly upload](Amiga-PPC-v1.0/Assembly/Passive/BOM-upload-Passive.csv) · [**Gerbers + both paste layers**](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Unbuffered-Gerbers-Paste.zip) · [Paste only](Amiga-PPC-v1.0/Assembly/Passive/Paste/) · [44 SMT placements](Amiga-PPC-v1.0/Assembly/Passive/SMT-placement-Passive.csv) |
| Obtain a bare-board quotation | Send the [Gerbers and drills](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-PLL-option-Gerbers.zip) with the [fabricator notes](Amiga-PPC-v1.0/Fabricator-notes.txt). The same bare board serves both options. The ZIP excludes paste and placement files. |
| Verify the files | [Clock checks](Amiga-PPC-v1.0/Checks/Clock-review.txt) · [Buffered ERC](Amiga-PPC-v1.0/Checks/ERC.txt) · [Buffered DRC](Amiga-PPC-v1.0/Checks/DRC-refill.txt) · [Unbuffered ERC](Amiga-PPC-v1.0/Checks/ERC-passive-model.txt) · [Unbuffered DRC](Amiga-PPC-v1.0/Checks/DRC-passive-model.txt) · [SHA-256 checksums](Amiga-PPC-v1.0/SHA256SUMS.txt) |

**For a stencil or assembly quotation**, choose the buffered or unbuffered ZIP above. Each contains the same 11 bare-board files plus one front and one rear paste Gerber. Send the matching BOM and placement CSVs separately for assembly. The two front stencils differ at the clock components. See [handling and assembly checks](REVIEW.md#fabrication-and-assembly-checks) for panel rails, alignment and the top edge.

The [Mouser](Amiga-PPC-v1.0/Assembly/Mouser-two-carriers.csv) and [DigiKey](Amiga-PPC-v1.0/Assembly/DigiKey-two-carriers.csv) lists each cover **one buffered and one unbuffered prototype**. Use either supplier list for the pair. Deduct any parts you source separately from Farnell. The two variants share a bare board. Keep each stencil with its own placement file. A raw KiCad paste export can include empty sites.

The [Farnell UK parts list](Amiga-PPC-v1.0/Assembly/Farnell-UK.csv) covers the clock parts sourced from Farnell and the optional capacitors. The quantities are per board. Farnell supplies U2 as **2305-1DCG8** on cut tape. Use one 0 Ω link per board, at R8 or LK1.

**Leave C32–C34 and C36 empty on both builds.** The 10 pF parts are spares for clock tests. The 47 µF and 100 µF polymer capacitors are alternatives for the same C36 pads. All optional rows have zero quantity in the [buffered](Amiga-PPC-v1.0/Assembly/BOM.csv) and [unbuffered](Amiga-PPC-v1.0/Assembly/Passive/BOM-Passive.csv) BOMs.

## Power and cooling

**Connect the four-pin floppy power lead to J2 before switching on.** Without it, the PCI bus can drive an unpowered module or clock buffer. Disconnect mains power before changing the lead. See the [power checks](REVIEW.md#bus-power-and-parts).

Use the same switched PSU as the host. The Berg connector J2 supplies 12 V through F1 to the Murata U1 converter. Its local 3.3 V output feeds J12 and the optional U2. The PCI slot supplies the signalling voltage (VIO). The fixed slot 3.3 V rail stays separate from the local supply. Ground is common.

**Fit C3 and leave C36 empty on both builds.** The [front pads](Amiga-PPC-v1.0/Reference/C36.png) marked `C36` and `100u OPT` to the right of C3 allow extra filtering on the local 3.3 V supply if [bench tests](REVIEW.md#bench-checks-after-fabrication) show a need. The assembly uploads, placement files and stencils omit C36.

| Probe pads | Location | What to measure |
| --- | --- | --- |
| TP1, TP2 | Front, near F1 | Fused 12 V and auxiliary 5 V respectively |
| TP3, TP4 | Front, near U1 | Local 3.3 V and ground |
| TP5, TP6 | Rear, near J12 | Module 3.3 V and ground |

Fit both right-angle, two-pin JST XH headers (2.50 mm pitch). Use only the header matching the fan voltage. Pin 1 is ground and pin 2 is positive. Verify the lead polarity.

| Header | Feed | Fan option |
| --- | --- | --- |
| J5 | J2 pin 1, 5 V through F2 | Sunon MF40060V2-1000U-A99 with 0.8 mm spacers |
| J6 | J2 pin 4, 12 V through F1 and F3 | Noctua NF-A4x10 FLX for the top slot, subject to [clearance checks](REVIEW.md#fan-options) |

The 214 × 100 mm panel includes a 52 × 76.75 mm detachable plate. Viewed from the front, turn the detached plate 90° anticlockwise and fit it behind the carrier with the opening towards the bracket. The fan centre is X65, Y52.5 mm from the top left of the carrier.

![Rear of the carrier before separating the fan plate](Amiga-PPC-v1.0/Reference/Rear.png)

## Earlier studies

The [earlier Rev 1.0](https://github.com/HoodPaul/amiga-ppc-carrier/tree/39f89f51e273b512aafb8abd5adfd725a869a88e) predates the dual-mode clock. The [pre-LK1 snapshot](https://github.com/HoodPaul/amiga-ppc-carrier/tree/9b9804771e92d74042eca8a6a73c97bfe7717a22) retains the original layouts, LSI bracket studies and electrical review. Use those files for background only.

## Reproduction

**Hobbyist project. Build and use at your own risk.** We developed the design with AI assistance under human guidance. Check the files independently before manufacturing or assembly.

You may make this board or have it made for **personal and non-commercial use only**. We charge no licence fee. Please [contact us](https://ukcomputing.co.uk/contact-us/) for permission before selling boards or kits or making any other commercial use of the design. See the [reproduction terms](NOTICE.md#permission-to-reproduce).

## Attribution

**Paul of UK Computing Limited** and **Jon of JMC Electronics** collaborated on this project with **AI assistance through Codex**. The collaborators ask that the UK Computing and JMC artwork remains in its existing positions on shared versions and manufactured boards derived from this design, with the project and template credits retained. See [attribution and supplied artwork](NOTICE.md).

## Related projects

- [A4000D build diary](https://hoodpaul.github.io/amiga-builds/builds/a4000d.html) follows the Mediator build this carrier is intended for.
- [Amiga 4000D IDE expansion](https://github.com/HoodPaul/amiga-4000d-ide-expansion) adds two IDE headers and retains the floppy connection in the same desktop build.
- [Amiga 72-pin FPM SIMM (1M×16)](https://github.com/HoodPaul/amiga-72pin-fpm-simm-1mx16) covers 4 MB and 8 MB SIMMs for the A4000 motherboard.
- [Amiga case fittings](https://github.com/HoodPaul/amiga-3d-prints) includes drive trays, port brackets and mounting parts for the A4000D.

[Browse all our public Amiga projects on GitHub](https://github.com/search?q=user%3AHoodPaul+topic%3Aamiga+fork%3Atrue+is%3Apublic&type=repositories)
