# Bill of materials for engineering revision 0.19

[Project overview](../README.md) · [Engineering review](../REVIEW.md) · [Excel workbook](Amiga-PPC-Rev0.19-BOM.xlsx) · [Four supplier CSVs in one ZIP](Amiga-PPC-Rev0.19-Imports.zip)

**For review and quotations only.** Both bracket layouts have the same 14 order lines. Each carrier has 33 front placements, including three through-hole headers, and 13 rear capacitors. The lists include both fan headers, all three fuses and the LED with its resistor. The PCI fingers and six test pads are part of the PCB. There is no R1.

## UK price comparison

These are indicative prices for the fitted electronics on 24 December 2026. They exclude VAT, delivery, assembly, PCB fabrication, the processor module, fan, cable and mechanical hardware.

| Supplier | Lines with UK prices | 1 carrier | 5 carriers | Per carrier at 5 |
| --- | ---: | ---: | ---: | ---: |
| Mouser UK | 14 of 14 | £20.69 | £93.85 | £18.77 |
| DigiKey UK including an allowance for R6 | 13 of 14 | £20.08 | £89.58 | £17.92 |

**R6 is the outstanding price.** The [DigiKey US listing](https://www.digikey.com/en/products/detail/vishay-dale/TNPW06032K18BEEA/4972405) confirms the cut-tape code. UK stock and pricing still need checking. DigiKey's 13 priced lines total £19.88 for one carrier or £88.57 for five. The estimate adds [Mouser's rate of £0.202 per R6](https://www.mouser.co.uk/en/ProductDetail/Vishay/TNPW06032K18BEEA?qs=0HKrWzhk74agrGdN5ZjrrA%3D%3D). Enter both UK unit prices in the amber cells on the workbook's **Prices** sheet to replace this allowance.

On the same 13 lines, Mouser totals £20.49 or £92.84. DigiKey is £4.27 lower for five carriers before delivery. Recheck stock, price breaks and minimum quantities when obtaining quotations.

## Supplier imports

Choose one file for the supplier and batch size. Map the columns to distributor part number, quantity and optional customer reference. The exact quantities include R6 and exclude spares. Small resistor packs can cost less than buying the exact quantity.

| Quantity | Mouser | DigiKey |
| --- | --- | --- |
| 1 carrier, 46 parts | [Mouser 1×](imports/Mouser-Amiga-PPC-1x.csv) | [DigiKey 1×](imports/DigiKey-Amiga-PPC-1x.csv) |
| 5 carriers, 230 parts | [Mouser 5×](imports/Mouser-Amiga-PPC-5x.csv) | [DigiKey 5×](imports/DigiKey-Amiga-PPC-5x.csv) |

## Proposed fitted components

| Reference | Specification | Manufacturer and part | 1× | 5× | Mouser UK | DigiKey UK |
| --- | --- | --- | ---: | ---: | --- | --- |
| J11, J12 | PMC receptacle, 64 contacts | Molex 71439-0164 | 2 | 10 | [538-71439-0164](https://www.mouser.co.uk/en/ProductDetail/Molex/71439-0164?qs=X1mjqRbeMc7uGUsAO8ttVw%3D%3D) | [WM17201-ND](https://www.digikey.co.uk/en/products/detail/molex/0714390164/259370) |
| U1 | 12 V to 3.3 V converter, 6 A | Murata Power Solutions OKL-T/6-W12P-C | 1 | 5 | [580-OKL-T/6-W12P-C](https://www.mouser.co.uk/en/ProductDetail/Murata-Power-Solutions/OKL-T-6-W12P-C?qs=CxV9Ey7RZVdXGDAP%2FweYNg%3D%3D) | [811-3015-1-ND](https://www.digikey.co.uk/en/products/detail/murata-power-solutions-inc/OKL-T-6-W12P-C/4878852) |
| J2 | Berg power input, 4 ways | TE Connectivity 171826-4 | 1 | 5 | [571-1718264](https://www.mouser.co.uk/en/ProductDetail/TE-Connectivity/171826-4?qs=4hg9R9g9MDt3qYFe2l2pbA%3D%3D) | [A112643-ND](https://www.digikey.co.uk/en/products/detail/te-connectivity-amp-connectors/171826-4/2187786) |
| J5, J6 | JST XH fan header, 2 ways | JST S2B-XH-A(LF)(SN) | 2 | 10 | [306-S2B-XH-ALFSN](https://www.mouser.co.uk/en/ProductDetail/JST-Commercial/S2B-XH-ALFSN?qs=QpmGXVUTftHXDEzeNqqzEQ%3D%3D) | [455-S2B-XH-A-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/S2B-XH-A/1651055) |
| F1 | 2.5 A fast fuse, 63 V DC | Bel Fuse C1F 2.5 | 1 | 5 | [530-C1F2.5](https://www.mouser.co.uk/en/ProductDetail/Bel-Fuse/C1F-25?qs=Mr%252BgrRYddfrHutQcrDq%2Fcw%3D%3D) | [5923-C1F2.5CT-ND](https://www.digikey.co.uk/en/products/detail/bel-fuse-inc/C1F-2-5/4968251) |
| F2, F3 | 0.5 A time-delay fuse, 63 V DC | Bourns SF-1206S050-2 | 2 | 10 | [652-SF-1206S050-2](https://www.mouser.co.uk/en/ProductDetail/Bourns/SF-1206S050-2?qs=GIQXYiEeHGDImC4ULIrHHQ%3D%3D) | [SF-1206S050-2CT-ND](https://www.digikey.co.uk/en/products/detail/bourns-inc/SF-1206S050-2/1948211) |
| C1, C2 | 22 µF, 25 V, X7R, ±20% | TDK CGA6P3X7R1E226M250AB | 2 | 10 | [810-CGA6P3X7R1E226M2](https://www.mouser.co.uk/en/ProductDetail/TDK/CGA6P3X7R1E226M250AB?qs=sGAEpiMZZMt7gvpyg0xT8tCg5CynaY7NjerVblwVg597JV6IpCEfcg%3D%3D) | [445-180363-1-ND](https://www.digikey.co.uk/en/products/detail/tdk/CGA6P3X7R1E226M250AB/9555472) |
| C3 | 10 µF, 10 V, X7R, ±10% | TDK C2012X7R1A106K125AC | 1 | 5 | [810-C2012X7R1A106K](https://www.mouser.co.uk/en/ProductDetail/TDK/C2012X7R1A106K125AC?qs=NRhsANhppD99oJCb66c64A%3D%3D) | [445-6857-1-ND](https://www.digikey.co.uk/en/products/detail/tdk-corporation/C2012X7R1A106K125AC/2619198) |
| C4, C5 | 100 nF, 16 V, X7R, ±10% | KEMET C0805C104K4RACTU | 2 | 10 | [80-C0805C104K4R](https://www.mouser.co.uk/en/ProductDetail/KEMET/C0805C104K4RACTU?qs=Pc30aiB8zWWfqQNJWggt%252BA%3D%3D) | [399-C0805C104K4RACTUCT-ND](https://www.digikey.co.uk/en/products/detail/kemet/C0805C104K4RACTU/411442) |
| C6–C30 | 47 nF, 50 V, X7R, ±10% | TDK CGA3E2X7R1H473K080AA | 25 | 125 | [810-CGA3E2X7R1H473K](https://www.mouser.co.uk/en/ProductDetail/TDK/CGA3E2X7R1H473K080AA?qs=NRhsANhppD%252BXNlr9LoLgTw%3D%3D) | [445-5664-1-ND](https://www.digikey.co.uk/en/products/detail/tdk/CGA3E2X7R1H473K080AA/2443142) |
| R2–R5 | 4.7 kΩ, 1%, 100 mW | YAGEO RC0603FR-074K7L | 4 | 20 | [603-RC0603FR-074K7L](https://www.mouser.co.uk/en/ProductDetail/YAGEO/RC0603FR-074K7L?qs=sGAEpiMZZMvdGkrng054t8Tx25L%252BvTaRTpZbFFW7Mm0%3D) | [311-4.70KHRCT-ND](https://www.digikey.co.uk/en/products/detail/yageo/RC0603FR-074K7L/727212) |
| R6 | 2.18 kΩ, 0.1%, 25 ppm/K | Vishay TNPW06032K18BEEA | 1 | 5 | [71-TNPW06032K18BEEA](https://www.mouser.co.uk/en/ProductDetail/Vishay/TNPW06032K18BEEA?qs=0HKrWzhk74agrGdN5ZjrrA%3D%3D) | [541-TNPW06032K18BEEACT-ND](https://www.digikey.co.uk/en/products/detail/vishay-dale/TNPW06032K18BEEA/4972405) |
| R7 | 1.5 kΩ, 1%, 100 mW | YAGEO RC0603FR-071K5L | 1 | 5 | [603-RC0603FR-071K5L](https://www.mouser.co.uk/en/ProductDetail/YAGEO/RC0603FR-071K5L?qs=VU8sRB4EgwBMt9nc4XGNgA%3D%3D) | [311-1.50KHRCT-ND](https://www.digikey.co.uk/en/products/detail/yageo/RC0603FR-071K5L/726864) |
| D1 | Green LED, 525 nm, low current | Kingbright APT2012LZGCK | 1 | 5 | [604-APT2012LZGCK](https://www.mouser.co.uk/en/ProductDetail/Kingbright/APT2012LZGCK?qs=6oMev5NRZMHOosFiXb%2F3qw%3D%3D) | [754-1939-1-ND](https://www.digikey.co.uk/en/products/detail/kingbright/APT2012LZGCK/5177440) |

The 50 V C6 to C30 selection retains the 47 nF value and 0603 package of the 16 V design entry. Check effective capacitance under bias, especially for C1 and C2. Preserve the positive-logic **P** suffix on U1. Check the two PMC connectors against the physical module before accepting the footprints. DigiKey lists Molex 71439-0164 as 0714390164.

[KiCad component references](../9300-16i-study/Components.csv) · [Front and rear placements](../9300-16i-study/Assembly-groups.csv) · [Quantities by function](../9300-16i-study/Assembly-counts.csv)

## Cooling and fittings

The planned 5 V Sunon connects to **J5 only**. The 12 V J6 header accepts the same plug. The fan has wire leads. Confirm the lead size before buying crimps.

| Extra | Per carrier | Mouser UK | DigiKey UK |
| --- | ---: | --- | --- |
| Sunon MF40060V2-1000U-A99 | 1 | [369-MF40060V21UA99](https://www.mouser.co.uk/en/c/thermal-management/fans-blowers/fans/dc-fans/?height=40+mm&operating+supply+voltage=5+VDC&termination+style=Wire+Leads+-+2&width=40+mm) | [MF40060V2-1000U-A99-ND](https://www.digikey.co.uk/en/products/detail/sunon-fans/MF40060V2-1000U-A99/10273626) |
| JST XHP-2 | 1 | [306-XHP-2](https://www.mouser.co.uk/en/ProductDetail/JST-Commercial/XHP-2?qs=QpmGXVUTftGT4osVcj8ZRw%3D%3D) | [455-2266-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/XHP-2/555485) |
| JST SXH-001T-P0.6 | 2 | [306-SXH-001T-P0.6](https://www.mouser.co.uk/en/ProductDetail/JST-Commercial/SXH-001T-P0.6?qs=QpmGXVUTftHVe8yFBLIwfA%3D%3D) | [455-1135CT-ND](https://www.digikey.co.uk/en/products/detail/jst-sales-america-inc/SXH-001T-P0-6/527371) |

DigiKey listed the fan at £10.62 each. Mouser listed £10.61 with restrictions on UK consumer sales. The DigiKey contact price in the workbook applies to a 100-piece order. The **Hardware** sheet also lists the Berg lead, donor bracket, key post, PMC standoffs, fan screws, plate fixings and spacers. Final dimensions await measurement.
