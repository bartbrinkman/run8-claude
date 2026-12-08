# 03 Ground Texture Occlusion

**Graphics > Claude > Ground Texture Occlusion.** Setting `relief`, on by default. Three things, switched together:

1. **Ballast relief**: the roadbed's stones stand up, the gaps between them are dark, the ties sit flat on top, up to
   about 65 m from the camera (parallax occlusion through a height map made from the game's own bed texture).
2. **Road relief**: the same on roads, at 15 % of the ballast's depth.
3. **The ground**: the terrain's texture mix blended smoothly by its weight map instead of the game's stepped one, with
   the same kind of relief at the ballast's depth.

Ballast Blend (04) draws through this part's bed shader: with Ground Texture Occlusion off, Ballast Blend shows nothing.

## Constants

| Name | Value |
|---|---|
| depth | `reliefdepth` cm from the settings, default 2.5 cm (0.025 m) |
| reach | 0.05 / 0.00075 = 66.67 m (the game's own normal-map distance) |
| road share | 0.15 |
| relief shadow | `reliefshadow` (1 on), default 0 (off: it drew dark lines round the stones) |

## The beds and roads effect

The game draws all track beds with technique `TrackRender_NormalMapping` (its beds alone use it), and roads (and the
game's procedural buildings) with technique `TrackRender`, both of the effect loaded from `Content\Shaders\TrackRender.tkb`
and held in a static field of the renderer. `TrackRender_NormalMapping`'s vertex shader is shared with the vehicle
models' technique: give it a copy (append, 00 rule 2). Replace its pixel shader. Replace `TrackRender`'s vertex and pixel
shaders (its own).

Declare the game's parameters exactly as it does, in this order, so the constant buffer layout matches:
`float4x4 World; float4x4 ViewProj; float4 Color; float AOScalar; int XSize; int YSize; float2 UV[16];` then your own
`cbuffer R8Relief { float4 R8SunDir; float4 R8ReliefSet; }` (set: x depth in m, or 0 when off; y reach; z shadow 1/0;
w road share). Textures: `Texture0` (base color), `MRAOTexture`, `NormalMap`, `sampler TextureSampler`.

Output, as the game's G-buffer: `SV_Target0` color `float4(base.rgb, max(mrao.y, 0.004))`, `SV_Target1` normal
`float4(n × 0.5 + 0.5, max(mrao.x, 0.005))`, `SV_Target2` depth `pos.z`, `SV_Target3` AO `mrao.z × lit`. Read
the game's own pixel shaders' disassembly (D3DDisassemble on the effect's bytecode) to confirm these, and transcribe the
game's vertex transform for the copies: `wp = mul(pos, World); pos = mul(wp, ViewProj)`; normal, tangent and binormal
each `normalize(mul(float4(v, 0), World).xyz)`. Your vertex shaders also pass on the world position `wp.xyz` (relative
to the camera: the game's World already puts the eye at the origin) and the bed's object-space `pos.xz` (for 04).

### The bed pixel shader

1. (04's blend runs first; see 04.)
2. `d1 = ddx(uv), d2 = ddy(uv)`. All texture reads use `SampleGrad` with d1, d2 (the march moves uv; the gradients must not jump).
3. `a0 = Texture0.a` at uv. If `a0 < 0.97` (a texture that has your height in its alpha), march (below) with k = 1,
   else keep uv and lit = 1. Textures with alpha ≥ 0.97 are the game's own (buildings at 1): left as they are.
4. `base = Texture0` at the marched uv; `clip` where `base.a < 0.196` (the game's alpha cut).
5. MRAO at the marched uv. Normal mapping only when `pos.z / pos.w > 0.00075` (projected depth, the game's own rule):
   `r = NormalMap.xy × 2 - 1; n = normalize(r.x × t + r.y × b + sqrt(saturate(1 - r.x² - r.y²)) × n)`.
6. Output as above.

### The road pixel shader

As the bed's, without 04's blend and without normal mapping, marching only where `0.3 <= a0 < 0.97`, with k = road share.

### The march

Height at uv: `H(uv) = saturate((Texture0.a - 0.35) / 0.6)`.

Given uv, the camera-relative position p, the normal n, the depth share k:

1. `det = d1.x × d2.y - d1.y × d2.x`, `dist = |p|`. Return uv unchanged if `|det| <= 1e-12`, or `depth × k <= 0`, or `dist >= reach`.
2. `dp1 = ddx(p), dp2 = ddy(p)`; `dpdu = (dp1 × d2.y - dp2 × d1.y) / det`, `dpdv = (dp2 × d1.x - dp1 × d2.x) / det`.
   Return uv if either has squared length <= 1e-12.
3. `V = -p / max(dist, 1e-4)`; `vn = max(dot(V, n), 0.08)`; `fade = 1 - smoothstep(0.6 × reach, reach, dist)`;
   `Vt = V - n × dot(V, n)`;
   `duv = -(dot(Vt, dpdu) / |dpdu|², dot(Vt, dpdv) / |dpdv|²) / vn × depth × k × fade`.
4. `steps = lerp(24, 8, vn)`; layer = 1 / steps. Walk depth = 0, layer, 2 × layer ... with `uv_i = uv + duv × depth`:
   `gap = depth - (1 - H(uv_i))`. At the first gap >= 0: the answer is `uv_i` if it is the first step, else the linear
   interpolation between the previous and this uv at `-prevGap / (gap - prevGap)`. Stop after `steps` steps (at most 25).
5. The shadow (only when the shadow setting is on and `l = dot(R8SunDir, n) > 0.02`): `ht = H(uv_hit)`;
   `Lt = sun - n × l`; `luv = (dot(Lt, dpdu) / |dpdu|², dot(Lt, dpdv) / |dpdv|²) / l × depth × k × fade`; for
   j = 1..8: `t = j / 8 × (1 - ht)`, `occ = max(occ, (H(uv_hit + luv × t) - (ht + t)) × 12)`; `lit = 1 - saturate(occ)`.
   Without it lit = 1.

The sun direction: the game's static vector toward the sun in world axes (the one its sky and lighting use), set on
`R8SunDir` every tick.

## The height maps

The game's bed and road textures get copies whose alpha holds the height: `0` where the game's alpha cuts (`a < 0.196`),
else `0.35 + 0.6 × h` (so always below 0.97: your shader's sign that a texture is a copy). Made on the GPU, once per
game texture, by a full-screen pass into a render target of the texture's size and format (sRGB kept), with mips
generated, then copied into a plain `Texture2D` (the game's field holds a `Texture2D`).

For each texel q (integer coordinates, wrapping at the edges), with `L(q) = dot(rgb, (0.299, 0.587, 0.114))`:

1. The 3 × 3 neighborhood: the mean and standard deviation of L (all 9) and the min and max of L over the 8 neighbors.
   `smooth3 = 1 - smoothstep(0.05, 0.12, sd3)`.
2. `L = clamp(L(q), min8, max8)`: a lone bright or dark texel would make a spike.
3. The 9 × 9 mean m and standard deviation sd of L around q.
4. `h = 0.2 + 0.65 × saturate(0.5 + (L - m) / (2.5 × sd + 0.001))`; `hb = h`.
5. The ties, for textures listed in `data/ties.txt` (by the texture's name): the image is 8 tie bands stacked from its
   bottom, each H/8 texels tall. For band k with (vc, vh, u0, u1): `x0 = u0 × W, x1 = u1 × W`,
   `y0 = H - k × H/8 - (vc + vh) × H/8`, `y1 = H - k × H/8 - (vc - vh) × H/8`; with px, py the texel's coordinates,
   `e = min(px + 0.5 - x0, x1 - px - 0.5, py + 0.5 - y0, y1 - py - 0.5) + 0.5`. If e > 0:
   `top = 1 - 0.05 × (1 - h)`;
   `h += (top - h) × min(1, e) × lerp(smooth3, 1, saturate((min(px + 0.5 - x0, x1 - px - 0.5) - 0.03 × W) / 4))`
   (the tie's core flat whatever its grain; within 3 % of the width of its ends, where the outline may reach over
   stones, only the smooth texels are lifted).
6. A bed texture not in `ties.txt` gets the stones' relief without raised ties. A road texture: no ties.

A texture's name: the game keeps its track textures in a cache dictionary keyed by path
(`...\V3Routes\TrackTextures\<name>`, possibly with a trailing backslash): the name is the key's last path part.

## Giving the copies to the tiles

Each tick, over the game's loaded tiles: each tile has a list of bed groups (each with its bed texture) and a list of road
groups (each with its road texture). On: a group whose texture is not yet replaced gets your copy (made on first need,
kept per game texture; a texture you cannot name gets none); remember the group's own texture. Off: every remembered
group gets its own texture back. Forget groups whose tiles the game dropped.

Apply also swaps the effect (on: yours; off: the game's), and sets `R8SunDir` and `R8ReliefSet` each tick. Reply / log:
`ok relief on|off: <n> textures made, <n> bed groups given`.

## The ground

The game's near terrain tiles draw with technique `GBufferRenderNoTessellation` of `Content\Shaders\TerrainRender.tkb`
(an effect in a static field of the renderer). Its vertex shader is shared with the distant tiles' technique: append
your copy; replace its pixel shader. After a swap (either way) clear the game's "terrain parameters cached" flag (00
rule 4). Switched by the same `relief` setting; no menu item of its own.

The game's parameters, declared as it does: `matrix World; matrix ViewProj; float ClipDistance; float2 ScreenXY; float
Scalar; Texture2D Texture0..Texture4; Texture2D WeightMapTexture; Texture2D SnowAccumulationTexture; sampler
GroundTextureSampler; sampler WeightMapSampler`. Your own: a cbuffer with `groundBlend` = (1 smooth, sharpness 2,
breakup 0.1, breakup scale 2), `groundPom` = (2 occlusion, depth, 0, reach), `edgeSpan` = 1.5 (texels).

**Vertex shader** (the game's, transcribed, plus the position): uv passes; `snow = SnowAccumulationTexture.SampleLevel(
WeightMapSampler, uv, 0).r`; if `snow > 0.007` and `normal.y >= 0.5`, lift `pos.y += snow`; `wp = mul(pos, World)`;
`pos = mul(wp, ViewProj)`; pass on `wp.xyz` and `pos.z`.

**Pixel shader**:

1. `clip` where `pos.z > ClipDistance`. `wsize` = the weight map's size. The weight map's mip: `lod = max(0, 0.5 ×
   log2(max(|ddx(uv) × wsize|², |ddy(uv) × wsize|²)))`.
2. `clip` where the plain weight sample's four channels sum to 0 (no ground).
3. The smooth weights `w(uv)`:
   - Breakup: `p = uv × wsize × 2`; `o = (sin(p.x × 1.7 + 1.3 cos(p.y × 1.1)), cos(p.y × 1.9 + 1.2 sin(p.x × 1.3))) × 0.5`;
     `q = clamp(uv + o × 0.1 / wsize, 0.5 / wsize, 1 - 0.5 / wsize)`.
   - If lod > 0.5: `w = W(q)` (a texel smaller than a pixel: its steps cannot show). Else blur along the edge:
     `tx = 1 / wsize`; `ex = W(q + (tx.x, 0)) - W(q - (tx.x, 0))`, `ey` likewise in y (four-channel differences);
     `a = ex·ex, c = ey·ey, b = ex·ey`; `l = 0.5(a + c) - sqrt(0.25(a - c)² + b²)`; the edge direction
     `t = normalize(b, l - a)` if |b| > 1e-6, else (1, 0) if a < c, else (0, 1); coherence
     `coh = saturate((0.5(a + c) - l) × 2 / (a + c) × 2 - 1)` if a + c > 1e-5, else 0; `o = t × tx × 1.5 × coh`;
     `w = 0.2 W(q) + 0.2 (W(q + o/2) + W(q - o/2)) + 0.2 (W(q + o) + W(q - o))`. `W` samples the weight map at mip lod.
   - Sharpen: `sum = Σw`; `ws = pow(max(w, 0), 2)`; if Σws > 1e-6: `w = ws × sum / Σws`.
4. `total = Σw + 0.1`; `base = 0.1 / total`; `w /= total` (the game's own mix: the weights plus 0.1 of Texture4).
5. The color at uv: `mix(uv) = base × T4 + Σ w_i × T_i` at `uv × 50` (the game's repeat), each texture read only where its
   weight > 0.004 (`[branch]`).
6. Relief (when dist < reach and the uv's `det > 1e-14` and the derivative vectors are non-zero, as the march above with
   `d1 = ddx(uv) × 50`, `d2 = ddy(uv) × 50`): height `h = saturate(luma(mix) × 1.6)`; `steps = lerp(16, 6, vn)`, at most 17;
   the same walk; depth = the ballast's depth.
7. `c = mix(marched uv) × Scalar`; the game's snow: `snow = min(saturate(SnowAccumulationTexture.Sample(uv).r × 50), 0.8)`;
   `color = float4(lerp(c, 1, snow), 1)`; `normal = float4(n × 0.5 + 0.5, 0.004)`; `depth = pos.z`; `AO = 0`.
8. Mark every `if` and loop that depends on per-pixel data `[branch]` / `[loop]`: left to itself the compiler flattens
   them and the march runs on every pixel (a few fps).

## Acceptance

- B1. On (default): the log names each bed texture given a height map (`<name> <w>x<h> <format>`), the reply of
  `relief` counts textures made and bed groups given > 0 near track.
- B2. A camera 1.5 m above a mainline's ballast, pitched -30°: with relief on, the bed's pixels show more local contrast
  (stone shading) than off, and the ties' tops are uniform; from 80 m away, on and off are the same within noise (fade).
- B3. Off: every bed and road group has the game's texture back (`get` on a group's texture field equals the remembered
  original), the game's effects back, the terrain's parameter flag cleared. On again: the same copies reused (no new
  textures made, log).
- B4. The weight map's blend: at a terrain texture boundary seen from 10 m, the transition with relief on is smooth
  across a pixel distance of several texels; off, it follows the weight map's texel steps.
- B5. No shader error in the log; fps with it on no less than 85 % of off at the test camera (report both).
