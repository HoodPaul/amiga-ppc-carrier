# Amiga PPC Carrier · Rev 1.0

**LK1 · 1 January 2027 · Untested prototype.** This package is for review and quotation only. Read the [hardware checklist](https://github.com/HoodPaul/amiga-ppc-carrier/blob/main/REVIEW.md) and [safety notice](https://github.com/HoodPaul/amiga-ppc-carrier/blob/main/DISCLAIMER.md) before use.

## First checks

1. Print pages 1–4 of the [1:1 fit check](Amiga-PPC-Rev1.0-Fit-Check.pdf) on landscape A4 at 100%. Check both 50 mm bars on each page. Compare the LSI 9300-16i bracket, module and fan plate with the templates and [hole coordinates](Reference/Hardware-pads.csv). Use page 3 for the module with its connectors facing up. Page 5 compares the published silkscreen with two proposed alternatives.
2. Open [the KiCad project](KiCad/Amiga-PPC.kicad_pro) in KiCad 10 with its standard libraries. Keep the project libraries and models together. The rectangular component frames are board graphics. Move them with the parts if editing.
3. Review [the clock link](Amiga-PPC-Rev1.0-LK1.pdf), [the schematic](Assembly/Schematic.pdf), [the connector map](Reference/Amiga-PPC-PinMap.csv) and [the route lengths](Reference/Route-lengths.csv). Check the clock voltage, waveform and timing on the intended hardware before fitting the module.

## LK1

Leave LK1 intact and unpopulated. The existing vertical 0.18 mm front track connects B16 to J11 pin 13 and forms the bridge. The [local footprint](KiCad/Artwork.pretty/CLK_Link_0603_Cut.kicad_mod) adds two lands on the same CLK net, a mask opening and two white cut marks. Keep the track through both pads if editing. The footprint alone does not provide continuity.

The link centre is 56.655 mm from the left and 87.350 mm down from the top of the carrier. It lies just under the nominal module edge. Cutting the link interrupts the PCI clock. LK1 provides no voltage conversion.

**Restoring LK1.** To restore the clock after a cut, disconnect power and remove the carrier and PrPMC. Solder one 0 Ω 0603 (1608 metric) resistor across the two LK1 pads. Check continuity from PCI B16 to J11 pin 13 and check for shorts to adjacent contacts before reconnecting power.

## Assembly and fabrication

- [Silkscreen](Reference/Silkscreen.pdf) shows the front on page 1 and rear on page 2. Check the [46 positions](Assembly/KiCad-positions.csv) against the [BOM](Assembly/BOM.csv), [pad map](Assembly/Pad-map.csv) and [assembly notes](Assembly/Assembly-notes.txt). LK1 has no fitted part or paste. Reset and all six [test point connections](Checks/Test-points.csv) are unchanged. The rear now shows just TP5 (local 3.3 V at J12) and TP6 (ground) beside those two pads.
- For a quote, supply the [Gerber ZIP](Amiga-PPC-v1.0-Gerbers.zip), [fabricator notes](Fabricator-notes.txt) and [drawing on page 1](Amiga-PPC-W4-P1-Prototype-Plan.pdf#page=1). The eleven files in [Fabrication](Fabrication/) match the ZIP. Stencil layers are separate in [Assembly/Paste](Assembly/Paste/).
- [Comparison](Checks/LK1-comparison.txt) records the differences. Inspect the [layer plots](Checks/Plot-review.pdf), [profile DXF](Checks/Panel-outline.dxf) and [drill report](Checks/Drills.txt) together. The DXF contains profile centrelines only. Use both drill files for the holes.
- The physical board, KiCad title blocks and Gerber project headers all use **Rev 1.0**. W4, P1 and S1 identify earlier routing, panel and silkscreen work. LK1 identifies the clock link.
- Run `sha256sum -c SHA256SUMS.txt` from this folder to verify the package. Check [DRC](Checks/DRC.txt), [refilled DRC](Checks/DRC-refill.txt) and [ERC](Checks/ERC.txt) for ignored rules. These reports cannot establish electrical operation or mechanical fit.

Paul of UK Computing Limited and Jon of JMC Electronics developed this carrier with AI assistance through Codex. Please retain the UK Computing and JMC artwork and credits. See the [attribution and reproduction terms](https://github.com/HoodPaul/amiga-ppc-carrier/blob/main/NOTICE.md).
