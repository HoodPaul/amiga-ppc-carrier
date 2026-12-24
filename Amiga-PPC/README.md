# Amiga PPC – Rev 1.0

**Engineering draft 0.13  |  24 December 2026  |  Amiga 4000D  •  Mediator 4000Di  •  PRPMC8005E-1259**

**Do not fabricate, assemble or power this study.** The label Rev 1.0 identifies the intended hardware. The PCI layout needs further engineering, and the ordered module was unavailable for a fit check.

Extract the whole folder and open **Amiga-PPC.kicad_pro** in KiCad 10. The three-sheet schematic and four-layer board are linked. Keep the project libraries and Models folder together and install the standard KiCad 10 libraries. The front is the component side with the bracket at left. F.Fab shows mechanical envelopes. Cmts.User shows estimated module features for checking, based on a diagram rather than measured coordinates. Use Dwgs.User for panel notes.

## Choose the bracket layout

The archive contains two independent KiCad 10 projects. Open one project at a time. Each uses the same schematic and the same new power and Sunon markings.

- **Amiga-PPC/Amiga-PPC.kicad_pro** retains the provisional 9361-8i fixing pattern on 53.90 mm centres. The 13-page review, silkscreen proof and dimensions in this folder apply to this layout.
- **9300-16i-study/Amiga-PPC.kicad_pro** uses the 85.00 mm pitch from the supplied listing, pending measurement. See Amiga-PPC-Rev0.13-9300-Fit.pdf there for the gauge on page 1 and the revised board on page 2.

Check the actual bracket before choosing a layout. Use the matching project so each fixing has a grounded pad and a copper keepout.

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

## Files and checks

- The review PDF includes the render, clearance assumptions, front and rear copper maps, a full-size fit template on page 5, supply and mounting notes on page 6, voltage key and slot routing diagrams on pages 7 and 8, a full-size 9361-8i bracket gauge on page 9, a power lead and component summary on page 10 and schematic sheets on pages 11 to 13. Print pages 5 and 9 individually on A4 landscape at actual size. Check the 100 mm reference first.
- Mechanical contains a DXF exported from Edge.Cuts, plus fan-centred window and plate detail drawings in mm. The CAD drawing uses KiCad coordinates. Use the top-left corner of the main board as the local datum, X right and Y down. The corner in PCB Editor is (40, 45) mm.
- Amiga-PPC-PinMap.csv covers every edge and module position. SignalPairs.csv and Route-lengths.csv identify the 55 direct pairs and split clock. Each direct route was walked from the finger to its intended endpoint and checked at layer changes. Lengths exclude via barrels, connector bodies and the module. Clock measures the sum of the two copper sections, excluding R1.
- Mount-checks.csv compares first-pass outer tracks and via annuli to the mounting keepouts. KiCad checks pad clearance independently. Mechanical clearance of heads, nuts and tools must still be confirmed.
- Components.csv is a candidate parts list. Verification.txt and ERC.txt describe the circuit checks. Board-check.txt is the full KiCad PCB report. Regenerate checks after edits.
- The simplified VRML bodies for U1, J2 and the PMC sockets are visual aids. The render omits the module, wiring harness, fan, spacers, key, screw heads and bracket. Copper colours are illustrative.

## Silkscreen revision 0.13

The physical legend remains Rev 1.0. Compare the two faces in Mechanical/Amiga-PPC-Rev0.13-9361-8i-Silkscreen.pdf. Print at actual size on A4 landscape. The 100 mm bar is there to check scale. The printed board has white lettering on a black solder mask. Black on paper makes the proof readable.

- **Layout.** The name is vertical beside the vents. The revision is next to the bracket foot. PrPMC / 32-bit PCI is centred above the fan opening. The 17 mm UK Computing symbol and 22.5 mm JMC logo share a vertical centreline at X 145.25 mm. The previous dividing rule and both redundant fan labels have been removed.
- **Print settings.** The 61 standard labels on the two faces use KiCad stroke text at 1.20 mm height and width with 0.20 mm strokes. Rev 1.0 and the bus description use 1.50/0.25 mm. The vertical title uses 3.10/0.54 mm. The design rules enforce minimum text height 1.00 mm, stroke 0.15 mm and silkscreen clearance 0.15 mm. The board copy uses a minimum 0.15 mm for printed outlines. Recheck outlines after updates from the standard footprint libraries. Logos use solid polygons. Fine points of the monitor and cog artwork may soften in print. Inspect the manufacturer's proof before release.
- **Power.** “12V IN / 3.3V OUT” identifies the converter. J2 pin 4 supplies +12 V through F1 to U1. U1 produces the 3.3 V module rail for J12. The “NO SLOT 3V3” legend distinguishes this from the separate PCI slot bypass network. J2 pin 1 supplies +5 V to the J5 fan circuit via F2. Never apply 3.3 V to J2.
- **Fan fit.** “40 x 40 x 6.5 FAN / 0.8 GAP” describes the nominal Sunon MF40060V2-1000U-A99 and the spacer thickness between the detached plate and the carrier, in mm. At the assumed worst case the fan projects 6.80 − 1.44 − 0.75 = 4.61 mm above the board. The assumed 4.70 mm envelope leaves just 0.09 mm. Check the real stack, fastener height, heatsink and blade clearance with no power connected.

The print dimensions use the published [JLCPCB capability table](https://jlcpcb.com/capabilities/pcb-capabilities), [PCBWay text guidance](https://www.pcbway.com/helpcenter/design_instruction/How_to_make_my_silkscreen_clear_and_beautiful_on_PCB__.html) and [PCBWay opening clearance](https://www.pcbway.com/helpcenter/Engineering_Questions/Spacing_between_silkscreen_and_openings.html).

## Right-facing connectors retained from 0.10

All three horizontal headers point right (+X) on the component side, with the PCI contacts at the bottom. Push plugs in from the right towards the bracket. The wires leave towards the right. All three header centrelines are at Y 7.50 mm. The numbering and nets are unchanged from 0.9.

| Header | Pin row X | Pin 1 Y | Pins from top to bottom | Planned plug access from row |
| --- | ---: | ---: | --- | ---: |
| J5, 5 V fan | 9.00 | 8.75 | 2 +5 V, 1 GND | 22 mm |
| J6, 12 V fan | 35.50 | 8.75 | 2 +12 V, 1 GND | 22 mm |
| J2, Berg input | 60.50 | 3.75 | 1 +5 V, 2 GND, 3 GND, 4 +12 V | 30 mm |

- The two JST bodies span Y 3.80 to 11.20 and X 6.70 to 18.20 / 33.20 to 44.70. The TE header spans X 58.30 to 71.80 and Y 2.50 to 12.50. All dimensions are nominal in mm. Component bodies sit inside the top edge and above the proposed module boundary at Y 15.50.
- The Cmts.User layer marks space in front of the mouths. The access lengths above include the header projection from the pin row. Allow 8.4 mm width for each JST plug and 13 mm for the floppy plug. The nearest obstructions measured from each row are 24.2 mm for J5, 22.8 mm for J6 and 34.475 mm for J2, using the adjacent plastic or F1 pad boundary. The test pads are flat. Check probe access with the cable fitted.
- Check insertion, removal and cable bends with an unpowered mock-up of the actual parts, module, lid and neighbouring card. Pay particular attention to the wire run past the next connector. Do not force the plug or pull on wires. Route the selected fan lead clear of the fan aperture, sharp edges, screw heads and heatsink. Page 5 gives a full-size paper guide. Page 10 shows the Berg polarity.
- The board outline, both ground plane boundaries, PCI and PMC routing, plated hardware, mounting clearances, regulator placement and 3.3 V trunk are retained. The electrical schematic has remained unchanged since 0.9 apart from the title-block revision. Physical-checks.txt records the comparison and nominal clearances. The LSI bracket and PRPMC8005E-1259 still require physical fit checks.

## Retained geometry and supply

- **Straight lower edge.** A single straight cut runs at Y 91.24 mm from X 15.00 to 36.27 mm. The straight length is 21.27 mm. The support corner has a 1.00 mm radius, and the PCI corner has a 0.50 mm radius. The 14.00 mm support, 22.77 mm opening, two keyways and all finger positions are unchanged. The PCI wall still starts at Y 91.74 mm. Compare the relieved corner with the actual slot housing before release.
- **Clearance.** The nominal gap from the exposed MH2 pad to the new edge is 0.99 mm. The hole wall has 2.64 mm of board to the edge. Neither the front standoffs nor the provisional LSI fixings moved. The two ground plane outlines now run parallel to the cut with 0.90 mm nominal setback along its straight section. The PCI tracks and mounting pads retain their 0.9 positions.
- **Checks.** Mechanical/Profile-check.txt lists the dimension checks on the DXF and printable PDF templates. The review pages 5 and 9 remain at 1:1 when printed on A4 landscape at actual size.
- **Power.** “12V IN / 3.3V OUT” identifies the converter. J2 pin 4 supplies +12 V through F1 to U1. U1 produces the 3.3 V module rail for J12. The “NO SLOT 3V3” legend distinguishes this from the separate PCI slot bypass network. J2 pin 1 supplies +5 V to the J5 fan circuit via F2. Never apply 3.3 V to J2.

## Parts and assembly

- **Front PMC fixing holes.** MH1 and MH2 are now round Ø2.70 mm plated through holes with Ø6.00 mm isolated pads at X 17.00, Y 17.75 and 87.25 mm. Both moved 0.375 mm outwards. The 69.50 mm pitch follows the CMC host drawing in draft Figure 5-1. The lower pad now has 0.99 mm of board to the edge at Y 91.24. The rear pair remain grounded on 68 mm centres. Confirm both pairs on the actual PRPMC8005E-1259 and never force a standoff into line.
- **Floppy power.** J2 uses a TE Connectivity 171826-4 horizontal four-pin header on 2.50 mm centres. The plated bore is nominally Ø0.95 mm with a permitted finished diameter of 0.90 to 1.00 mm. Check the ±0.10 mm non-cumulative pitch tolerance, the 6.7 mm nominal body height, the lead, lid and solder tails beneath the 1.60 mm PCB. The model simplifies bends and plastic details.
- **Input numbering.** Use the ATX floppy lead table below. On this carrier pin 1 is the square pad at the top of J2. Check the actual plug, wire order and polarity with the power removed before fitting. Check for a reversed or offset connection. No reverse-polarity protection is fitted.
- **Electrical checks.** Only the auxiliary and fan circuits were rerouted. All 55 direct signal pairs, the split clock tracks and the slot supply routing are unchanged. Keep R1 open. J1 and TP1 to TP6 are PCB features excluded from the purchase list.
- **Assembly review.** Components.csv lists all 54 references, including the seven PCB features and R1. Assembly-counts.csv and Assembly-groups.csv show the 46 proposed placements grouped by function and component type. A five-board batch has 230 placements before fan and mechanical hardware. There are 33 front placements per carrier, including three through-hole headers. All 13 rear parts are identical capacitors. For pricing, compare a two-sided assembly with the cost of fitting 65 rear capacitors by hand across the batch. Check through-hole pricing separately. D1 and R7 can be omitted together to save two more placements if no status indicator is needed. Only revisit R2 to R5 after confirming the module's local test input bias.
- **PCI edge capacitors.** The 25 identical 47 nF 0603 parts are split between five VIO pins, eight fixed 5 V pins and twelve fixed 3.3 V pins. The direct tracks are 0.52 mm wide. Measured pad-edge lengths are 4.240 to 4.302 mm. See PCI-bypass-checks.csv and PCI 2.2 §4.4.2.1. Several pins on one rail may share a capacitor only if the capacitance and track rules still hold for every pin. The current buried 0.34 mm links on the fixed rails are too narrow to assume that neighbouring capacitors can simply be dropped. Verify effective capacitance and return paths separately.

## Retained outline and bracket

- **Lower edge.** The 14 mm bracket support extends 8.76 mm below the new straight edge. There is 22.77 mm between the straight walls of the support and the PCI tongue. The panel and detachable fan plate are unchanged. The main layout assumes a full-height LSI 9361-8i donor. Confirm the provisional hole pattern and socket clearance against the actual hardware.
- **Bracket.** BR1 is provisionally at (3.50, 41.27) and BR2 at (3.50, 95.17). Both are plated 3.175 mm holes with 6.00 mm grounded rings. Both inner ground planes extend into the support beneath BR2. There is no signal routing in the new section. The 29 rounded vents are unchanged. Moving a bracket hole also requires moving its keepout and rechecking the plane connection.
- **PCI fit.** Revision 0.6 corrected the nominal width of the two edge keyways from 1.78 to 1.854 mm, centred at X 52.21 and 100.47. Each wall is 0.927 mm from its centreline. The inner corners use R0.50 and the entry corners use 0.381 mm × 45° in-plane chamfers. See PCI 2.2 Figure 5-30 for the profile and tolerances. Check the fabricator can hold ±0.025 mm per wall and the 1 mm cutter geometry. The gold pads have not moved. The separate through-thickness lead-in bevel applies only to the contact tongue. Keep the bracket extension unbevelled. Confirm cutter access before release.
See Mechanical/Profile-check.txt for shape and print scale checks. No physical load or strength test has been performed.

## Electrical and mounting configuration

- **All 26 outstanding supply connections are routed.** The saved copper was checked by tracing the connected pads from each supply. SLOT_3V3 connects 12 edge pins with C19 to C30 (11 links). SLOT_5V connects 8 edge pins with C11 to C18 (7 links). VIO_SLOT connects five edge pins with C6 to C10 and J11 pins 19, 31, 45 and 57 (8 links). The two fixed positive slot rails feed bypass capacitors only. The local regulator continues to supply all nine power contacts on J12. See Physical-checks.txt for the connectivity checks.
- **Mounting.** MH3 and MH4 on the connector side connect to ground in accordance with the recommendation in IEEE 1386-2001 §5.14. Confirm that the conductive standoffs also meet grounded pads on the actual module. MH1 and MH2 at the bracket end remain isolated. Both bracket pads use the provisional 53.90 mm pattern in this revision.
- **Voltage keys.** Both key pads are grounded. Fit one mechanical voltage post after establishing the actual PCI signalling voltage. With the PCI fingers at the bottom and the component side towards you, KP1 on the left is for 3.3 V signalling and KP2 on the right is for 5 V. The key pad centres are (124, 52.5) and (140, 52.5) mm. The position identifies voltage and the post passes through an isolated hole. The post has no switching function. Choose a post for the measured stacking height and check the shank, bore and installed projection against Figure 21. No key hardware has been selected. A universal module should have both clearance holes. Never force the connectors if the key is blocked. Recheck the key and clock before changing host or slot type.
- **Clock.** Leave R1 unpopulated. Motorola specifies a 3.3 V-only PCI clock even when other PCI signals use 5 V. The zero outstanding board connections count describes copper to the individual pads of R1. It does not mean there is a usable clock.

## LSI MegaRAID SAS 9361-8i donor check

Broadcom supplies interchangeable bracket heights for the MD2 controller. The pattern is based on nominal reference dimensions, pending comparison with the actual 9361-8i full-height bracket. A replacement seller quotes 54 mm pitch. Check the screws supplied, the tab depth, the offset from the case and which PCB face the tabs sit against.

Print Mechanical/Amiga-PPC-Rev0.13-LSI-Fit.pdf or review page 9 on A4 landscape at 100%. Check the vertical 100 mm scale with a ruler. Compare the tab holes using the left view only. The right detail is enlarged three times. Use page 5 for the full carrier. Compare with a 1.6 mm mock-up before ordering. Keep the system disconnected from power during fit checks.

- The conventional PCI reference uses the notch at X 52.21 and the tips at Y 100 on this board. The attachment X is 52.21 − 48.71 = 3.50 mm. Lower Y is 100 − 12.07 + 7.24 = 95.17 mm. Upper Y is 95.17 − 53.90 = 41.27 mm. These coordinates are an inference from the standard. The actual LSI donor and fitted case will determine the final pattern.
- The upper ring clears the nearest vent by about 3.30 mm. The lower hole centre is 4.83 mm above the new edge. Its 6.00 mm ring clears the bottom by 1.83 mm. At the bracket side, both rings are 0.50 mm from the board edge. Check the bracket flange, screw heads, slot housing and case fit before release.
- Check the slot end and nearby components underneath the support, especially X 11 to 14 mm where the conventional PCI drawing leaves free space. The 22.77 mm gap is between PCB edges. Allow for the socket housing and any other parts on the actual Mediator.

## Power and mechanical details

- The auxiliary power section retains the 24 mm leftward shift from 0.4 to separate U1 from the PMC sockets. U1 centre is (115, 7.45). The nominal body-to-body gaps are 9.203 mm to J11 and 22.992 mm to J12. The long edge of the module still passes 1.955 mm from U1 in plan. The main 3.3 V feed on the back has increased from 3.0 to 4.8 mm wide to accommodate the longer run. The PCI signal vias retain their 0.4 locations. Short track changes on the rear face make space for the supply and return vias.
- The typical current estimate of 3.42 A and maximum estimate of 4 A for the 450 MHz G4 come from Motorola Table A-3. The Murata module is rated 6 A before derating. This carrier makes no 10 A claim. The 2.5 A fast fuse specified provisionally is on the 12 V input, also feeding the separately fused 12 V fan branch. Check the rating and DC clearing capacity against measured inrush, temperature, harness and fault current. The Murata data sheet gives a general external fuse recommendation of 10 A. Do not up-rate F1 without qualifying the whole input path.
- Use J2 with a suitable ATX floppy lead from the same switched PSU as the host. J2-4 feeds F1 and U1-2. U1 enable is open on the positive-logic version. No selection or fallback to the Mediator regulator exists. Verify this using Physical-checks.txt and the netlist. Slot VIO is routed separately from the regulated output. No galvanic isolation is intended. The DC ground is shared.
- J5 and J6 open to the right. Pin 1 is ground on each. Check the markings on both faces before inserting the lead. J5 is the 5 V output for the specified Sunon fan. J6 is for a 12 V fan only. Confirm the cable reaches the recessed plate and does not foul the lid or fan blades.
- Rear TP5 and TP6 measure the far end of the 3.3 V distribution trace and GND. Measure from both the test pair and a suitable P12 fixture. These test points are not intended to carry load current. Confirm 3.135–3.465 V over startup, representative transients up to 4 A and shutdown, including connector loss, while monitoring PCI reset. Verify that either supply coming up first, and loss of the auxiliary lead, cannot drive unpowered devices. Supply interlock, reset supervision and protection remain unqualified. Test outside the Amiga with a suitable fixture first.
- The AmiBay author attributed an older carrier failure to use of the host 3.3 V regulator with a higher-current Ragnarok. The separate Firebird account reports a different failure and workaround without a confirmed cause. Neither account validates this board. Leave the Mediator regulator and its own power arrangements intact.
- All 20 hardware holes have plated wear surfaces on both sides. The ten grounded positions are BR1, BR2, KP1, KP2, FM1 to FM4, MH3 and MH4. The other ten positions are isolated on the bare panel. Check the actual module and screw continuity. Metal hardware may join a ring to the module or case. The detachable plate has eight isolated rings. No supply crosses the breakaway tabs. See Hardware-pads.csv for finished holes and ring dimensions.
- The 29 vents use X 17.00 for their middle column, centred between MH1 and MH2. Check Mechanical/Vent-check.txt. The minimum margin to the exposed front rings is 3.976 mm, with 5.626 mm between the bore and nearest vent. The web between vents is 1.70 mm. Inspect the overlap between the vented donor and the hexagonal cut-outs with the assembly seated.

## What is routed

All 32 AD lines and 23 further direct signals use the outer faces, with 0.18 mm primary tracks and some 0.13 mm escapes. In1.Cu is the main ground plane. In2.Cu is a ground pour with three parallel slot rails near the edge and a VIO branch at J11. The fixed slot rails use 0.34 mm tracks. VIO uses 0.56 mm trunks on In2.Cu and 0.88 mm on F.Cu. Six paired ground vias with short surface links bridge the VIO branch by J11. Check the effect of the inner-layer gaps on the return paths of rear-face signals. Both sides of R1 are routed. The local regulator, nine P12 supply branches, fan headers, test pads, bypass parts and ground connections have initial copper. The smallest via is 0.50 mm with a 0.25 mm drill. Confirm board stack, impedance, current, planes, finish, via tenting, assembly and thermal limits before any release.

The saved design reports **zero unconnected items**, zero design-rule violations and zero schematic parity issues with the project rules. ERC reports no errors or warnings. These checks do not establish host compatibility, timing, temperature rise, safe fault current or manufacturing tolerances.

**The passive topology fails the conventional trace-length test.** The 32 address/data runs alone are 60.3 to 135.2 mm against 38.1 mm. The two clock sections total 124.3 mm against 63.5 ±2.54 mm. Even the straight-line distance for AD00 exceeds the ordinary limit. Tidy parallel routing cannot resolve this geometry. Reassess connector placement, host timing and load before fabrication. For a compliant design, evaluate an active bridge and clock arrangement with appropriate software support. A working passive example on another host does not demonstrate adequate timing on this system.

## Mechanical changes and outstanding fit checks

- The lower edge is level with the PCI fingers at the bracket end. Use the bracket check above. Do not change the PCI contact insertion depth to compensate for bracket misalignment.
- The 214 × 100 mm panel includes the carrier, a 2 mm routed channel with three breakaway tabs and a 52 mm detachable fan plate. Confirm panel pricing and routing tolerances. Black solder mask, white legends, UKC and JMC artwork and ENIG are retained. ENIG is intended for limited mating cycles. The requested 45° through-thickness bevel on the fingers is subject to connector and fabricator checks. No through-thickness bevel is modelled.

- J11 and J12 centres are (133, 34) and (147, 34). Upper-left pads are pin 1. Both use Molex 71439-0164, 1.00 mm pitch, 5.30 mm nominal body. Check pad rows, peg holes, plug type, connector height and alignment before committing. The sales drawing recommends 1.00 ±0.10 mm PCB stock. Verify the chosen 1.60 mm board with Molex or by sample fit. Verify both 1.40 ±0.03 mm holes on 34.40 ±0.05 mm centres can be produced.
- PMC nominal projection is (6, 15.5) to (155, 89.5). Rear holes at X 124 use 68 mm pitch. Front holes at X 17 use 69.50 mm pitch. All four holes are Ø2.70 mm. Confirm these values against the module. Do not use the screws to drag the connectors into alignment. Select one key post only, KP1 for 3.3 V or KP2 for 5 V after host checks. Neither occupies a standoff position.
- The assumed 10 mm board spacing reserves 4.70 mm for ordinary carrier components. The Murata and header bodies sit above the module outline. Check the J2 plug, cable, debug header near FM1, L3 and L5, spring, CPU heatsink, J3 and any unused connector shells. Before installation, dry-fit an unpowered sample and measure the actual board spacing and remaining clearance on both sides.
- The fan centre is (65, 44). Fit the 52 mm plate on the back with 0.80 mm insulating spacers. The plate uses a 38.7 mm air opening, four Ø3.4 fan holes on 32 mm centres and four Ø2.8 fixing holes on 46 mm centres. A 40 mm frame has 1 mm nominal side clearance in the 42 mm window. Allow 6.5 ±0.3 mm actual fan thickness. The calculated margin is only 0.09 mm within the assumed front envelope, and 0.06 mm in a 2.67 mm rear envelope before screw heads. Verify flush hardware, insulation and the adjacent slot. Do not rely on nominal dimensions. The fan is offset from the CPU. Validate airflow and temperatures under load.

## Electrical scope

J1 is a 32-bit, 33 MHz PCI 2.2 edge with dual keyways. Side A is the solder side and B is the component side. Both sides omit positions 12 and 13 (3.3 V) and 50 and 51 (5 V). That leaves 58 contacts per side. B49 is grounded. **Mechanical fit alone does not qualify the card for either host.** Check each host revision, signalling rail, PMC key post and clock before use. Fit only the correct PMC key after checking the host. B9 grounded and B11 open indicate the conservative 25 W class. Presence coding alone does not permit drawing 25 W from the slot's 12 V pin.

J11 and J12 mate with Motorola P11 and P12. J11-13 is a 3.3 V-only clock input. **R1 is intentionally unpopulated. There is no working clock to the processor as issued.** This optional zero-ohm link provides no protection. Keep open until the actual waveform, overshoot, timing and loading have been reviewed. If unsuitable, redesign with an appropriate low-skew clock interface. A resistor cannot translate a 5 V high level.

P12-64 is open for non-monarch operation. Ground P12-47 for 33 MHz. Confirm REQ64# and ACK64# are held deasserted at reset by the host. No 64-bit data extension, rear I/O or second Ethernet arbitration is provided. Leave all MOT_RSVD pins open. R2–R5 are proposed local scan input biases. Check onboard bias before finalising. A4 and B4 bypass the slot scan chain. NC contacts all remain separate.

The passive connection is specific to the proposed host. PCI 2.2 section 4.4.3 limits most ordinary shared add-in traces to 38.1 mm and single-load clock length to 63.5 ± 2.54 mm. The module, its onboard Ethernet load and the carrier together may exceed conventional load and length limits. Disabling Ethernet arbitration does not remove electrical loading. Review edge-to-device timing, return paths, signal integrity and loading before accepting the topology. No compliance or hardware compatibility is claimed.

## Supply and fan wiring

Use the same switched Amiga PSU for the host and J2. Use a verified 20 AWG floppy lead with a TE 171822-4 plug and compatible contacts, for example 170204-1. The table follows the ATX convention. With the PCB viewed from the component side and the cable leaving to the right, read these positions from top to bottom.

| PCB position | ATX pin | Expected wire | Net | Function |
| --- | --- | --- | --- | --- |
| Top, square | 1 | Red | +5 V | F2 to 5 V fan only and TP2 |
| Upper middle | 2 | Black | GND | Common return |
| Lower middle | 3 | Black | GND | Common return |
| Bottom | 4 | Yellow | +12 V | F1 to U1, TP1 and the F3 fan branch |

Verify voltages and ground continuity independently. Check polarity at the board and check that the plug cannot sit one position out. Cable colours and moulded housing numbers alone are insufficient. The wiring of modular PSU ports is vendor-specific. Disconnect power before mating. Do not run with one side unpowered. This design has no active reversal protection, interlock or reset supervisor. Verify sequencing, reset and backfeed on the bench before installing the PPC module.

Motorola gives an estimated maximum of 13.2 W at 450 MHz. At 12.0 V and 85% assumed converter efficiency the input estimate is 13.2 / (12 × 0.85) = 1.29 A plus any 12 V fan and minor auxiliary losses. The 5 V fan runs separately. TE lists up to 5 A with the specified 20 AWG contacts under its test conditions. Qualify the complete harness, start-up current, fuse coordination, temperature and contact voltage drop on the actual assembly. Do not assume a generic adaptor has the same rating.

- VIO_SLOT connects A10, A16, B19, A59 and B59 to P11-19/31/45/57, with C6 to C10 providing local returns. All nine P12 supply contacts use PMC_3V3. No positive auxiliary rail is wired to a PCI supply finger.
- SLOT_5V (C11 to C18) and SLOT_3V3 (C19 to C30) are separate fixed slot rails used only for bypass. Each of the 25 capacitors is provisionally 47 nF, X7R, 16 V, 0603. Use short vias to a solid return plane and place each capacitor against its assigned finger. Use a maximum 6.35 mm trace from pad to capacitor with a minimum width of 0.508 mm. Check effective capacitance. Keep all components outside the connector envelope.
- U1 is the positive-logic Murata OKL-T/6-W12P-C. Do not fit the negative-logic version. Allow 12.2 × 12.2 × 7.2 mm and use the manufacturer's P83 land drawing. Check reflow capability and availability. Keep exposed copper out of the underside apart from the prescribed lands.
- U1 pin 5 senses locally at C3 next to the regulator. Check the far-end voltage separately. Keep R6 at pin 6 with a short return to pin 7. Do not add a trim capacitor. Check C1/C2 effective capacitance at 12 V, ESR, total load capacitance including the module, inrush, fuse ratings and thermal derating. Check all nine power pads at load. The 450 MHz part is specified at 3.3 V ±5% (3.135–3.465 V), estimated maximum 4 A. Check transients and ripple with a scope and a dummy load first.
- Fit one fan. J5 is a two-position 5 V header (1 ground, 2 +5 V). J6 is a two-position 12 V header (1 ground, 2 +12 V). Both are identical JST S2B-XH-A right-angle XH headers. The plugs interchange. Never connect the 5 V fan to J6. Use keyed housings and verify the actual lead polarity. Allow for startup current. Fan fuse values are provisional.
- TP1 fused 12 V, TP2 auxiliary 5 V, TP3 local 3.3 V, TP4 ground. TP5 is the P12 supply-end test point and TP6 is the adjacent return, both on the back of the board. D1 indicates voltage presence only. The test pads are not load terminals.

## References

- [Motorola 6806800A42B](https://www.artisantg.com/info/Emerson_Motorola_PrPMC8005E_1259_Manual_202021817545.pdf), printed pp. 25–26, 29–31, 57 and Appendix B.
- [PCI Local Bus Specification, Rev 2.2](https://ics.uci.edu/~iharris/ics216/pci/PCI_22.pdf), Tables 4-10, 4-12, 4-13, sections 4.4.2–4.4.3 and Figures 5-19 and 5-30.
- [Murata OKL-T/6-W12](https://www.murata.com/-/media/webrenewal/products/power/datasheet/okl-t6-w12.ashx?cvid=20200224053011000000&la=en-sg), ordering codes, input fusing, positive logic, pin definitions, trim and sense.
- [Molex 71439-0164](https://www.molex.com/en-us/products/part-detail/714390164), host receptacle.
- [Sunon DC fan catalogue, page 31](https://www.sunon.com/jp/MANAGE/Docs/WEBCONT/Files/1750/DC%20Fan_20260210%28255-E%29.pdf#page=31), MF40060V2-1000U-A99.
- [Molex 71439 sales drawing](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/714/71439/714390864_sd.pdf), land and locator geometry.
- [JST XH connectors](https://www.jst-mfg.com/product/pdf/eng/eXH.pdf#page=5), two-pin fan headers.
- [TE header C-171826 R4](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocFormat=pdf&DocLang=English&DocNm=171826&DocType=Customer+Drawing&PartCntxt=171826-4) and [TE plug C-171822](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocFormat=pdf&DocLang=English&DocNm=171822&DocType=Customer+Drawing&PartCntxt=171822-4).
- [TE EI connector series, pages 2 and 3](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocFormat=pdf&DocLang=English&DocNm=1-1773972-5_EIS_Connectors_Brochure&DocType=Data+Sheet&PartCntxt=171826-4) and [TE 108-5118, Figure 1](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocFormat=pdf&DocLang=Japanese&DocNm=108-5118&DocType=Specification+Or+Standard&PartCntxt=171826-4#page=8).
- [ATX12V design guide v2.2, Figure 11 and §4.5.5](https://www.pwing.com/wp-content/uploads/2018/03/ATX12V_PSDG_2_2_public_br2.pdf#page=36), pin-side view and cable colour reference.
- [Elbox 4000Di 3V](https://www.elbox.com/news_15_12_16.html). [AmiBay carrier discussion](https://www.amibay.com/threads/pci-carriers-for-ppc-boards-pmc.2446497/) and [A4000D account](https://amiga.erkan.se/amiga-ppc-card-setup-on-the-a4000d/) for context.
- [IEEE 1386-2001, §§4.4, 5.8 and 5.14](https://www.scribd.com/document/1035107647/IEEEStd13862001IEEEStd1386-12001%E6%A0%87%E5%87%86pdf-1). Published grounding guidance supersedes earlier drafts.
- [CMC mechanical draft](https://edg.uchicago.edu/~tang/Memory/cmc_draft.pdf#page=28), Figures 4-2, 5-1 and 5-10. This historical draft is a layout reference. Check the actual hardware and released specification.

### Bracket and installation references

- [Broadcom 9361-4i and 9361-8i installation guide, step 3](https://docs.broadcom.com/doc/53774-00E#page=4) and [9361-8i product brief, MD2 dimensions](https://www.mouser.com/datasheet/2/678/CSG-PB-MR-SAS9361-8i_BC00-0478EN_20170418-1112080.pdf#page=2).
- [PCI Local Bus 3.0, Figures 5-2 and 5-4](https://0x04.net/~mwk/doc/pci/PCI%20Local%20Bus%20Specification%20Revision%203.0.pdf#page=186). This is the conventional PCI datum comparison.
- [PCIe CEM 3.0, Fig. 9-6 and note 4](https://cdck-file-uploads-global.s3.dualstack.us-west-2.amazonaws.com/nvidia/original/3X/2/0/20a75bdbb6bc42db8b2cb0b7c77f3e492a274508.pdf#page=136). Hole positions can vary. PCIe board-edge datums cannot be transferred directly to this carrier.
- [Full-height cross-reference](https://www.gekko-computer.de/en/p/Full-Height-Bracket-for-LSI-Mega-Raid-SAS-9361-8i-P1277-0017M) and [replacement short bracket with a stated 54 mm pitch](https://vibeshopmart.com/products/lis-half-height-2u-array-card-bracket-9361-8i-9460-8i-baffle-plate). Both are reseller information.
