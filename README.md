# Tandy 2000 memory expansion (T2KMEM)

An external static RAM expansion card project for the Tandy 2000's proprietary
expansion bus and Intel 80186 processor. Two EAGLE CAD implementations are
preserved here: an ATF1504AS CPLD-based design and a simplified 16V8 PLD design.

Both CAD sets use two Alliance Memory AS6C4008 SRAMs, each organized as
512K × 8 bits, with one chip on each of the host's two byte lanes. This
provides 1 MiB of physical SRAM capacity; the amount accessible to the host
depends on the address decode, system memory configuration and firmware.

## Hardware variants

| Design | Decoder | Configuration | Files |
| --- | --- | --- | --- |
| ATF1504AS | 44-pin PLCC, U3 | Four DIP switches provided | [CAD and CUPL source](hardware/atf1504/) |
| 16V8 | 20-pin DIP, U$1 | No DIP switches | [CAD files](hardware/16v8/) |

Both designs are two-layer EAGLE 7.7.0 projects. Both drawing sets are marked
Rev. A, even though the simplified variant's filenames end in `_b`.
The directory names distinguish the hardware architectures rather than
asserting different production revisions.

## Memory interface

- The Tandy 2000 expansion connector supplies the 20-bit address bus, 16-bit
  data bus and memory bus control signals.
- U2 occupies the low byte lane (D0–D7) and U1 the high lane (D8–D15).
- Host A1–A19 connect to the SRAM address inputs; address and data pin order
  is permuted in the schematic to facilitate layout.
- A0 and active-low BHE select the appropriate byte lane.
- Host memory-read and memory-write strobes directly drive the SRAM output
  and write enables. The programmable logic controls the individual
  chip enables and the ARDY bus signal.

The original platform was advertised as expandable to 768 KiB. This project
includes hardware provisions for experimenting with other address ranges,
not a claim that all installed SRAM is usable by the original BIOS or DOS.

## Design status

The source files are preserved unchanged. The ATF1504 CUPL equations do
not match all connections in its CAD schematic; see the
[ATF1504 design notes](hardware/atf1504/README.md) before programming or
fabrication. A compatible logic file for the 16V8 variant is not included.

No verified programming images, manufacturing files, assembly BOM or
hardware test reports are available here. Review the schematic/board
consistency, ERC/DRC, address conflicts, timing and bus contention before
using either design.

## References

- [Alliance Memory AS6C4008 datasheet](https://www.alliancememory.com/wp-content/uploads/AS6C4008.pdf)
- [Microchip ATF1504AS/ASL datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/Atmel-0950-CPLD-ATF1504AS%28L%29-Datasheet.pdf)
- [Microchip WinCUPL](https://www.microchip.com/en-us/development-tool/wincupl)

Original design: Alan Hightower / Retrotronics.
