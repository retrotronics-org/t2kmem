# Simplified 16V8 memory board

An alternate implementation of the Tandy 2000 memory expansion card using
a 20-pin DIP 16V8 device instead of an ATF1504 CPLD.

- [tandy_2kmem_b.sch](tandy_2kmem_b.sch) — EAGLE schematic.
- [tandy_2kmem_b.brd](tandy_2kmem_b.brd) — EAGLE PCB.

Both SRAMs and the 16-bit host interface follow the same general arrangement
as the ATF1504 variant. The simplified board connects the upper host address
bits A17–A19, A0, BHE and memory strobes to the 16V8 for decoding and ready
generation. It has pull-ups on the two SRAM chip enables and omits the
four DIP switches and ISP header.

## PLD connections

| Pin | Schematic net |
| --- | --- |
| 2 | A18 |
| 3 | A19 |
| 4 | A17 |
| 8 | /MEMW |
| 9 | A0 |
| 11, 12 | Connected together (N$1) |
| 13 | /BHE |
| 14 | /MEMR |
| 15 | /ARDY |
| 16 | /CS1 (high byte lane) |
| 19 | /CS0 (low byte lane) |

The 16V8 logic equations and JEDEC image are not supplied; the precise
address decode, output-enable configuration and timing cannot be determined
from the PCB alone. The ATF1504 source from the other variant cannot be
programmed directly into this part.

The PCB XML contains no explicit layer-19 unrouted segments, but ERC,
DRC and functional verification have not been performed.
