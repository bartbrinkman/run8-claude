# data/

Use as given; do not measure again. Embed in `R8Hook.dll` as resources.

## heat.txt

One locomotive body per line, space separated:

```
<body key> <bodyY> [f x y z r]... [s x0 x1 y z0 z1]... [e x y z]...
```

- `<body key>`: `v3railvehicles/body/<model file name, lowercase, no extension>`.
- `<bodyY>`: meters; the body mesh's offset below the unit's reference point (a source's y is taken relative to it: `y - bodyY + 0.05`).
- In the body's frame, meters: x across (right), y up, z along (forward).
- `f x y z r`: a radiator fan, its centre and radius.
- `s x0 x1 y z0 z1`: a radiator section, the box x0..x1 across, z0..z1 along, at height y.
- `e x y z`: an exhaust stack's outlet.

A token that is not `f`, `s` or `e`, or a source cut short, ends the line's parsing.

## ties.txt

One roadbed texture per line: its name (the texture's file name, case-insensitive), then 32 numbers: 8 tie bands × 4
values `vc vh u0 u1`. The texture's image is 8 bands of equal height stacked from its **bottom**, one tie per band. In
band units, the tie spans v from `vc - vh` to `vc + vh` (v measured within the band, from its bottom); across, u from `u0`
to `u1` (fractions of the width). Used by 03's height maps.

## ui-layout.txt

Layout edits for Claude UI Style (07), format in the file's header.

## fonts/

Sofia Sans and Sofia Sans Condensed static weights (`.ttf`), by the Sofia Sans Project Authors, SIL Open Font License 1.1
(`OFL.txt`). Embed as resources named `font.<file name>`.
