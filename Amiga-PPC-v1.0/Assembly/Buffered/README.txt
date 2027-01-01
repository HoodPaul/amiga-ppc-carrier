Buffered prototype only
Use these two paste plots and SMT-placement-PLL.csv together instead of the passive build files. Do not combine the placement lists or the stencils.
This assembly has 33 top and 13 bottom SMT placements and uses the same three through-hole headers. It omits LK1 and adds U2, C31 and R8. Check rotations and feeder orientations with the assembler. Align pin 1 on U2 with the silkscreen triangle.
U2 pin 7 (CLK4) drives J11 pin 13 through R8. Pin 8 (CLKOUT) provides internal feedback. Leave C35 empty on both builds until the feedback load has been characterised. C32 to C34 are also unpopulated.
See ../PLL-option-BOM.csv for part allocation and ../Assembly-notes.txt for pre-power checks. Fit a single 0603 zero-ohm link at R8. Never fit LK1 on this assembly.
