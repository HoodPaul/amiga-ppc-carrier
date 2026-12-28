# Amiga PPC Carrier | Rev 1.0 | W4-P1

28 December 2026 · UK Computing Ltd and JMC

The electrical reviewer reported no issues with W4. This is a first prototype package for the PRPMC8005E-1259, Amiga 4000D, BFG9060 and Mediator 4000Di 3V / MK-IV. No hardware results are claimed.

## Use the files

1. Open Amiga-PPC-W4-P1-Prototype-Plan.pdf. Print page 2 at 100% and check both scales, the actual module and the LSI 9300-16i bracket before ordering. The 85 mm bracket pitch and offsets remain provisional. Confirm the stack, fan and rear hardware clearance.
2. For the bare-board quote upload just Amiga-PPC-W4-P1-Gerbers.zip. Supply P1-Fabrication-Drawing.pdf separately and paste Fabricator-notes.txt into the order notes. Ask the fabricator to confirm the panel, ENIG edge option, selective 45° bevel, actual stack-up, socket locating tolerances and CAM preview. The complete project ZIP is for local use.
3. If ordering five bare panels, build one first. A panel yields one carrier with a matching fan plate. The two supplier lists are alternatives for populating two boards. For outsourced assembly provide the manufacturer with the assembly notes and requested BOM, placement and stencil files separately.
4. Use page 5 of the plan for first-article tests. Confirm host clock voltage, timing, power ramp, fuse and loaded output before risking the processor module. Compare a second system only after the first one passes.

## What changed

The W4 source archive is preserved separately. P1 changes only manufacturing details and labels in the engineering files. The PCI contact field has a common mask opening on each face. The allowance to share solder mask is local to the paste-free J1 edge connector. Twenty-four breakaway hole positions shift by 0.06 or 0.12 mm. The six centre holes stay put. This increases each web from 0.30 to 0.36 mm. No signal, power, fan position, fixing pattern, bevel angle, electronic component or board outline was changed. The silkscreen remains Rev 1.0.

## Archive guide

* KiCad contains the editable project and local libraries. Open Amiga-PPC.kicad_pro in KiCad 10 with standard libraries installed. The original W4 data and its review PDF remain separate.
* Fabrication is the unpacked content of the 11-file board archive. GTL / G1 / G2 / GBL are L1 through L4 in order. GTS / GBS are solder masks, GTO / GBO are legends, GM1 is the only routing profile. The two DRL files contain plated and non-plated holes respectively. Do not add the reference DXF to the upload.
* Assembly contains the P1 schematic, paste Gerbers, BOM, component and pad locations. Review Assembly-notes.txt first. The fan, leads, fixings, bracket and module are separate.
* Checks contains the test netlist, hole maps, board checks, design rule reports and verification notes. Plot-review.pdf is a KiCad reference plot. The Gerbers are authoritative. Compare the supplier's rendered proof with the drawing before committing.
* Reference contains the P1 renders and the inherited W4 wiring, lengths, mounting and clearance tables. Length deltas in Route-lengths.csv are W4 vs W3B. P1 routing is identical to W4.
* SHA256SUMS.txt covers the files in this pack except itself.

PCI timing and CLK tolerance remain outside the scope of KiCad electrical checks. The local module rail is fed from J2 +12 V through F1 and U1. VIO still comes from the slot. Test separately and use the host PSU for both the carrier and Mediator in service. Do not connect or disconnect J2 with power on.
