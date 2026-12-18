# Spool roller stand 5 kg — plates (Creality K2 Plus, PLA)

Two 3MF files, same 2-plate layout in each. Plate 1 is the full set,
plate 2 is a test plate: **print plate 2 first** (1 bolt + 1 nut) and
check the nut screws onto the bolt smoothly by hand before printing
the rest. Plate 2 also carries 8 spare +0.01 nuts (see below).

All parts carry indented (recessed) text labels: SIDE FRAME,
CROSS MEMBER, SPACER, SLEEVE, BOLT, NUT, +0.01, WASHER. The
retainer clips were removed Dec 11, 2026 (Victor: "the clips are
not useful so remove them").

## `spool-roller-stand-5kg-complete.3mf` — 62 objects

| Plate | Contents | Count |
|---|---|---|
| 1 — All parts | 2 side frames, 2 cross members, 8 inner spacers, 8 sleeves, 8 printed M8 bolts, 8 printed M8 nuts (v5, 7.50 mm bore, labeled NUT), 16 printed washers | 52 |
| 2 — Test print | 1 bolt + 1 nut (same meshes) + 8 spare +0.01 nuts (7.51 mm bore, labeled +0.01) | 10 |

## `printed-m8-hardware.3mf` — 42 objects

| Plate | Contents | Count |
|---|---|---|
| 1 — All parts | 8 printed M8 bolts, 8 printed M8 nuts (v5, 7.50 mm bore, labeled NUT), 16 printed washers | 32 |
| 2 — Test print | 1 bolt + 1 nut (same meshes) + 8 spare +0.01 nuts (7.51 mm bore, labeled +0.01) | 10 |

**Extra parts:** the print includes extra washers (16 printed, 8
used — one per roller position — 8 spare) and nuts in two sizes
(8 standard, labeled NUT, plus 8 spare +0.01, labeled +0.01, on
plate 2 with the test pair). The +0.01 nuts are spares for when
batch-printed bolts run a touch tight for the standard nuts (Victor
tested +0.01 and +0.02 on Dec 11, 2026 — both worked; +0.01 is the
size in the file).

## Settings (both files) — Creality K2 Plus, as Victor printed it

- PLA, nozzle 210 °C, bed 60 °C, 350x350 bed
- **0.2 mm layers on every part** (bolts included)
- Infill: frames, cross members 25%; spacers, sleeves, bolts,
  nuts (including the +0.01 spares), washers 100%
- **Brim on bolts, nuts, and washers** (forced `outer_brim`, 10 mm,
  including the test pair and the +0.01 spares); no brim on side
  frames, cross members, spacers, sleeves. Set per-object;
  project-level brim is off
- **No supports**, except the two cross members in the complete
  file: **normal supports under the ends, 0.25 mm top Z distance**
- No printer preset embedded — pick the K2 Plus preset when opening
