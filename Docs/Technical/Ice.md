# Ice data and tools

[Technical index](README.md) · [Surface](Surface.md) · [Water](Water.md) · [Scale](Scale.md)

**Agreed.** Each stage has a fixed shape. Melted regions persist. The
editable representation uses voxels grouped into chunks. Marching Cubes
turns the field into a surface. The layout below is a starting design.

## Coordinates and storage

Use metres, a vertical Y axis and an unscaled iceberg root. Transform tools
and the sea level into this local space. Store all edits, embedded items and
layer boundaries here. Ice rising past the player must retain its strength,
color and previous cuts.

- Start with a **5 cm** grid pitch `h` and **32³ cells** per chunk. Compare
  **2.5 cm** in a separate small scene configuration before locking a stage.
  Keep a single authoritative pitch throughout each trial and saved stage.
- At each lattice corner store a continuous signed value `φ`. Negative values
  are ice, positive values are open space. The surface is at zero. Use
  signed 16-bit samples with a fixed scale, e.g. 0.1 mm per unit, clamped
  to a narrow band such as ±4h. Treat exact zero consistently as outside.
  The field need only approximate distance near the surface.
- Index corners by global integer coordinates within the iceberg. Use floor
  division, including at negative positions. Each chunk owns the 32³ samples
  starting at its minimum corner. Read the positive boundary from neighbors.
  Use the same rule for cell ownership by minimum corner.
- Store material resistance separately from shape. Derive pale outer ice and
  tough blue inner ice from the **original** surface distance and depth, baked
  before play. Otherwise a fresh cut would always expose soft exterior ice.
  Resolve color and resistance from the same material profile.

### Chunk lifecycle

| State | Long-lived data | Runtime work |
| --- | --- | --- |
| Untouched interior | Uniform solid tag, layer data and volume summary | No surface mesh |
| Untouched boundary | Reference to a baked part of the authored shape | Load samples and build surface only when needed |
| Edited | Changed sample runs or a compressed block, plus summary | Expand on demand, cache while active |
| Fully cleared | Explicit empty record | Keep any neighboring surface data or water still needed |

Bake the starting shape once from a closed authored mesh. Store the original
stage volume and volume by horizontal layer using the same estimator as live
edits. Region tags may collapse only when the owned samples can be reproduced
without changing neighboring cells. A chunk with no remaining solid cells
can still own corner samples needed to reconstruct a nearby surface.

### Keeping a large stage resident

Give each stage a compact directory of regions with bounds, state, volume
summary and references to its baked or saved blocks. Keep large uniform
regions as runs or parent blocks. Expand only their edited parts. Use a
small pool of active Unity objects for visible surfaces and nearby physics.
An interior data chunk needs no GameObject.

Keep three independent reasons to retain detail. The player or a tool can
reach it, a water transfer depends on it, or the rising surface is about to
expose it. A distant waterfall can keep flowing even after its detailed mesh
is culled. Cache settled water and dirty edits before evicting their data.
Load neighbors before processing a boundary stroke. Never treat missing data
as an empty hole.

## Tool contact

The player controls **radius, exposure and location** through their tool.
A radius is distinct from the distance between grid samples.

1. Find the first accessible surface along the aim ray in the current revision.
   Gloves require reach. A dryer can widen with distance `d` using
   `R = clamp(R₀ + d × tan(halfAngle), R₀, Rmax)`. At 5 cm initial radius
   and a 5° half angle, a target 1 m away receives a radius of about 13.7 cm
   before clamping. The attack ends at the first contact.
2. Center a spherical brush at the contact. Restrict its support to the
   exposed surface facing the tool. For a wide stream, sample several rays
   across the footprint and limit heating to their first visible layers.
   Reject covered surfaces across air gaps. Re-evaluate visibility when a
   wall breaks. A sphere cast alone is only a way to find candidates.
3. Sweep between successive contacts on the same visible surface. Use a
   capsule for equal radii or sample varying radii at intervals up to
   `min(h, R/2)`. Break the stroke across a miss, an occluder or a jump to
   another surface. Split the tick's exposure among samples so faster input
   sampling cannot multiply the tool's power.
4. Work on a fixed clock. Combine overlapping edits per cell before measuring
   the change. Track any exposure below one storage unit in a residual so
   slow tools keep working on resistant ice.

### From heat to a rounded cut

A fully applied spherical cut centered at `c` has the target field

```text
brush(p)  = R − length(p − c)
target(p) = max(old(p), brush(p))
```

The sign convention makes subtraction monotone. Repeating an identical
completed brush removes no more ice. Reacquire the receding contact each
step so a held tool can dig deeper.

For the first continuous tool, treat heat as **surface recession per second**
on reference ice. Limit movement toward this target at each sample. Example
for a visible sample inside the edit band, before fixed-point rounding.

```text
step   = referenceSpeed × exposureSeconds × falloff / resistance
new(p) = min(target(p), old(p) + step)
```

Use positive resistance and nonnegative falloff. Try a smooth radial weight
`1 − smoothstep(0.35R, R, lateralDistance)` across the stream. Extend the
surface displacement into nearby samples along the local surface normal.
This keeps a continuous gradient while the contact moves. A tool moving 2 cm/s on
white ice at 20 ticks/s advances at most 1 mm per tick. Resistance 4 reduces
that to 0.25 mm. This controls the field increment. Actual surface speed also
depends on its gradient. Check the profile under continuous use. If the
bottom looks flat, advance a spherical cap into the surface over time and
compare its profile with this rate-limited brush. For the cap trial, keep
the initial contact `q` and outward normal `n` fixed for one stroke segment.
Advance the sphere center from `q + R × n` to `q` as accumulated penetration
goes from 0 to R. Start the next segment on the newly exposed face.

Read the full brush support plus the signed band so the rim has valid samples.
Clamp the target to the storage band. Limit each pass to the visible surface
and its connected thickness. Avoid instant changes to hidden layers. Apply
submerged protection against the current local waterline. For the first
trial, clip the brush to the exposed half-space by replacing its value
with `min(brush(p), p.y − localSeaY)` before taking the maximum. This limits
the continuous cut to exposed ice. Check the sampled result on slanted
shorelines, where interpolation can shift the apparent boundary by part
of a cell. Keep a narrow band of valid data below sea level for these edits.

## Measure once per edit

List every cell touching a changed corner, including neighbor chunks. Deduplicate
by cell coordinate. Use one estimate of solid volume for progress, water
capacity and meltwater creation. Evaluate the before and after **stored**
samples, so serialization cannot change the measured amount.

- Eight negative corners give a full cell. Eight nonnegative corners give
  an empty cell. Only mixed cells need integration.
- For a mixed cell use 4 × 4 vertical lines at subcell centers in X and Z.
  Bilinearly interpolate the bottom and top values `b` and `t` at each line.
  The field along the line is linear. Both negative gives solid fraction 1,
  both nonnegative gives 0. For a sign change compute `q = b / (b − t)`.
  Use `q` if the bottom is solid, otherwise `1 − q`.
- Multiply the mean solid fraction by `h³`. Quantize the resulting absolute
  volume once, then subtract the two integer values. Increasing the field
  cannot increase this estimator's solid volume. A negative lost volume
  during pure melting indicates a bug.
- Pass each positive difference to [water](Water.md) in the same commit.
  Cache new per-layer totals locally. Moving, splitting or merging a chunk
  of solid ice never counts as melting.

This is an approximation to the curved field. The mesh triangles can differ
slightly. Use [the volume comparison](Scale.md) and a thin-wall check before
increasing detail.

## Rising without rebuilding the iceberg

Keep a sum of solid volume for each horizontal cell layer. After an edit,
subtract only the local losses. Find the local sea height below which **60%**
of the remaining main body lies by accumulating these sums from the bottom.
Interpolate within the crossing layer. Give empty layers a stable tie rule
such as the closest valid height to the preceding waterline.

With 1,000 m³ initially and 100 m³ melted above sea level, the new submerged
target is 540 m³. About 60 m³ of previously submerged ice comes into view.
The rise in metres depends on the cross-section. Smooth the root motion
toward that target. Update the ocean boundary from the actual transform,
including during the transition.

Keep deep submerged chunks as data only. Prefetch the next band before it
emerges. For a vertical speed limit `v` and worst observed preparation time
`T`, begin with a guard distance of at least `v × T` plus one chunk. Pause
the rise at the ready boundary if preparation falls behind. Avoid exposing
a missing floor. Keep the player and resting pools attached to the moving
surface. The boat and ocean stay in world space.

## Detached ice is a later extension

A missing connection to a neighboring chunk may be a loading boundary.
Before detaching anything, verify loss of connection to the main body using
solid connections across chunk faces and summaries for unloaded neighbors.
Keep separated pieces in the stage total. Register any split or merge as a
transfer of existing ice. Preserve displaced water and resolve player overlap
before publishing the joined surface. The first carving trial can leave
unsupported pieces stationary while this behavior is evaluated separately.
