# 05 Switches: Points and Guard Rails

**Graphics > Claude > Switches: Points and Guard Rails.** Setting `blades`, on by default. Command
`blades [on|off]`. Beyond the game: Run8's switch points are full rails with a square end, and its guard and wing rails
are straight with square ends.

- Each **point** (moving rail) is planed, over the point's length from its toe, to a thin tip against its stock rail,
  and its head eased down at the toe.
- Each **guard rail** has both ends bent away from its stock rail; each frog's **wing rails** have their far end bent the
  same way; the frog's **wedge** is widened at its wide end to stay under them.

## The game's meshes

- The rails are swept rings of **12 vertices** (the rail profile). A run of rings ends with **two caps of 12 vertices**;
  cap vertices are the only ones with uv exactly (0, 0). The profile's vertex with u = 15/32 = 0.46875 is a top point of
  the head (on the field side for the stock rail profile). Vertices 4 to 7 of a ring are the head's top.
- Triangles between ring r-1 and ring r, for k = 0..10, with `p0 = (r-1) × 12 + k`, `p1 = r × 12 + k`: `(p0+1, p0, p1)`,
  `(p1, p1+1, p0+1)` (the game's winding).
- **Moving rails**: per switch, an object in its tile's track group's list of moving-rail objects, with its own vertex
  and index buffers and its throw angle (a float). It holds both legs' moving rails, each as its rings then its two caps,
  in a frame whose origin is the pivot.
- **Fixed rails**: each tile's track group has one rail vertex buffer and one index buffer holding all its rails as
  runs of rings and caps, in the tile's frame. Past a switch's heels, the game lays in order: the lead at the stock rail's
  place (no caps), the wing piece at 0.61 m (capped), the guard rail at 0.61 m (capped). A guard rail is therefore a
  capped run that follows another run's caps; its length (the whole piece) is 6, 5.9, 4 or 3 m by the switch's size.
- **Frog wedge**: 12 vertices with u = 0.7912234 or 0.8131649 at its two sides, v = 0 at its narrow end (the frog's entry),
  v = 0.25 at its wide end.

## Points

Constants: tip 0.003 m, head drop 0.006 m, ring step 0.25 m, `E = 0.034923`, `A = 0.069846`, foot row v = 0.594.
Point length by the switch's throw angle (abs), the nearest of: 0.0021 → 11.89 m, 0.0029 → 7.92 m, 0.0042 → 5.03 m,
0.0056 → 5.03 m.

For each moving-rail object (once; skip if it has no buffers):

1. Split its vertices into blocks: rings until a vertex with uv (0, 0), then 24 cap vertices. A block with fewer than two
   rings, or a ring 0 whose vertex 5 or 6 does not have u = 0.46875 (±0.001): leave the object as the game's.
2. Per block: the **toe** is the end ring whose centre (mean of its 12) is farther from the origin in xz. Work from the toe.
3. Add rings every 0.25 m of distance along the ring centres, only within the point's length (positions interpolated
   linearly between the two neighbor rings, v interpolated, u and normal from the later ring).
4. For every ring: vertices with u >= 0.8 (the foot and web) get v = 0.594 (a plain row of the rail texture: no clips).
   For rings with distance d < length from the toe:
   - `c` = the ring's centre; `along` = horizontal direction from the previous ring's centre to the next's;
     `side = normalize(up × along)`.
   - The stock rail's side `sg`: if the object has another block (the other moving rail), `-sign(dot(nearest other
     ring centre - c, side))` (away from the other moving rail: both lie between the stock rails); else
     `sign(dot(ring[outer] - c, side))` with outer = 6 if ring vertex 5 has u = 0.46875, else 5. 0 counts as 1.
   - `t = d / length`; `plane = -E + tip + (A + E - tip) × t`; `drop = -0.006 × (1 - t)`.
   - Each vertex: `o = dot(p - c, side) × sg`; if o > plane, move it by `-side × sg × (o - plane)` onto the plane.
     Vertices 4 to 7 move down by drop.
5. Rebuild: the rings' triangles as above; normals = the normalized sum of the face normals at each vertex, turned to agree
   with the game's normal there (dot < 0: flipped), the game's normal where the sum is zero; tangent = the direction between
   the neighbor ring centres; binormal = `normalize(normal × tangent)`. The two caps: the game's 24 cap vertices with their
   own normals and uv, each moved to the positions of the end ring it was nearest to; their triangles from the game's
   index list, renumbered.
6. New vertex and index buffers in place of the object's; keep the game's to put back.

## Guard rails, wing rails, wedges

Constants: flare length 0.6 m, offset 0.04 m, ring step 0.1 m.

For each track group's rail buffers (once):

1. Ring mids: the centre of every ring; cap rings marked. Skip buffers whose vertex count is not a multiple of 12.
2. **Guard rails**: a ring r-1 followed by a cap pair (r, r+1). Walk back from r-1 while the ring before is not a cap and
   the distance between consecutive mids is >= 0.5 m, summing the length. It is a guard rail when the ring before its
   first ring is a cap (it follows another run's caps) and its length is within 0.05 m of 6, 5.9, 4 or 3.
3. **Frogs**: the wedge vertices (u within 1e-4 of 0.7912234 or 0.8131649) with v = 0 and with v = 0.25, each clustered
   (within 1 m). A narrow cluster of exactly 6 with a wide cluster of exactly 6 within 6 m: a frog; its entry = the narrow
   cluster's centre.
4. **Wing rails**: capped runs as in 2 that do **not** follow another's caps, with at least 2 rings, one end ring's mid
   within 0.35 m of a frog's entry. They flare at their far end only (the entry end joins the incoming rail).
5. Each guard / wing run: its rings with rings added every 0.1 m within 0.6 m of each end (interpolated as in Points).
   `along` = horizontal direction from its first ring mid to its last; `side = normalize(up × along)`. The stock rail's side:
   on the middle ring, the vertex whose u is nearest 0.46875; `sg = -sign(dot(that vertex - ring centre, side))` (0 counts as 1).
   For each ring at distance d from the end that flares (guard rail: the nearer end; wing rail: the far end, away from the
   entry) with d < 0.6: `f = 1 - d / 0.6`, move all 12 vertices by `side × sg × 0.04 × f²`.
6. Each frog's wide end: the 6 vertices on the 0.7912234 side move 0.04 m along `-axis` and those on the 0.8131649 side
   along `+axis`, axis = horizontal direction from the first side's centre to the second's.
7. Rebuild: drop every triangle that uses a vertex of a changed run (its rings and its two caps); append the new rings
   (normals from faces, turned as the game's original ring normal; tangent = along; binormal = `normalize(normal × along)`)
   and the two caps (the game's cap normals, uv (0, 0), at the new end rings' positions; triangles from the game's index
   list renumbered). New vertex and index buffers; keep the game's.

## Ticks

At most 16 operations a tick (a track group's guard rails, or one moving-rail object). **Off**: every kept buffer put
back, all state cleared: `ok <n> moving rails and <n> rail buffers put back`. **No session**: state cleared.
Reply of `blades`: `ok on|off moving rails done <n> kept <n>, guard rails <n> in <n> rail buffers`.

## Acceptance

- D1. After loading a yard: `blades` reports moving rails done > 0 and guard rails > 0.
- D2. Read back a replaced moving rail (with `cs`): at the toe ring the rail's extent toward the stock rail side ends at
  -E + 0.003 m from the ring centre; at the point's length from the toe the profile equals the game's; the head vertices
  at the toe are 6 mm lower than the game's.
- D3. A guard rail: its end rings are 4 cm further from the stock rail than the game's, its middle rings unchanged, the
  offset quadratic over the last 0.6 m.
- D4. A frog's wing rails flare at their far end only; the entry end matches the game's.
- D5. In a screenshot 1 m above a switch's points, looking along them: the point tapers to a thin edge against the stock
  rail; with the part off it ends square (describe both in the report).
- D6. Off restores every buffer; on again rebuilds them. No error in the log over 5 km of track.
