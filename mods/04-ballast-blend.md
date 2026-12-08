# 04 Switches: Ballast Blend

**Graphics > Claude > Switches: Ballast Blend.** Setting `beds`, on by default. Command `beds [on|off]`.

The game sweeps each switch leg's whole roadbed, so through a turnout two beds lie on each other: you see the top bed's
edge, and the ties of the two beds cross. The mod keeps the game's beds and marks, in their vertices, which bed each one
lies on and on which side; the bed pixel shader (03) then keeps each bed on its own side of the midline between the two
tracks up to the frog, and fades the two into each other past it. It needs Ground Texture Occlusion on (its shader).

## Terms

- **Bed mesh**: one of a loaded tile's bed groups (03) that has both a vertex buffer and an index buffer. The game's bed
  vertex has position, normal, uv (TEXCOORD0), tangent, binormal.
- **Piece**: one connected sweep inside a bed mesh: the triangles joined by shared indices (union-find over each
  triangle's three indices).
- **Fit** of a piece: its centerline as a circle `(cx, cz, R, W)` in the tile's xz frame: centre, radius, and W the
  largest distance of its vertices from the circle (about the bed's half-width). A straight line is a circle of R = 100 km.
- **u across the bed**: the game's bed ring puts the tie band (the ties' ends) at u = 0.148 and 0.852, 2.6 m apart; the
  bed's full ring is 4.1 m. A vertex's distance from its own centerline in m: `own = |u - 0.5| × 2.6 / 0.704`.
- **Frog distance**: 1.489 m: up to the frog the two centerlines are closer than the rails' spacing.

## Per tile (once, in the background)

A tile is done once; the loop does one tile at a time (00). On the game's thread only the buffer reads; everything else
runs in a background task; the game's thread then swaps the new buffers in.

1. **Meshes.** The tile's own bed meshes, then those of every loaded tile at most one step away in x and z, moved into
   this tile's frame (east neighbor +844.3211059570312 in x; tile z + 1 at -1026.0821533203125 in z), as partners only.
   A neighbor's mesh is kept only if some vertex lies within 60 m of the tile (x in (-60, 904.33), z in (-1086.09, 60)).
   If the tile has no bed meshes yet, or none has an index buffer, it is not ready: try again next tick.
2. **Read** each mesh's vertices and indices on the game's thread. Keep the game's own vertex array per mesh (the first
   time it is read) and its geometry arrays (x, y, z, u, v, indices) per mesh: a tile done again starts from the game's.
3. **Pieces** by union-find per mesh, numbered across all meshes.
4. **Fit** each piece with 3 or more vertices: the PCA axis of its xz points (angle `0.5 atan2(2 Sxz, Sxx - Szz)`),
   s along it and o across it from the mean; least squares `o = a + b s + c s²`; `W = max |o - (a + b s + c s²)|`;
   `R = 1e5` if `|c| < 5e-6` else `1 / (2|c|)`; the centre = the mean + normal × a + normal × sign(c) × R (sign 1 for c >= 0).
   No fit when R < 50 or W > 3.
5. **Overlaps.** Index triangles into 2 m grid cells by the cells they actually cross (per row of cells, the triangle
   clipped to the row: the game's bed triangles run up to 234 m along the track, a bounding box is too coarse), and
   vertices into 2 m cells. For each vertex of piece P: the pieces that **touch** it (a vertex of another piece within
   5 cm, searched in the 3 × 3 cells around); for each triangle in its cell of a piece Q ≠ P, not touching, counted once
   per Q: if the vertex's y is within 0.5 m of the triangle's mean y and the vertex lies in the triangle (2D, edge
   tolerance 1e-4): count(P over Q) += 1, and add the vertex's x, z to the sum for (P, Q).
6. **Partners.**
   - P's partner = the Q with the largest count(P over Q) among Q that have a fit.
   - Then for each counted pair (P over Q): if Q has no partner and P has a fit, Q's partner = P (a straight under a
     curve has few vertices over the curve: it takes the curve lying over it).
   - Then over the pairs by count, largest first: if count >= 20 and P has a fit, and Q's partner is not P, and the count
     is larger than Q's count over its current partner and larger than Q's best count: Q's partner = P (a piece clearly
     covered by another takes that one, not a neighbor merely touching it).
   - Pieces still without a partner (for example past a frog each leg is one piece of two rings sharing an end, so every
     vertex is shared and none counted): sample each of their triangles at barycentric weights (0.6, 0.2, 0.2),
     (0.2, 0.6, 0.2), (0.2, 0.2, 0.6), (1/3, 1/3, 1/3), (0.45, 0.45, 0.1), (0.1, 0.45, 0.45), (0.45, 0.1, 0.45), with the
     same inside test (no touching rule); partner = the most counted piece that has a fit or a **ring fit**, and that
     piece takes its ring fit if it had none.
   - **Ring fit** of a two-ring piece: ring 1 = the points within 5 m of its first point, ring 2 the rest (all within 5 m
     of ring 2's first point, else none); at least 2 points each and 4 in all. Each ring's centre and its PCA axis (across
     the track). The circle's centre where the two axes meet, R the mean distance of the two ring centres from it (capped
     at 1e5); parallel axes (|cross| < 1e-4): a line, R = 1e5, centre R along the normal of the ring centres' line (none if
     the ring centres are < 1 m apart). None when R < 50 or W > 3.
7. **Two partners far apart** (a main between two switches): for a piece with overlaps of count >= 3 on two or more fitted
   pieces whose mean overlap positions are more than 30 m apart: each vertex uses the partner whose overlap position is
   nearest to it.
8. **Side.** For each piece (per partner where it has several): `corr = Σ (u - 0.5) × | |vertex - centre(partner)| - R(partner) |`
   over its vertices. corr < 0: its high-u edge faces the partner; else its low-u edge.
9. **Switch sizes.** From the game's switch data (every route's switches): each switch's angle (the abs of the angle of
   its curved leg's track section, the one flagged curved with a non-zero angle, in degrees) and its stand's tile and
   x, z. Read once per session. Stands of 3.82° and of 7.5° (±0.01), moved into this tile's frame (own or loaded neighbor tiles).
   - **f75** piece: has a partner and a point within 40 m of a 7.5° stand.
   - **stretch** piece: has a partner and a fit with R < 99999 (curved), and a point within 40 m of a 3.82° stand.
10. **3.82° ties lined up.** For each stretch piece P with partner Q: Q's v as a linear function of the arc length
    `s = atan2(z - cz, x - cx) × R` along Q's circle (least squares, s measured from Q's first vertex). Each vertex of P gets
    `vRef` = Q's v at the vertex's own s, its uv.v set to vRef, and `vDelta = v_own - vRef` kept for the tangent.
11. **Neighbors to redo.** The loaded neighbor tiles whose beds pair with this tile's (either way). When a tile is done
    for the first time, mark those as not done, so they are done again with it loaded.
12. **New vertices**, for the tile's own meshes:
    - A piece with two far partners: split its triangles at the midpoint of their longest edge while any edge is longer than
      4 m (midpoints shared per edge, no cracks; a new vertex is the average of every field of the two); new indices.
    - Per vertex with partner Q (for split pieces, the partner nearest the vertex), corr as above:
      `code = (corr < 0 ? 0.3 : 0.6) + (f75 ? (role ? 3 : 2) : 0) + min(2.5, W(Q) × 1.30 / 2.05) / 10`
      where, of the two f75 pieces of a pair, exactly one has role = true (for example the one with the higher piece
      number). Without a fitted partner: code = 1.
    - Stretch piece vertex with a vDelta: tangent = `(vDelta / ln, 1 / ln, 0) × (code + 1)`, `ln = sqrt(vDelta² + 1)`.
      Any other vertex: its tangent rescaled to length `code` (when its length > 1e-6).
    - Binormal = `(cx, cz, R)` of Q's fit.
    - uv.v = vRef where step 10 set one.
13. **Swap** (game's thread): if the tile is still loaded: per mesh, the index buffer first when it changes (keep the game's
    own indices; the game draws the index buffer's element count), then a new vertex buffer; dispose the replaced ones.
    Mark the tile done. Log errors as `Turnout Blend: <message>`.

**Off**: for each done tile, every mesh gets new buffers from the kept game vertices and indices; all state cleared. Reply
`ok <n> meshes put back`. **No session**: all state cleared. Reply of `beds`: `ok on|off tiles <n>`.

## The shader's half (in 03's bed shaders)

The vertex shader decodes the tangent's length `tl` (bw: the partner's tie band half-width, signed by the facing edge):

| tl | meaning |
|---|---|
| 0.3 to 0.56 | `bw = (tl - 0.3) × 10`: high-u edge faces the partner |
| 0.6 to 0.86 | `bw = -(tl - 0.6) × 10`: low-u edge faces it |
| + 1 (1.3 to 1.56, 1.6 to 1.86) | the same, a 3.82° stretch piece: `vd = tangent.x / tangent.y` |
| + 2 (2.3 to 2.56, 2.6 to 2.86) | the same, a 7.5° piece (f75) |
| + 3 (3.3 to 3.56, 3.6 to 3.86) | the same, a 7.5° piece of role 1 |

For any flagged vertex the normal map's binormal is `normalize(World × cross(tangent / tl, normal))` instead of the
vertex binormal (which now carries the partner's circle). Pass on the raw binormal (the circle), the object-space
`pos.xz`, bw, the flags and vd.

The pixel shader, before the relief march, when bw ≠ 0:

- `dB = | |pos.xz - circle.xy| - circle.z |` (distance from the partner's centerline); `own` as above;
  `full = |bw| × 2.05 / 1.30` (the partner's half-width); facing = `bw > 0 ? u > 0.5 : u < 0.5`.
- Only where facing and dB < full:
  - own + dB < 1.489 and f75: `k = saturate(0.5 + (dB - own) / 0.3)`; threshold `th` from the 4 × 4 ordered dither
    {0, 8, 2, 10, 12, 4, 14, 6, 3, 11, 1, 9, 15, 7, 13, 5} at `(pixel.x & 3, pixel.y & 3)` as `(value + 0.5) / 16`, role 1
    uses `1 - th`; `clip(k - th)`. (One threshold for both would leave holes where both drop a pixel.)
  - own + dB < 1.489 (up to the frog): `clip(dB + 0.02 - own)`: a hard line 2 cm past the midline.
  - past the frog: `k = saturate(0.5 + (dB - own) / (2 × 0.15))`, `clip(k - th)`.
- A stretch piece: rebuild its tangent frame per pixel from the uv's screen derivatives (`dpdu` from the world position's
  derivatives; `t = normalize(dpdu - n dot(dpdu, n))`, `b = cross(t, n)`); `sep = facing ? own + dB : max(dB - own, 0)`;
  if `saturate((sep - 1.489) / 0.3) > th`: `uv.y += vd` (its own ties fade in over 0.3 m past the frog).

## Acceptance

Test switches (approved one by one with the original): **BNSF_UP_FresnoModesto 296, 314 and 362**, and
**BNSF_BakersfieldSub 2950**. Find their stands through the game's switch data (`switch <route|id>`), place the camera
about 8 m above each, pitched -60°, looking along the main track.

- C1. With the tile loaded and the part on: `beds` counts the tile done; the bed meshes around the switch have vertices
  whose tangent length falls in the coded ranges (read a buffer back with `cs`); the game's originals are kept.
- C2. Each test switch's two leg pieces are partners of each other (or of the main's piece), and the side codes of the
  pair face each other (one 0.3-range, one 0.6-range, or the reverse).
- C3. In a screenshot with the part on: between the points and the frog no bed's outer edge line is visible across the
  other bed and the two tie patterns do not cross; past the frog the change from one bed to the other is a dithered
  blend about 0.3 m wide. With the part off the overlap is visible (state both in the report from the images).
- C4. Off restores every mesh's buffers byte for byte (compare with the kept originals); on again redoes the loaded tiles.
- C5. A switch across a tile edge: both tiles get flags after both are loaded.
- C6. Moving the camera along 5 km of track with switches: no error in the log, no stall (the game's thread never waits
  on the background work).
