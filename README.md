# X68K_Pico_PSU_v4.0

Sharp X68000 PicoPSU power adapter, version 4.0. Version 4.0 adds a schematic and redraws the PCB in KiCad 10 from the v3.1 circuit; the electrical design is the same.

The project builds on the original X68K_EZ_Pico_PSU and moves the AC/DC converter inside the original X68000 power supply case. For several years this board has revived a lot of dead X68000 computers.

This repository is Roni's fork (`costarc/X68K_Pico_PSU_v2`) of the v3.1 design by Chris Chaplin (`FluffyRedLobster/X68K_Pico_PSU_v2`, commit `3cda10c0`, 9 February 2025), which itself is one commit on top of `mattsoft/X68K_Pico_PSU_v2` (commit `d1673a0a`, 15 December 2022). Licence: GPL-3.0 (`LICENSE`).

The circuit is v3.1: 24-pin ATX connector (v3 had 20-pin), 3-pin fan header (v3 had 2-pin), unused inverter inputs grounded as the data sheet recommends. See "Changes in this fork" for the v4.0 work and the earlier tidy-up.

## What is in the repository

| Path | Content |
| --- | --- |
| `BOM.csv` | Parts list (13 items: 3 inverter alternatives, order one; 2 fan-header alternatives, fit one) |
| `KiCad/X68000_PicoPSU_v4.0.kicad_sch` | KiCad 10 schematic (the v3.1 circuit, redrawn) |
| `KiCad/X68000_PicoPSU_v4.0.kicad_pcb` | KiCad 10 board file |
| `KiCad/X68000_PicoPSU_v4.0.kicad_pro` | KiCad 10 project file |
| `KiCad/fp-lib-table`, `KiCad/X68000_PicoPSU.pretty/` | Project footprints: terminal block and X68000 logo |
| `Gerber/X68000_PicoPSU_v4.0_Gerbers.zip` | Fabrication files: 8 files (see "Board and fabrication") |
| `X68K_AC_Cable_Strain_Relief.stl` | 3D-printable strain relief for the AC cable |
| `Images/` | Wiring diagrams: `Original X68000.gif`, `Pro.gif`, `ACE.gif`, `Expert.gif`, `FDD.gif`, `HDD.gif`, `SUB.gif` |

The schematic `KiCad/X68000_PicoPSU_v4.0.kicad_sch` shows the circuit and matches the board (ERC and DRC schematic parity are clean). References: `J1` (24-pin ATX header), `J2` (fan), `U1` (74HCT04 inverter), `R1` (4.7 kOhm pull-up), `TB1`, `TB2`, `H1`-`H8` (mounting holes), `LOGO1` (X68000 logo on the PCB silkscreen). Unused pins are marked unconnected: PicoPSU pins 1, 2, 8, 12, 13, 20; inverter outputs 2Y-6Y (pins 4, 6, 8, 10, 12); fan pin 3 (tach). The QR code of v3.1 is removed.

## Parts

Read `BOM.csv`. It has no prices; check the distributor. Things the BOM does not include have to be added by the builder: wire, spacers or standoffs for the AC/DC module, and the machine-side mating connectors if the original harness is reused.

- **Inverter:** order only one of `SN74HC04N`, `SN74LS04N`, `SN74HCT04N` (items 3-5). The circuit was designed for the LS. The HC is the modern low-power part, but its logic levels differ; it works in practice. The HCT draws less power than the LS and keeps TTL logic levels: it is the recommended choice.
- **Fan header:** fit either the 3-pin `22232031` (item 9, for a modern 3-pin fan; pin 1 GND, pin 2 +12 V, pin 3 tach not connected) or the optional 2-pin `22232021` (item 13, for the stock fan; pin 1 GND, pin 2 +12 V). Fit one only.
- **AC/DC module connectors:** the BOM's module is the `EPP-120S-12`. Its AC input `CN1` is a JST `B3P-VH` header (pin 1 AC/L, pin 2 no pin, pin 3 AC/N); its DC output `CN100` is a JST `B4P-VH` header (pins 1-2 -V, pins 3-4 +V). The mating parts are JST `VHR-3N` (item 10) and `VHR-4N` (item 11) housings with `SVH-21T-P1.1` crimp terminals (item 12, 18-22 AWG). The module has no screw terminals and no ground post.
- **Recommended AC/DC modules:** `VMS-100C-12`, `EPP-120S-12`, `RPS-120S-12`, `VMS-120C-12`. They fit the board on spacers per their data sheet and output enough power for an X68000. The BOM lists the `EPP-120S-12` (MEAN WELL, 12 V 9.5 A, 114 W convection), which covers the machine's maximum mains input of 99 W. If you use another module, check its input fuse and its output connector type.
- **PicoPSU:** use an official mini-box unit from mini-itx. The design was based on the 80 W PicoPSU-80. The **PicoPSU-90 is recommended**. Many users also run the 120 W PicoPSU-120, but there are reports of soft-power trouble with it. The wide-input (WI) models are reported not to work. Clones are not recommended. See "Limits and measurements" below.

## Board and fabrication

- **Board:** 2 copper layers, FR-4, 1.6 mm thick, **1 oz (35 um) copper**, all parts through-hole, no vias, no zones.
- **Copper weight is part of the specification, not a free choice.** The +5VSB feed is one 0.8 mm track: about 2.0 A at 10 C rise with 1 oz copper (IPC-2221), which covers the PicoPSU's +5VSB 1.5 A maximum and 2 A peak; with 0.5 oz copper it would be about 1.2 A, below the rating. The +5 V cut (7.6 mm total) is about 12.6 A at 10 C rise with 1 oz copper. Tell the PCB manufacturer 1 oz copper.
- **Fabrication files:** `Gerber/X68000_PicoPSU_v4.0_Gerbers.zip` contains the 8 files a board house needs: F_Cu, B_Cu, F_Mask, B_Mask, F_Silkscreen, Edge_Cuts, PTH drill and NPTH drill. There is no B_Silkscreen (the back has no silkscreen). Paste layers and drill maps are not included: the board has no SMD parts and these files are not used for manufacturing.
- The Gerbers were made with KiCad 10.0.9 from the v4.0 board. If you change the board, plot new Gerbers in KiCad.

## Assembly

**1. Fit the parts to the board** from `BOM.csv`, with one inverter (HCT recommended) in the 14-pin socket.

**2. AC mains wiring and earth (PE) - safety critical**

- Use a 3-prong (grounded) AC cable. The X68000's original 2-prong cable leaves the case unearthed.
- **Earth point:** strip the earth wire (green or green/yellow) and fix it to the **metal PSU case** with a screw and star washer, at a point with bare-metal contact. Also connect the case to earth if the original case fixing does not. This screw is the only earth (PE) point of the build.
- **Do not use the board as the earth point.** The board has no earth terminal. The two plated module mounting holes `H7` and `H8` are DC `GND`, not PE; never connect the earth wire there. The EPP-120S-12 has no ground post and no PE pin. MEAN WELL's installation manual requires its FG (frame) to be connected to earth ground; when the module is mounted on the earthed metal case through metal standoffs, that connection is made through the case. With insulating standoffs, add a wire from the case earth point to the module's earthed fixing point (use a toothed washer at a module mounting hole that has a grounded pad).
- Live and neutral: cut the original switch into the live wire. Connect live to `CN1` pin 1 (AC/L) and neutral to `CN1` pin 3 (AC/N); pin 2 has no pin. Use the `VHR-3N` housing and `SVH-21T-P1.1` terminals. Insulate every mains joint with heat-shrink and keep mains wires short and away from the low-voltage side and from `HS1`.
- Wire colours: in a North American cord black is live (hot), white is neutral, green is earth; in a European cord brown is live, blue is neutral, green/yellow is earth. Cables differ: identify the wires, do not guess.
- Optional: 3D-print `X68K_AC_Cable_Strain_Relief.stl` and slip it over the cable at the case exit.

**3. Mount the AC/DC module**

- The four 3.5 mm holes on the board match the module's 4 x 3.3 mm holes (69.9 x 44.45 mm). Use spacers or standoffs; the case threads are odd, so 3 mm screws with washers or 3.5 mm spacers work.
- **Heat sink clearance:** `HS1` on the module carries primary (mains) potential. MEAN WELL's data sheet requires `HS1` to keep the safety isolation distance from the system case. Keep the module clear of the metal case: do not let `HS1` or any primary-side part touch the case, the spacers or the mounting screws. Use the shortest spacers that still give that clearance, and insulating washers/sleeves where needed. Never work on the open module while the mains cable is plugged in.

**4. DC output to the PicoPSU**

- `CN100` on the module: pins 1-2 are -V, pins 3-4 are +V. Use the `VHR-4N` housing and `SVH-21T-P1.1` terminals. Use 18-22 AWG wire.
- Cut the barrel jack off the PicoPSU's 12 V input cable. Connect the module's +V to the PicoPSU 12 V input (the centre pin of the barrel plug) and the module's -V to the PicoPSU GND (the outer contact). Check with a meter: centre pin +12 V, outer 0 V.
- **There is no reverse-polarity protection** on the board or in the PicoPSU input. A reversed 12 V feed or a reversed rail at a terminal block can destroy the PicoPSU and the machine. Check the polarity twice before power-on.
- Plug the PicoPSU's 24-pin plug into the board header. A 20-pin PicoPSU plug also fits the first ten columns and gets -12 V, PS_ON and +5 V from the right pins; both plug types work.

**5. Machine harness**

The board labels each terminal: `TB1` has +12V x3 and +5V x4; `TB2` has GND x4, -12V, +5V SB and PwrOn. Match the wires to the machine's PSU connector. See the wiring diagrams in `Images/`: `Original X68000.gif`, `Pro.gif`, `ACE.gif`, `Expert.gif`, `FDD.gif`, `HDD.gif`, `SUB.gif`. For the X68000 PRO, check which PSU your machine has (the "Tetris" PSU is this one); owners of the other PRO supply (UADP-0070CEZZ) may find `https://github.com/leaded-solder/x68000-pro-picopsu` better suited.

## Power-on control (P.C / PwrOn)

The machine's power-on line (P.C, `PwrOn` at `TB2` pin 7, last pin) goes to inverter pin 1 (1A) and to a 4.7 kOhm pull-up to +5VSB. The inverter is powered from +5VSB and drives PS_ON (PicoPSU pin 16) from pin 2 (1Y). The five unused inputs are grounded.

- The board expects P.C to be **active-high**: the machine holds P.C low in standby and drives it high to start. Low on the inverter input gives high on pin 2, so PS_ON is released (PicoPSU off); high on P.C gives low on PS_ON and the PicoPSU switches on.
- **Because of the pull-up, an open or unconnected P.C line switches the PicoPSU on.** Do not leave PwrOn floating.
- The active-high polarity is inferred from the original design and from the machines it runs on; it was not measured on every X68000 model. Measure P.C (standby and switch pressed) before connecting.

## Limits and measurements

- **-12 V:** the board has no -12 V source. The -12V terminal (`TB2` pin 5) is wired directly to PicoPSU pin 14. Both the PicoPSU-90 and the PicoPSU-120 rate -12 V at **0.05 A maximum, 0.1 A peak** (mini-box data). The original Sharp supply is rated 500 mA. From the IC data sheets the XVI's -12 V loads (MC1488 line driver and two MC3403 op amps) draw about 24 mA typical and 37 mA maximum, before any current into a serial cable. Measure the machine's -12 V current with a serial device connected. If it exceeds 50 mA, no mini-box PicoPSU covers it: use a different -12 V source. This is the weakest point of PicoPSU-based builds.
- **+5 V:** PicoPSU-90: 6 A max, 7 A peak; PicoPSU-120: 6 A max, 8 A peak (combined 90 W and 120 W). The X68000 manual gives no +5 V current; the maximum mains input is 99 W (ACE-HD 55 W rated / 100 W max; Compact XVI 26 W / 56 W; original 44 W). Measure the +5 V current at full load. The PicoPSU-90 (90 W) sits at the machine's maximum input; the PicoPSU-120 has more power but has soft-power trouble reports.
- **+12 V:** the machine draws up to 3 A. The PicoPSU-90 passes +12 V through (5 A max, 7 A peak; some listings give 6 A / 8 A); the PicoPSU-120 handles 7 A max, 10 A peak. The EPP-120S-12 output is 9.5 A. Within ratings.
- **+5 VSB:** PicoPSU 1.5 A max, 2 A peak; board track rated about 2 A with 1 oz copper. Within rating.
- **Fuse:** the board has **no fuse**. The EPP-120S-12 has an input fuse `FS1` T3.15A/250 V on the module (MEAN WELL data sheet), not replaceable from outside. Check the fuse of any other module. A user-replaceable fuse belongs in the mains live wire or in a mains fuse holder; there is no mains on the PCB.
- **Other protection:** no reverse-polarity protection and no keying on the outputs; no inrush limiting on the board (the module has its own inrush and input fuse, and hiccup overload / current limit on its output). Isolation is per the module (4 kV AC input-output for the EPP-120S-12).

## Changes in this fork

### v4.0 (23 December 2026)

- **Schematic:** new `KiCad/X68000_PicoPSU_v4.0.kicad_sch`, drawn in KiCad 10, with the same circuit as v3.1. References standardised: `J1` (PicoPSU), `J2` (Fan), `U1` (74xx04), `R1` (4.7K); `TB1`, `TB2`, `H1`-`H8`, `LOGO1` unchanged. Power symbols and labels added; PWR_FLAGs for ERC; U1 shown as 74HCT04 (SN74HC04N and SN74LS04N fit the same socket).
- **Board:** renamed and updated to `KiCad/X68000_PicoPSU_v4.0.kicad_pcb` (KiCad 10 format), linked to the new schematic. Copper, drill and outline are unchanged from v3.1 except one dangling stub track; board DRC is clean, including schematic parity (0 errors, 0 warnings, 0 unconnected).
- **Silkscreen:** `QR1` and its QR code removed; `LOGO1` X68000 logo kept. Fork URL `https://github.com/costarc/X68K_Pico_PSU_v2` and credit line "Based on X68K_Pico_PSU_v3.1 by FluffyRedLobster, mattsoft, cyo-the-vile" added. `PicoPSU V3.1` text changed to `PicoPSU V4.0`. Fan `GND`/`12V` labels moved clear of the module outline; module outline trimmed around `H7`/`H8`.
- **Gerbers:** regenerated with KiCad 10.0.9 as `Gerber/X68000_PicoPSU_v4.0_Gerbers.zip` (same 8 files, versioned names); old v3.1 KiCad files and Gerber zip removed from the working tree (they remain in git history).
- **Project:** `KiCad/fp-lib-table` points to the project footprint library (`KiCad/X68000_PicoPSU.pretty/`) and the standard KiCad 10 libraries via `${KICAD10_FOOTPRINT_DIR}`. `.history/` added to `.gitignore`.

### v3.1 tidy-up (earlier in this fork)

- **Board file:** net names added to all pads and tracks (7 nets); references named (`TB1`, `TB2`, `H1`-`H8`, `LOGO1`, `QR1`); `QR1` reference hidden; title block added.
- **KiCad project:** local state files removed from git and added to `.gitignore` (`*.kicad_prl`, `fp-info-cache`, backups); `fp-lib-table` uses `${KIPRJMOD}` instead of an absolute Windows path; plot and netlist paths relative or empty.
- **BOM:** module maker corrected to MEAN WELL (was "Bel Power Solutions"); JST housings and terminals for the module connectors added; optional 2-pin fan header added; notes column added; prices removed; LF line ends.
- **README:** earth point and HS1 clearance, module connectors and pinout, 1 oz copper requirement, PicoPSU and -12 V limits, fuse and protection notes, P.C polarity warning, `Images` folder name corrected, wire colours corrected, new file layout.

## Licence and credits

GPL-3.0 (`LICENSE`, unchanged). Design by Chris Chaplin (`FluffyRedLobster`, v3.1), based on `mattsoft/X68K_Pico_PSU_v2` by Matt Soft and `cyo-the-vile`, which builds on the original X68K_EZ_Pico_PSU; 3-prong earth suggestion by @leonkiriliuk; X68000 PRO alternative board by leaded-solder.

v4.0 schematic and board changes in this fork by Roni (`costarc`). The original author credits are kept in the schematic title block, in the README and on the PCB silkscreen; `LICENSE` is unchanged and the project stays GPL-3.0.
