# ATF1504AS memory board

## Files

- [tandy_2kmem.sch](tandy_2kmem.sch) — EAGLE schematic.
- [tandy_2kmem.brd](tandy_2kmem.brd) — EAGLE PCB.
- [t2kmem.pld](t2kmem.pld) — original CUPL source, revision A 1.0 (September 2017).

## Address decode

The active equations in the supplied CPLD source use the XOR of A18 and
A19 to select a contiguous 512 KiB address window:

| A19 | A18 | Address range | Selected |
| --- | --- | --- | --- |
| 0 | 0 | 00000h–3FFFFh | No |
| 0 | 1 | 40000h–7FFFFh | Yes |
| 1 | 0 | 80000h–BFFFFh | Yes |
| 1 | 1 | C0000h–FFFFFh | No |

A commented-out term would extend selection to C0000h–DFFFFh, but is
not active in the supplied source.

| A0 | /BHE (physical level) | Selected lane |
| --- | --- | --- |
| 0 | 0 | Both |
| 0 | 1 | Low (U2) |
| 1 | 0 | High (U1) |
| 1 | 1 | Neither |

RAM_CE0 and RAM_CE1 are declared active low. ARDYn is driven only when
at least one byte lane is selected; it is low when either memory strobe is
low and otherwise high, and high-impedance outside the selected cycles.
This describes the equations, not verified timing or host-ready behavior.

### DIP-switch markings

The PCB silkscreen labels the four switches as follows:

| Switch ON | Intended address region |
| --- | --- |
| 1 | 0–256 KiB (requires motherboard RAM disabled) |
| 2 | 256–512 KiB |
| 3 | 512–768 KiB |
| 4 | 768–896 KiB |

**These switches do not affect the supplied equations**: DIP1–DIP4 are
declared, but none is referenced. The table is the original board's
intended configuration, not an implemented programmable decode.

## CAD and logic discrepancies

The supplied equations match the CPLD type and many of its bus pin
assignments, but the address pins used by the active decode are not connected
to those host signals in the CAD:

| PLCC pin | CUPL signal | CAD connection |
| --- | --- | --- |
| 7 | A18 | TDI, ISP connector |
| 13 | A17 | TMS, ISP connector |
| 32 | A19 | TCK, ISP connector |

A17–A19 connect to the SRAMs and expansion connector, not U3, in the CAD.
The source explicitly sets `jtag=off`, despite its ISP device identifier.
These pins cannot carry both the specified address signals and an enabled
JTAG interface. The actual hardware may require rework or different logic
and routing; do not assume that compiling the source makes a working board.

The board XML also contains an unrouted A5 segment on layer 19. The original
PCB silkscreen identifies RN1 as 47 kΩ while the schematic and board
component value are 10 kΩ. These are review items, not corrections made to
the historical design.

## Programming

The source targets an ATF1504AS in a PLCC44 package using the
`f1504ispplcc44` device designation. WinCUPL and its ATF1504 fitter can
generate a JEDEC programming image. Review the pin assignment, fitted
equations and JTAG configuration before programming; disabling JTAG may
require an external programmer for subsequent updates. No compilation
or programming verification has been performed here.

See the [ATF15xx ISP user guide](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-8968-CPLD-ATF-ISP-User%20Guide.pdf)
for the implications of enabling or disabling JTAG.
