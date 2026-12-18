# 5 kg Spool Roller Stand — 8 Bearing Rollers, Printed M8 Hardware

A loaded 5 kg spool (~5.8 kg) was tripping a printer's filament-jam sensor even though nothing was jammed — the extruder was fighting the spool's weight and inertia. This stand fixes that, and it has proven itself in daily use feeding a 5 kg ASA spool.

Each spool flange rides on four wide printed sleeves (eight rollers total). Every sleeve runs on two 608 bearings, and the clamp stack squeezes **only the bearings' inner races**, so the outer races and sleeve spin completely free. Flick the loaded spool and it coasts for several seconds.

> **Tested and proven on the Polymaker 5 kg spool (300 mm OD x 160 mm wide, 32 mm centre hole). It may not work on other spools — check your spool measurements (flange diameter, width, flange thickness/rim shape) before printing.**

Everything except the bearings is printed — including the M8 bolts, nuts and washers. The only hardware you supply is **16x standard 608 skate bearings** (22 mm OD x 8 mm ID x 7 mm wide). Metal M8x40 bolts, nuts and washers can replace the printed hardware later if you want.

## Files

- `spool-roller-stand-5kg-complete.3mf` — whole job, 2 plates, print settings set per-object. No printer preset embedded; pick your printer preset when opening.
- `STL/` — individual parts: `side_frame` x2, `cross_member` x2, `sleeve` x8, `inner_spacer` x8, `bolt` x8, `hex_nut` x8, `washer` x16 (8 used, 8 spare), plus `hex_nut_plus_0.01` spare nuts with a slightly larger bore for bolts that run tight.
- `Manual/HTML/index.html` — full assembly manual (open in a browser, works offline).
- `exploded_assembly.png` — exploded view of one roller position.
- `photos/` — cleaned listing photos.
- `PLATES.md` — plate contents and settings.

Every part has its name recessed into it (SIDE FRAME, CROSS MEMBER, SLEEVE, SPACER, BOLT, NUT, +0.01, WASHER).

## Print settings (as printed and proven)

- PLA, nozzle 210 °C, bed 60 °C, **0.2 mm layers on every part** (bolts included)
- 4 walls, 5 top / 3 bottom layers
- Infill: side frames and cross members 25%; sleeves, spacers, bolts, nuts, washers 100%
- Supports: **none**, except normal supports under the cross-member ends, 0.25 mm top Z distance
- Brim: forced outer brim on bolts, nuts and washers only; no brim on frames, cross members, spacers or sleeves
- Largest part is 280 mm, so you need a bed that fits it (printed on a Creality K2 Plus, 350 mm bed)

PLA is fine at room temperature; it can creep slowly under a sustained ~6 kg load, so reprint in PETG if the frames sag over weeks.

## Print the test plate first

**Plate 2 first** — 1 bolt + 1 nut (plus the spare +0.01 nuts). Check the nut screws onto the bolt smoothly by hand before printing the full set. If it binds, dry the filament, drop nozzle temperature 5 °C, or slow the outer walls. If batch-printed bolts run tight, use the +0.01 nuts.

## Assembly

1. Fit the cross-member tenons into the frame slots, front and back. Frames 170 mm apart inside to inside, square and parallel. Epoxy is optional — the stand works dry-fit.
2. One roller position, repeat x8:
   - Bolt through the frame, head on the outside.
   - One washer on the bolt, against the frame.
   - Set two 608 bearings in the sleeve, flush to one end.
   - Sleeve on the bolt, flush end next to the frame.
   - Spacer on the bolt.
   - Nut on and hand tighten. The sleeve must still spin free — if it drags, back the nut off a quarter turn.
3. Set the spool in from above — it should rest on all 8 sleeves.
4. Route filament to the printer as straight as possible, no sharp bends.

See `Manual/HTML/index.html` for the full manual with photos, checks and troubleshooting.

## Check before use

- **Spin test:** flick each sleeve, then the loaded spool. Both should spin freely for several seconds and coast to a stop.
- **All 8 sleeves touching:** if one sleeve is clear of the flange, the frames are not parallel — re-check cross-member joints and frame spacing.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0) — see `LICENSE`. Share and remix, including commercially, with attribution.
