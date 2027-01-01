# Amiga PPC Carrier · Rev 1.0

A four-layer, 32-bit PCI carrier for the **Motorola / Emerson PRPMC8005E-1259** PowerPC module. The target system is an Amiga 4000D with a BFG9060, Elbox Mediator PCI 4000 MK-IV interface, 4000Di 3V busboard and Radeon 9250.

> [!WARNING]
> **Rev 1.0 is an unbuilt prototype. Use these files for review and quotations only.** The bracket, module fit, supply under load, cooling and PCI timing still need hardware checks. Please wait for those results before ordering boards or connecting hardware.
>
> **The PrPMC needs a 3.3 V PCI clock.** Neither the Mediator's 3V marking nor the slot key establishes the clock voltage. Verify the waveform before fitting the processor. See the [review checklist](REVIEW.md) and [safety notice](DISCLAIMER.md).

[**Download Rev 1.0**](Amiga-PPC-v1.0.zip) · [Browse project files](Amiga-PPC-v1.0/) · [Clock options](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Clock-Options.pdf) · [1:1 fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) · [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Review checklist](REVIEW.md)

![Front of the Rev 1.0 carrier with the passive link fitted beside the fan window and the fan plate attached](Amiga-PPC-v1.0/Reference/Front.png)

## One board, two clock options

This **dual-mode Rev 1.0** has a 45° footprint for U2 beside the fan opening. Look for **FIT ONE ONLY** next to the LK1 and R8 legend. Earlier Rev 1.0 files used a different link. Keep the PCB, Gerbers, parts and assembly files from this version together.

| Build | Fit | Leave empty | Clock path |
| --- | --- | --- | --- |
| [Passive](Amiga-PPC-v1.0/Reference/LK1-passive.png), default assembly | LK1, 0 Ω 0603 | U2, R8 and C31 to C35 | PCI B16 through LK1 to J11 pin 13. The slot voltage passes straight through. |
| [Buffered](Amiga-PPC-v1.0/Reference/LK1-buffered.png), for bench evaluation | U2 Renesas 2305-1DCG, C31 100 nF X7R 0603 and R8 0 Ω 0603 | LK1 and C32 to C35 | PCI B16 feeds U2 pin 1. CLK4 on pin 7 drives J11 pin 13 through R8. |

**Fit exactly one of LK1 and R8.** Both have separate pads. There is no copper link to cut. Leaving both resistors out disconnects the module clock. Disconnect all power and remove the carrier and PrPMC before changing modes. Use the [assembly notes](Amiga-PPC-v1.0/Assembly/Assembly-notes.txt).

**C35 stays empty in both builds.** It connects CLKOUT on U2 pin 8 to ground through a future capacitor. The PLL takes feedback at this pin. Choose a value only if measurements show that the phase needs adjusting. The unpopulated footprint allows that work on the same board.

The [clock routes](Amiga-PPC-v1.0/Reference/Clock-lengths.csv) stay on the front layer with no vias. The passive route measures **119.196 mm**. The buffered route has **65.983 mm** from B16 to REF and **46.290 mm** from CLK4 through R8 to J11. These lengths describe PCB geometry. Neither option has verified timing. See [electrical checks](REVIEW.md#electrical-checks) for the PCI limits and test conditions.

## Project files

| Task | Files |
| --- | --- |
| Check the bracket and PrPMC | Print the [four-page fit check](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Verify both 50 mm scales on each page. Use the [fixing coordinates](Amiga-PPC-v1.0/Reference/Hardware-pads.csv) alongside it. |
| Edit the design | Extract the project and open [Amiga-PPC.kicad_pro](Amiga-PPC-v1.0/KiCad/Amiga-PPC.kicad_pro) in KiCad 10. Keep the local symbols, footprints and models together. Sheet 4 covers the clock. Crosses mark parts omitted from the passive build. |
| Review the circuit | [Schematic](Amiga-PPC-v1.0/Assembly/Schematic.pdf) · [Pin map](Amiga-PPC-v1.0/Reference/Amiga-PPC-PinMap.csv) · [Signal pairs](Amiga-PPC-v1.0/Reference/SignalPairs.csv) · [Track lengths](Amiga-PPC-v1.0/Reference/Route-lengths.csv) · [Layer plots](Amiga-PPC-v1.0/Checks/Plot-review.pdf) |
| Check the parts | [Passive BOM](Amiga-PPC-v1.0/Assembly/BOM.csv) · [Clock option differences](Amiga-PPC-v1.0/Assembly/PLL-option-BOM.csv) · [Silkscreen](Amiga-PPC-v1.0/Reference/Silkscreen.pdf) · [Hardware for two](Amiga-PPC-v1.0/Assembly/Hardware-for-two.csv) |
| Check the passive assembly | [Passive stencil](Amiga-PPC-v1.0/Assembly/Paste/) · [44 surface-mount placements](Amiga-PPC-v1.0/Assembly/SMT-placement.csv) · [Three through-hole headers](Amiga-PPC-v1.0/Assembly/Through-hole-headers.csv) |
| Check the buffered assembly | [Buffered stencil](Amiga-PPC-v1.0/Assembly/Buffered/Paste/) · [46 surface-mount placements](Amiga-PPC-v1.0/Assembly/Buffered/SMT-placement-PLL.csv) · [The same three headers](Amiga-PPC-v1.0/Assembly/Through-hole-headers.csv) |
| Obtain a bare-board quotation | Send the [Gerbers and drills](Amiga-PPC-v1.0/Amiga-PPC-Rev1.0-PLL-option-Gerbers.zip) with the [fabricator notes](Amiga-PPC-v1.0/Fabricator-notes.txt). The same bare board serves both options. The ZIP excludes paste and placement files. |
| Verify the files | [Clock checks](Amiga-PPC-v1.0/Checks/Clock-review.txt) · [ERC](Amiga-PPC-v1.0/Checks/ERC.txt) · [DRC after zone refill](Amiga-PPC-v1.0/Checks/DRC-refill.txt) · [Buffered assembly DRC](Amiga-PPC-v1.0/Checks/DRC-buffered-model.txt) · [SHA-256 checksums](Amiga-PPC-v1.0/SHA256SUMS.txt) |

The [Mouser](Amiga-PPC-v1.0/Assembly/Mouser-two-carriers.csv) and [DigiKey](Amiga-PPC-v1.0/Assembly/DigiKey-two-carriers.csv) lists are alternatives for two passive carriers. If you already have the earlier 46 parts per board, add one **Yageo RC0603JR-070RL** per carrier. The buffered build moves that resistor to R8 and adds U2 and C31. Keep the two stencil and placement sets separate. Raw KiCad paste plots can include unpopulated sites.

## Power and cooling

Use the same switched PSU as the host. The Berg connector J2 supplies 12 V through F1 to the Murata U1 converter. Its local 3.3 V output feeds J12 and the optional U2. The PCI slot supplies the signalling voltage (VIO). The fixed slot 3.3 V rail stays separate from the local supply. Ground is common.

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
