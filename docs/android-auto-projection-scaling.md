# Android Auto projection scaling — making Waze legible

On-device research into scaling the **projected Android Auto** surface on the S3XY
DASH, contributed by an owner working on firmware 6.11.4. The goal was a long-standing
one: make **Waze** readable in the car — both the map and its floating
maneuver / ETA / street boxes — without breaking the Android Auto system menus.

This is research notes, not an extension (yet). It documents the mechanism, the one
lever that worked, and the ones that didn't, so someone can wrap it as a dedicated
extension. No vendor libraries are bundled; everything below is a description of
behavior observed on an owner's own device.

The projection code lives in `/res/lib/liblylinkaa.so` (the DASH's Android Auto /
LYlink head-unit library — stripped ARMv7, PIC). All offsets below are for the
**6.11.4 stock** `liblylinkaa.so` (md5 `e180b1b5…`) and will move between releases;
re-derive them per firmware version.

## The mechanism wall: why Waze ≠ Google Maps

Android Auto apps split into two rendering styles, and only one of them scales with
the usual knobs:

- **Google Maps** draws its navigation chrome through the AA framework
  (`androidx.car.app` templates). The phone renders that at the system density, so it
  scales cleanly and stays legible.
- **Waze** draws *everything* — map, maneuver card, ETA and street boxes — in its own
  native GL surface (a Godot engine, `libwaze.so`), sized from the **density and
  resolution the head unit advertises**. Patching the Waze APK is a dead end: the text
  lives in a stripped ~72 MB native engine, not in resources. So the only knobs that
  move Waze are the head unit's advertised `VideoConfiguration`.

Density here is a real DPI. For a ~10″ 1080p panel the stock formula gives ≈220 dpi
(`DPI = √(px²)/√(mm²) × 25.4`, the `25.4` constant sits at file offset `0x68780`).
Raising density *does* enlarge Waze — but it also shrinks the **dp canvas**
(`dp = px / (dpi/160)`): 1080p at 286 dpi ≈ 1074 dp wide, at 330 dpi ≈ 931 dp. The AA
system menus overflow once the dp canvas drops too far, so density alone is capped at
about ×1.3 (menus start breaking near ×1.5). At the ×1.3 ceiling Waze's subtext is
still small.

Within the `{density, resolution}` pair there is no free lunch: anything that enlarges
Waze also shrinks the dp canvas that breaks the menus.

## The VideoConfiguration field map

Each advertised config is a `0x2c`-byte entry built in `fcn.000675a0`, with a
presence bitmap at struct offset `0x28`. Reconstructed field map:

| struct | field | meaning | status |
|-------:|:-----:|---------|--------|
| `0x04` | 1 | `video_resolution` (enum: 800×480=1, 720p=2, 1080p=3, portrait=6/7) | tuned — see failed resolution cap below |
| `0x08` | 2 | `video_frame_rate` (30/60) | untouched |
| `0x0c` | 3 | `margin_width` | untouched |
| `0x10` | 4 | `margin_height` | untouched |
| `0x14` | 5 | `dpi` / density (the `25.4` lever) | the usual lever; ×1.3 ceiling |
| `0x18` | 6 | `decoder_additional_depth` | untouched (not a size knob) |
| `0x1c` | 7 | **`viewing_distance`** | **never advertised by stock** — the win, below |
| `0x20` | 8 | computed real-dim / aspect (×10000 fixed point) | untouched |

The entry builder sets its presence bits with a single `orr r2, r2, 0xbc`
(bits 2,3,4,5,7 → fields 3,4,5,6,8); fields 1 and 2 are set by separate setters
(`fcn.0004fbac`, `fcn.00050d00`). **Bit 6 is clear in `0xbc`, so field 7
(`viewing_distance`) is never written in any of the stock configs.**

## What worked: advertise `viewing_distance` (field 7)

`viewing_distance` is Android Auto's "the screen is far away → scale the readable UI
up" hint. It is *designed* to enlarge chrome and text, and the DASH never sends it. The
theory was that it could enlarge Waze's surface **without** shrinking the global dp
canvas — i.e. decouple "scale Waze" from "break menus."

**Confirmed in-car: it works.** Advertising `viewing_distance = 1024` produced visibly
larger Waze maneuver / ETA / street boxes and a more zoomed, legible map, with the AA
system menus still intact — the result the density lever alone could never reach.

The patch is three same-size instruction edits in `fcn.000675a0` (it repurposes the
always-zero field-6 write into a field-7 write, so nothing changes size):

1. `orr r2, r2, 0xbc` → `orr r2, r2, 0xdc` — set presence bit 6 (field 7).
2. the field-6 value write → move the chosen value into the value register
   (`viewing_distance` must be a legal ARM MOV immediate, e.g. 1024).
3. the store `str …, [obj, 0x18]` → `str …, [obj, 0x1c]` — write field 7, not field 6.

`VideoConfiguration` changes apply only on a clean **reboot**, not on an app relaunch.
A single owner tested the value `1024`; it is a legal MOV immediate and gave a good
result, but the units are undocumented, so the value is worth sweeping (256 / 1024 /
4096 bracket two orders of magnitude) for anyone dialing it in on other panels.

## What didn't work

- **Density past ×1.3** — AA system menus overflow the shrinking dp canvas near ×1.5.
  This is the ceiling that motivated the whole search.
- **Capping resolution to all-800×480** (to force a uniform upscale while keeping high
  density) — **black screen**; aspect / surface desync, AA would not project.
- **Patching the Waze APK** — its UI text is in a stripped native Godot engine
  (`libwaze.so`), not in Android resources, so there is nothing to patch there. Use
  Google Maps when you need framework-rendered legibility; use the field-7 lever when
  you want Waze specifically.
- **Lower-odds, untested:** margins (fields 3/4 — likely reposition rather than scale),
  field 8 (computed real-dim), and a *partial* resolution cap that keeps a valid
  landscape mode (720p) instead of all-480. These remain open if someone wants to push
  further.

## Turning this into an extension

A dedicated extension could apply the three-instruction `liblylinkaa.so` patch (and,
optionally, the existing density lever) through Dashborne's overlay mechanism rather
than a persistent flash edit — exposing `viewing_distance` (and a density cap) as a
boot-menu toggle, re-derived per firmware release. The patch is tiny, size-neutral, and
fully reversible by booting without the card. A "Waze legibility" / "projection
scaling" extension alongside **Better Display Controls** would be a natural fit.

## References

- Android Auto `VideoConfiguration` is part of the AA receiver (GAL) protocol; the
  field semantics above were reconstructed from the DASH's own `liblylinkaa.so`.
- Density ↔ dp relationship: standard Android `dp = px / (dpi / 160)`.
