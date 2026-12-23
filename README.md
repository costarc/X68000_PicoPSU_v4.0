# X68000_PicoPSU_v4.0

Sharp X68000 PicoPSU power adapter, version 4.0. Version 4.0 adds a schematic, redraws the PCB in KiCad 10 from the v3.1 circuit and adds an on-board regulated -12 V supply, selected by a jumper; the rest of the electrical design is the same as v3.1.

The project builds on the original X68K_EZ_Pico_PSU and moves the AC/DC converter inside the original X68000 power supply case. For several years this board has revived a lot of dead X68000 computers.

This repository is Roni's fork (`costarc/X68000_PicoPSU_v4.0`, renamed from `costarc/X68K_Pico_PSU_v2`) of the v3.1 design by Chris Chaplin (`FluffyRedLobster/X68K_Pico_PSU_v2`, commit `3cda10c0`, 9 February 2025), which itself is one commit on top of `mattsoft/X68K_Pico_PSU_v2` (commit `d1673a0a`, 15 December 2022). Licence: GPL-3.0 (`LICENSE`).

The circuit is v3.1: 24-pin ATX connector (v3 had 20-pin), 3-pin fan header (v3 had 2-pin), unused inverter inputs grounded as the data sheet recommends. See "Changes in this fork" for the v4.0 work and the earlier tidy-up.

## What is in the repository

| Path | Content |
| --- | --- |
| `BOM.csv` | Parts list (22 items: 3 inverter alternatives, order one; 2 fan-header alternatives, fit one; items 14-22 are the -12 V supply) |
| `KiCad/X68000_PicoPSU_v4.0.kicad_sch` | KiCad 10 schematic (the v3.1 circuit, redrawn, plus the -12 V supply) |
| `KiCad/X68000_PicoPSU_v4.0.kicad_pcb` | KiCad 10 board file |
| `KiCad/X68000_PicoPSU_v4.0.kicad_pro` | KiCad 10 project file |
| `KiCad/fp-lib-table`, `KiCad/X68000_PicoPSU.pretty/` | Project footprints: terminal block, X68000 logo, MORNSUN B_S-2WR3 SIP converter, KEMET C320 and C322 radial capacitors |
| `KiCad/sym-lib-table`, `KiCad/X68000_PicoPSU.kicad_sym` | Project symbol: MORNSUN B1215S-2WR3 |
| `Gerber/X68000_PicoPSU_v4.0_Gerbers.zip` | Fabrication files: 8 files (see "Board and fabrication") |
| `X68K_AC_Cable_Strain_Relief.stl` | 3D-printable strain relief for the AC cable |
| `Images/` | Wiring diagrams: `Original X68000.gif`, `Pro.gif`, `ACE.gif`, `Expert.gif`, `FDD.gif`, `HDD.gif`, `SUB.gif` |

The schematic `KiCad/X68000_PicoPSU_v4.0.kicad_sch` shows the circuit and matches the board (ERC and DRC schematic parity are clean). References: `J1` (24-pin ATX header), `J2` (fan), `U1` (74HCT04 inverter), `R1` (4.7 kOhm pull-up), `TB1`, `TB2`, `H1`-`H8` (mounting holes), `LOGO1` (X68000 logo on the PCB silkscreen); for the -12 V supply `PS1` (B1215S-2WR3 converter), `U2` (79L12 regulator), `C1`-`C4`, `R2` (minimum load) and `JP1` (-12 V source jumper). Unused pins are marked unconnected: PicoPSU pins 1, 2, 8, 12, 13, 20; inverter outputs 2Y-6Y (pins 4, 6, 8, 10, 12); fan pin 3 (tach). The QR code of v3.1 is removed.

## Parts

Read `BOM.csv`. It has no prices; check the distributor. Things the BOM does not include have to be added by the builder: wire, spacers or standoffs for the AC/DC module, and the machine-side mating connectors if the original harness is reused.

- **Inverter:** order only one of `SN74HC04N`, `SN74LS04N`, `SN74HCT04N` (items 3-5). The circuit was designed for the LS. The HC is the modern low-power part, but its logic levels differ; it works in practice. The HCT draws less power than the LS and keeps TTL logic levels: it is the recommended choice.
- **Fan header:** fit either the 3-pin `22232031` (item 9, for a modern 3-pin fan; pin 1 GND, pin 2 +12 V, pin 3 tach not connected) or the optional 2-pin `22232021` (item 13, for the stock fan; pin 1 GND, pin 2 +12 V). Fit one only.
- **AC/DC module connectors:** the BOM's module is the `EPP-120S-12`. Its AC input `CN1` is a JST `B3P-VH` header (pin 1 AC/L, pin 2 no pin, pin 3 AC/N); its DC output `CN100` is a JST `B4P-VH` header (pins 1-2 -V, pins 3-4 +V). The mating parts are JST `VHR-3N` (item 10) and `VHR-4N` (item 11) housings with `SVH-21T-P1.1` crimp terminals (item 12, 18-22 AWG). The module has no screw terminals and no ground post.
- **Recommended AC/DC modules:** `VMS-100C-12`, `EPP-120S-12`, `RPS-120S-12`, `VMS-120C-12`. They fit the board on spacers per their data sheet and output enough power for an X68000. The BOM lists the `EPP-120S-12` (MEAN WELL, 12 V 9.5 A, 114 W convection), which covers the machine's maximum mains input of 99 W. If you use another module, check its input fuse and its output connector type.
- **-12 V supply (items 14-22):** see "-12 V supply" below. Buy the B1215S-2WR3 from an authorised distributor: clones and look-alike modules exist, and an unregulated 2 W module of another make may have a different light-load voltage. U2 is the only SMD part (SOT-89).
- **PicoPSU:** use an official mini-box unit from mini-itx. The design was based on the 80 W PicoPSU-80. The **PicoPSU-90 is recommended**. Many users also run the 120 W PicoPSU-120, but there are reports of soft-power trouble with it. The wide-input (WI) models are reported not to work. Clones are not recommended. See "Limits and measurements" below.

## Board and fabrication

- **Board:** 2 copper layers, FR-4, 1.6 mm thick, **1 oz (35 um) copper**, no vias, no zones. All parts are through-hole except `U2` (SOT-89, hand-soldered on the top side).
- **Copper weight is part of the specification, not a free choice.** The +5VSB feed is one 0.8 mm track: about 2.0 A at 10 C rise with 1 oz copper (IPC-2221), which covers the PicoPSU's +5VSB 1.5 A maximum and 2 A peak; with 0.5 oz copper it would be about 1.2 A, below the rating. The +5 V cut (7.6 mm total) is about 12.6 A at 10 C rise with 1 oz copper. Tell the PCB manufacturer 1 oz copper.
- **Fabrication files:** `Gerber/X68000_PicoPSU_v4.0_Gerbers.zip` contains the 8 files a board house needs: F_Cu, B_Cu, F_Mask, B_Mask, F_Silkscreen, Edge_Cuts, PTH drill and NPTH drill. There is no B_Silkscreen (the back has no silkscreen). Paste layers and drill maps are not included: the one SMD part (`U2`) is hand-soldered, so no stencil is needed. Add F_Paste only if you order a stencil or assembly.
- The Gerbers were made with KiCad 10.0.9 from the v4.0 board. If you change the board, plot new Gerbers in KiCad.

## Assembly

**1. Fit the parts to the board** from `BOM.csv`, with one inverter (HCT recommended) in the 14-pin socket.

Fit the shunt on `JP1`: pins 1-2 (`REG`, the default, marked on the silkscreen) for the on-board -12 V; pins 2-3 (`PICO`) for the PicoPSU's -12 V.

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

- **-12 V:** with `JP1` on 1-2 (default) the on-board supply is rated 50 mA, and up to 100 mA once a bench measurement confirms it; see "-12 V supply". With `JP1` on 2-3 the -12V terminal (`TB2` pin 5) is wired to PicoPSU pin 14 as in v3.1, and these limits apply: both the PicoPSU-90 and the PicoPSU-120 rate -12 V at **0.05 A maximum, 0.1 A peak** (mini-box data). The original Sharp supply is rated 500 mA. From the IC data sheets the XVI's -12 V loads (MC1488 line driver and two MC3403 op amps) draw about 24 mA typical and 37 mA maximum, before any current into a serial cable. Measure the machine's -12 V current with a serial device connected. If it exceeds 50 mA, no mini-box PicoPSU covers it, and the on-board supply (`JP1` 1-2) covers it only after the measurement under "-12 V supply". If it exceeds 100 mA, neither covers it.
- **+5 V:** PicoPSU-90: 6 A max, 7 A peak; PicoPSU-120: 6 A max, 8 A peak (combined 90 W and 120 W). The X68000 manual gives no +5 V current; the maximum mains input is 99 W (ACE-HD 55 W rated / 100 W max; Compact XVI 26 W / 56 W; original 44 W). Measure the +5 V current at full load. The PicoPSU-90 (90 W) sits at the machine's maximum input; the PicoPSU-120 has more power but has soft-power trouble reports.
- **+12 V:** the machine draws up to 3 A. The PicoPSU-90 passes +12 V through (5 A max, 7 A peak; some listings give 6 A / 8 A); the PicoPSU-120 handles 7 A max, 10 A peak. The EPP-120S-12 output is 9.5 A. With the on-board -12 V supply the +12 V passthrough also feeds `PS1` (up to 0.21 A): see the budget under "-12 V supply". Within ratings.
- **+5 VSB:** PicoPSU 1.5 A max, 2 A peak; board track rated about 2 A with 1 oz copper. Within rating.
- **Fuse:** the board has **no fuse**. The EPP-120S-12 has an input fuse `FS1` T3.15A/250 V on the module (MEAN WELL data sheet), not replaceable from outside. Check the fuse of any other module. A user-replaceable fuse belongs in the mains live wire or in a mains fuse holder; there is no mains on the PCB.
- **Other protection:** no reverse-polarity protection and no keying on the outputs; no inrush limiting on the board (the module has its own inrush and input fuse, and hiccup overload / current limit on its output). Isolation is per the module (4 kV AC input-output for the EPP-120S-12).

## -12 V supply

The PicoPSU's -12 V output is rated 0.05 A (see "Limits and measurements"). v4.0 adds an optional regulated -12 V supply on the board.

**Circuit.** `PS1` is a MORNSUN B1215S-2WR3: an isolated, unregulated 2 W DC-DC converter, 12 V in, 15 V 133 mA out. Its input comes from the board's +12V net (PicoPSU pins 10-11), which the PicoPSU switches with PS_ON, so the supply is off and draws nothing in standby. Its `+Vo` (pin 6) is tied to GND, so its `0V` pin (pin 4) is about -15 V. `U2` (79L12, SOT-89) regulates that to -12 V. Capacitors follow the data sheets: `C1` 2.2 uF at the converter input and `C2` 1 uF at its output (MORNSUN table 1), `C3` 330 nF at the regulator input and `C4` 100 nF at its output (TI and ST 79L12 data sheets). `R2` (1.1 kOhm) is the converter's minimum load: the B1215S-2WR3 is specified from 13 mA (10 %) to 133 mA, and below that its output is not guaranteed.

**Jumper `JP1`** connects `TB2` pin 5 (-12V) to the regulator output (pins 1-2, `REG`, the default) or to PicoPSU pin 14 (pins 2-3, `PICO`, the v3.1 path). Only one source drives -12V at a time; with the shunt on 2-3 the on-board supply still runs, unloaded except for `R2` and `U2`.

**Current.** The 79L12 is rated 100 mA. The converter's 133 mA less `R2` (13.6 mA) and the regulator's bias (6.5 mA) leaves 113 mA, so the regulator sets the ceiling at 100 mA. The 79L12's 1.7 V dropout is a typical figure, not a guaranteed one, and with a converter at its minimum tolerance the regulator input at 100 mA is only 13.97 V (see the table). The supply is therefore **rated 50 mA**, the PicoPSU's own figure, where the worst-case input (about 14.3 V, interpolated as in the table) is 0.6 V above the typical dropout, though still 0.2 V below TI's recommended 14.5 V. **100 mA** (a fifth of the original Sharp supply's 500 mA) holds only after a bench measurement on the built board: load `TB2` pin 5 with 100 mA (a 120 Ohm, 2 W resistor to GND) and check that the -12 V reading is within 0.1 V of the unloaded reading; a larger fall means the regulator has run out of headroom with that converter.

**Arithmetic** (MORNSUN B_S-2WR3 data sheet, figure 1 output-voltage tolerance curves for 15 V outputs, interpolated linearly between 10 % and 100 % load; TI MC79L00 and ST L79L data sheets):

| Case | Converter load | Converter output min / typ / max | Margin over the 79L12 dropout (1.7 V, so 13.7 V) |
| --- | --- | --- | --- |
| -12 V at 100 mA | 100 + 13.6 + 6.5 = 120 mA (90 %) | 13.97 / 14.72 / 15.47 V | 0.27 / 1.02 / 1.77 V |
| -12 V at 37 mA (estimated XVI maximum, no serial cable) | 57 mA (43 %) | 14.40 / 15.15 / 15.90 V | 0.70 / 1.45 / 2.20 V |
| -12 V unloaded (`R2` and bias only) | 20 mA (15 %) | about 14.7 / 15.4 / 16.2 V | - |

- **Headroom.** TI recommends an input of at least 14.5 V for the MC79L12. With a typical converter the input is 14.7-15.4 V at every load. A converter at the minimum tolerance corner gives 13.97 V at 100 mA: above the 1.7 V dropout by only 0.27 V and below TI's recommended 14.5 V, so the -12 V may fall short of its tolerance at full load with such a module. Line regulation adds 1.2 % per 1 % of input change: a +12 V rail 1 % low (11.88 V) lowers the 13.97 V case to 13.80 V. At the machine's estimated load the worst case is 14.40 V, 0.7 V above dropout. Measure -12 V at `TB2` pin 5 under load.
- **Regulator dissipation at 100 mA:** (VI - 12 V) x 0.1 A + VI x 6.5 mA = 0.37 W with a typical converter (14.72 V) and 0.45 W at the maximum corner (15.47 V). ST gives 115 C/W junction-to-ambient for SOT-89, a rise of 42-52 C; with 50 C air in the case (assumed, not measured) the junction stays near 100 C, below the 125 C operating limit. At 37 mA it is about 0.21 W (25 C rise).
- **Light-load output against the regulator's input limit:** the converter's highest specified output is +8 % at 10 % load, 16.2 V. The 79L12's absolute maximum input is 35 V (TI and ST) and TI's recommended maximum is 27 V. `R2` keeps the converter at 15 % load or more whenever it runs, inside its specified range.
- **`R2`:** 13.6 mA at 15 V; 0.24 W at 16.2 V. The BOM part is rated 0.6 W.
- **Capacitive load:** `C2` + `C3` = 1.33 uF, against the converter's 560 uF maximum capacitive load.

**+12 V budget.** `PS1` draws 201 mA typical, 211 mA maximum at full load (data sheet, 12 V in) and 8 mA at no load; here it never runs below 20 mA output (about 0.3 W), so the input is between about 35 mA (estimated from the efficiency, not a data-sheet figure) and 211 mA. On the PicoPSU's +12 V passthrough: machine 3 A (maximum) + fan (0.3 A allowance; no fan current is documented) + `PS1` 0.21 A = 3.51 A, 70 % of the PicoPSU-90's 5 A (59 % of the 6 A some listings give) and 50 % of the PicoPSU-120's 7 A. On the AC/DC module, which also feeds the PicoPSU's +5 V converter: 3.51 A + about 2.8 A for +5 V at its 6 A maximum (30 W at an assumed 90 % efficiency) = about 6.3 A, against the EPP-120S-12's 9.5 A. **Copper drop:** the +12V feed to `PS1` is 51 mm of 1.5 mm track (1 oz: 0.33 mOhm/mm, 17 mOhm), 3.6 mV at 0.21 A; the extra drop it adds in the shared 3.8 mm +12V copper is under 1 mV.

**Board.** `PS1` sits along the bottom edge below `J1` and `U1`, its body 0.6 mm from the board edge. `C1` sits at its input end; `U2` sits between `J1` and `U1`, with `C4` beside it and `C3` between `U2` and `PS1`'s output end; `C2` and `R2` are in the right-hand lobe; `JP1` sits above `J1` next to `R1`. The capacitor footprints match the KEMET bodies (5.08 x 3.18 mm; project footprints `C_Radial_KEMET_C320_L5.08mm_W3.18mm_P2.54mm` and `..._C322_..._P5.08mm`), and every new part body is at least 0.48 mm from its neighbours' bodies and 0.6 mm from the board edge. All parts clear the AC/DC module outline, its spacers, `HS1` and the mounting holes.

Routed lengths (track, one way): `C1` to `PS1` pin 1 6.4 mm (+12V) and to pin 2 14.4 mm (GND); `C2` to `PS1` pin 4 14.6 mm (-15V) and to pin 6 7.7 mm (GND); `C3` to `U2` input 9.4 mm (-15V) and to `U2` GND 6.3 mm; `C4` to `U2` output 3.9 mm. The bottom strip holds only `PS1`, so `C2` and `C3` cannot sit closer; at the converter's switching frequency and 0.13 A these lengths are acceptable, and `C2` and `C3` together decouple the same -15V node.

Track widths: the -12V branch from `TB2` is 3.8 mm to 2.6 mm short of `JP1` pin 2 and 2.0 mm for that last 2.6 mm (the header pitch is 2.54 mm and a 3.8 mm track would touch pin 3); `PICO` is 3.8 mm from `J1` pin 14 to 2.4 mm short of `JP1` pin 3, then 2.0 mm; `REG` is 3.8 mm from `C4` to `JP1` pin 1, 1.5 mm for the 2.7 mm from `C4` to `U2`, and 0.8 mm for the last 1.2 mm onto `U2`'s 0.9 mm wide output pad (the SOT-89 pins are at 1.5 mm pitch). The -12 V current is 0.1 A at most, so the narrow sections have a large margin (a 0.8 mm, 1 oz track carries about 2 A for a 10 C rise).

## Changes in this fork

### v4.0 (23 December 2026)

- **Schematic:** new `KiCad/X68000_PicoPSU_v4.0.kicad_sch`, drawn in KiCad 10, with the same circuit as v3.1. References standardised: `J1` (PicoPSU), `J2` (Fan), `U1` (74xx04), `R1` (4.7K); `TB1`, `TB2`, `H1`-`H8`, `LOGO1` unchanged. Power symbols and labels added; PWR_FLAGs for ERC; U1 shown as 74HCT04 (SN74HC04N and SN74LS04N fit the same socket).
- **Board:** renamed and updated to `KiCad/X68000_PicoPSU_v4.0.kicad_pcb` (KiCad 10 format), linked to the new schematic. Copper, drill and outline are unchanged from v3.1 except one dangling stub track; board DRC is clean, including schematic parity (0 errors, 0 warnings, 0 unconnected).
- **Silkscreen:** `QR1` and its QR code removed; `LOGO1` X68000 logo kept. Fork URL `https://github.com/costarc/X68000_PicoPSU_v4.0` and credit line "Based on X68K_Pico_PSU_v3.1 by FluffyRedLobster, mattsoft, cyo-the-vile" added. `PicoPSU V3.1` text changed to `PicoPSU V4.0`. Fan `GND`/`12V` labels moved clear of the module outline; module outline trimmed around `H7`/`H8`.
- **Gerbers:** regenerated with KiCad 10.0.9 as `Gerber/X68000_PicoPSU_v4.0_Gerbers.zip` (same 8 files, versioned names); old v3.1 KiCad files and Gerber zip removed from the working tree (they remain in git history).
- **-12 V supply:** optional on-board regulated -12 V supply (`PS1` MORNSUN B1215S-2WR3, `U2` 79L12 in SOT-89, `C1`-`C4`, `R2`) fed from the switched +12V, with jumper `JP1` selecting it (default) or PicoPSU pin 14 for `TB2` pin 5. PicoPSU pin 14 is now net `-12V_PICO`; the old -12V track from `TB2` is cut to reach `JP1`. New project footprints (`Converter_DCDC_MORNSUN_B_S-2WR3_SIP` and two KEMET radial capacitor footprints) and project symbol library. ERC 0; DRC 0 violations, 0 unconnected, 0 schematic parity issues. BOM items 14-22. See "-12 V supply".
- **Project:** `KiCad/fp-lib-table` points to the project footprint library (`KiCad/X68000_PicoPSU.pretty/`) and the standard KiCad 10 libraries via `${KICAD10_FOOTPRINT_DIR}`. `.history/` added to `.gitignore`.

### v3.1 tidy-up (earlier in this fork)

- **Board file:** net names added to all pads and tracks (7 nets); references named (`TB1`, `TB2`, `H1`-`H8`, `LOGO1`, `QR1`); `QR1` reference hidden; title block added.
- **KiCad project:** local state files removed from git and added to `.gitignore` (`*.kicad_prl`, `fp-info-cache`, backups); `fp-lib-table` uses `${KIPRJMOD}` instead of an absolute Windows path; plot and netlist paths relative or empty.
- **BOM:** module maker corrected to MEAN WELL (was "Bel Power Solutions"); JST housings and terminals for the module connectors added; optional 2-pin fan header added; notes column added; prices removed; LF line ends.
- **README:** earth point and HS1 clearance, module connectors and pinout, 1 oz copper requirement, PicoPSU and -12 V limits, fuse and protection notes, P.C polarity warning, `Images` folder name corrected, wire colours corrected, new file layout.

## Licence and credits

GPL-3.0 (`LICENSE`, unchanged). Design by Chris Chaplin (`FluffyRedLobster`, v3.1), based on `mattsoft/X68K_Pico_PSU_v2` by Matt Soft and `cyo-the-vile`, which builds on the original X68K_EZ_Pico_PSU; 3-prong earth suggestion by @leonkiriliuk; X68000 PRO alternative board by leaded-solder.

v4.0 schematic and board changes in this fork by Roni (`costarc`). The original author credits are kept in the schematic title block, in the README and on the PCB silkscreen; `LICENSE` is unchanged and the project stays GPL-3.0.
