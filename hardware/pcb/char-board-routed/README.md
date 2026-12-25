# Character Board, routed (bench-test version, 2026-12-24)

A routed copy of the unrouted Character Board (branch claude/project-thread-mzkg0w), made with Kelvin 0.2.3 (trykelvin.app). Trial only: not ordered, not test-fitted.
Needs Kelvin 0.2.x or KiCad 10; older KiCad versions cannot open these files.

Changes from the unrouted Character Board (branch claude/project-thread-mzkg0w):
- MCU U1 moved below the 5 V strip and turned; small parts and pogo/spare pads moved to suit. J1-J4 and the outline are unchanged.
- MCU motor pins reversed (firmware must match): PA6 = M_4, PA5 = M_3, PF0 = M_2, PF1 = M_1.
- +5 V PREV to NEXT is a 2.4 mm track on the back. GND is poured on both sides, with stitching vias.
- Ground thermal reliefs may use one spoke instead of two (board rule loosened).

Checks: DRC 0 errors, 0 unrouted, 0 schematic mismatches in both Kelvin 0.2.3 and KiCad 10.0.9. The remaining silkscreen
warnings are mostly connector outlines that overhang the board edge.

Parts added 2026-12-24 (in stock at JLCPCB that day): C5 = C12891, D2 = C12624, R4 = C23140, R5 = C22978.

MCU pins, checked against the PY32F002A datasheet (Rev 0.4): PA2 = USART1_TX and PA3 = USART1_RX (AF1), PA7 = SPI1_MOSI (AF0),
PF2 = NRST, PF4 = BOOT0; TSSOP-20 pin numbers match.

Before ordering:
- Settle the enclosure (motor through the side wall or not). The outline and J1-J4 still follow Drew's v5.1 board.
- D1 (WS2812B-2020-V6) is "Standard Only" at JLCPCB, so it rules out the Economic assembly service. Cost not quoted yet.
- Check D1/D2 rotation in JLCPCB's preview. Small part labels are hidden on the board; add names for the pogo pads.
- The `gen_*.py` scripts in the unrouted Character Board (branch claude/project-thread-mzkg0w) do not know about these changes.
