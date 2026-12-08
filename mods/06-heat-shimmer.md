# 06 Heat Shimmer

**Graphics > Claude > Heat Shimmer.** Setting `heat`, on by default. Run8 draws no heat. The mod shows hot air
rising over running locomotives' radiators, fans and exhaust stacks: where the view passes through it, the scene behind
is sampled slightly off, by noise that rises with the air.

## Where it draws

The game's **haze pass**: technique `Haze` of `Content\Shaders\Haze.tkb`, a full-screen pass with `Texture2D ColorMap`,
`Texture2D<float> DepthMap`, `sampler MapSampler`, `float3 LigneBlue`, `float4x4 IVP` (the inverse view-projection,
camera-relative: the eye at the origin), `float4 HazeSettings`. Replace its pixel shader with yours: the shimmer's offset
first, then the game's own haze, unchanged, on the offset uv. Swap the effect (a subclass of `Effect` whose `OnApply`
sets the heat parameters at every draw), and refresh the game's parameter cache (00 rule 4). Off: the game's effect back.

The game's haze, which your shader must reproduce exactly after the offset (confirm against the game's bytecode):
`result = ColorMap(uv)`; `depth = DepthMap(uv)`; position = `(uv × 2 - 1, depth, 1)` with y negated, times IVP, divided by
w; `distance = |position|`; `infinite = depth == 0 ? 0 : 1`;
`rgb = lerp(rgb, LigneBlue, clamp(distance / 20000, 0, 1) × infinite)`; `hazeDepth = 350 / max(350, position.y) × distance`;
`f = exp(-hazeDepth × HazeSettings.w)`; `rgb = rgb × f + HazeSettings.rgb × (1 - f)`; alpha 1.

## The sources

`data/heat.txt` (format in `data/README.md`): per locomotive body, its body offset and its sources in the body's frame:
fans (`f`: centre, radius), radiator sections (`s`: a box), stacks (`e`: an outlet point). Embedded in the dll; log
`Heat shimmer: <n> bodies`.

A unit's body key: `v3railvehicles/body/` + the lowercased file name without extension of the unit's body model name
(the unit's own model name field, else its fallback name field). Units without a key in the file get no heat.

## Each tick (250 ms)

The running locomotives within 1000 m of the camera, nearest first: every train's units that are locomotives (the
locomotive class) whose engine is running or cranking (the same condition the game uses for exhaust smoke). A unit's
place: its first truck/body entry's position and tile, relative to the camera's tile and position (tile differences
times the tile size, z inverted as in 00).

## Each draw: the columns

At most **48 columns**. For each picked unit, in order, while there is room, with its body frame from its first entry's
world matrix: R = (M11, M12, M13) across, U = (M21, M22, M23) up, Z = (M31, M32, M33) along; o = its place relative to
the camera; a source's point (x, y, z) in the body frame is `o + R x + U (y - bodyY + 0.05) + Z z`.

The engine's state, from three of the locomotive's values: `load` = its rpm as a fraction of its top rpm, clamped 0..1
(the value the game's exhaust smoke speed is computed from: smoke speed `0.5 + 2 load²`), `rpm` its rpm now and
`rpmTarget` the rpm it is climbing to (a step up in notch makes rpm < rpmTarget for a while: a surge):
- `rr = rpmTarget > 0 ? clamp(rpm / rpmTarget, 0, 1) : 1`
- `surge = 1 + (0.6 + (0.08 - 0.6) × rr - 0.08) / 0.52 × 0.6`
- strength `I = min(1.6, (0.3 + 0.7 load) × surge)`
- rise speed of radiators and fans `v = (1 + 9 load²) × (1 + 1.5 (1 - rr))` m/s; of stacks `vs = 0.5 + 2 load²` m/s
  (as the game's smoke leaves the stack).

Each source keeps a phase (meters risen, per unit, modulo 1000), advanced by its speed × the time since the last draw
(at most 0.25 s).

| Source | base point (HeatP.xyz), strength (w) | along (HeatF), half length | across (HeatS), half width |
|---|---|---|---|
| fan `f x y z r` | point (x, y, z), I | Z, r | R, r |
| radiator `s x0 x1 y z0 z1` | point ((x0 + x1)/2, y, (z0 + z1)/2), I | Z, \|z1 - z0\| / 2 | R, \|x1 - x0\| / 2 |
| stack `e x y z` | point (x, y, z), I × 4 | Z, 0.35 | R, **-0.35** (negative: a stack) |

HeatU = (U, phase). Globals: `HeatT = (fineness 1, column count, strength 0.0004, largest bend 0.00025 in uv)`,
`HeatR.x = rise 9 m`.

## The pixel shader

Noise: `hash(p) = frac(q.x q.y q.z (q.x + q.y + q.z))` with `q = frac(p × 0.3183099 + 0.1) × 17`; value noise `n(x)` =
trilinear interpolation of hash at the 8 integer corners with smoothstep weights `f² (3 - 2f)`.

`pos(uv, depth)` = the IVP unprojection as in the haze; `far(uv) = depth == 0 ? 1e6 : |pos(uv, depth)|`.
The view ray `d = normalize(pos(uv, 0.5))`. For each column i (H = rise):

1. In the column's frame (S across, U up, F along; c its base): ray origin `o = (dot(-c, S), dot(-c, U), dot(-c, F))`,
   direction `r = (dot(d, S), dot(d, U), dot(d, F))` (components of magnitude < 1e-6 set to 1e-6).
2. `hw = |HeatS.w|`, `hl = HeatF.w`, `fade = HeatS.w < 0 ? 0.0056 : 0.05`. The box: x in ±(hw + 0.35 H), y in 0..H,
   z in ±(hl + 0.35 H). Slab-intersect: `a = max(tnear, 0)`, `b = min(tfar, far(uv))`; skip if b <= a.
   `nearAir = min(nearAir, a)`.
3. 6 samples at `t = lerp(a, b, (k + 0.5) / 6)`, `q = o + r t`: `h = saturate(q.y / H)`, `wide = 1 + 1.6 h`;
   density = `(1 - smoothstep(hw × wide, hw × wide + 0.4 + 0.3 h H, |q.x|)) × (1 - smoothstep(hl × wide, hl × wide +
   0.4 + 0.3 h H, |q.z|)) × (1 - h)² × smoothstep(0, fade, h) / wide`;
   `nq = (7 q.x, 5 (q.y - 2 phase), 7 q.z) × fineness`;
   `g += density × ((n(nq), n(nq + (17.3, 5.1, 9.7))) - 0.5 + 0.5 × ((n(2.7 nq + 3.1), n(2.7 nq + (11, 2, 7))) - 0.5))`.
4. `tm = (a + b) / 2`; `behind = far > 1e5 ? 1 : lerp(0.6, 1, saturate((far - tm) / max(far, 1)))`;
   `oc = g / 6 × (b - a) × HeatP.w × behind × strength`; cap its length at `largestBend × max(1, HeatP.w / 1.6)`;
   `off += oc`.

Then `uv2 = uv + off`; use uv2 only if off ≠ 0 and `far(uv2) >= nearAir` (nothing in front of the hot air moves), and
draw the game's haze at that uv.

## Acceptance

- E1. A session with a locomotive whose engine runs within 1000 m: the effect is swapped in (log
  `Heat shimmer in the game's Haze pass`), the column count set at each draw > 0; engines stopped: count 0 within one tick.
- E2. Two screenshots 0.5 s apart, camera 15 m from an idling unit, looking across its roof against the sky: pixels in the
  air above the radiators differ between the shots, pixels of the unit's body and of the sky away from the air do not.
- E3. At notch 8 (`drive 1 8 0 0`, train held by brakes or handbrakes) the per-pixel change above the radiators is larger
  than at idle (report a measure: mean absolute difference over the region).
- E4. Off: the game's haze effect back, the image identical to the game's (two shots with nothing moving are equal).
- E5. 48 columns at most; units beyond 1000 m never picked.
