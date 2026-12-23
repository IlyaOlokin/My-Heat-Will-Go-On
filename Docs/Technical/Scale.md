# Calculations and prototype plan

[Technical index](README.md) · [Ice](Ice.md) · [Surface](Surface.md) · [Water](Water.md)

These are geometry calculations and suggested comparison trials. **No Unity
performance measurements are available.** The full game and browser demo
have different stage sizes.

## Choosing the first grid

Start with **5 cm spacing and a 10 cm radius**. Compare a 5 cm radius on
both 5 cm and 2.5 cm grids before setting the smallest tool. A smaller
radius is desirable only when the resulting groove works for drainage as
well as for lighting.

A 10 cm radius spans four cells across its diameter at 5 cm spacing.
A 5 cm radius spans only two. At 10 cm spacing the furthest point from
the nearest corner is `√3 × h / 2 = 8.66 cm`. A 5 cm sphere centered there
can miss all corners. A normal map cannot recover an absent cut.

### Numerical example with 64 alignments

A fully applied spherical brush centered on a flat surface should remove
a hemisphere of volume `2πR³ / 3`. The table gives the range over the
sampled positions in **millilitres of removed ice volume**. It measures
the [volume estimator](Ice.md), before rendering, strength, exposure
limits or fixed-point rounding.

| Brush radius | Pitch | Ideal | Minimum | Maximum | Mean |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 5 cm | 10 cm | 261.8 | 0.0 | 520.2 | 242.8 |
| 5 cm | 5 cm | 261.8 | 181.4 | 280.2 | 243.2 |
| 5 cm | 2.5 cm | 261.8 | 245.1 | 268.6 | 259.2 |
| 7.5 cm | 5 cm | 883.6 | 765.8 | 909.0 | 866.7 |
| 10 cm | 5 cm | 2,094.4 | 1,960.4 | 2,148.5 | 2,073.7 |
| 10 cm | 2.5 cm | 2,094.4 | 2,071.0 | 2,110.0 | 2,091.0 |

**How to reproduce.** Use centimetres and ice below `y = 0`. Set the
original field to `y` and the final corner field to
`max(y, R − sqrt(x² + y² + z²))`. Offset the grid independently on
each axis by 0, ¼, ½ or ¾ of one pitch. For each of the 4³ alignments,
sum the decrease in solid volume over the bounding cube plus one cell on
all sides. Use the 4 × 4 vertical integration rule on each cell with
negative bottom height. One cubic centimetre is one millilitre.
The range covers these alignments only and is not an error bound on
arbitrary tools or the triangle mesh.

For a 5 cm radius, the worst sampled shortfall drops from about 31% at
5 cm pitch to 6.4% at 2.5 cm pitch. For a 10 cm radius the 5 cm grid
already reaches that 6.4% figure. Compare feel and consistency before
accepting the eightfold increase in cell count.

## What the iceberg costs

For an ice volume `V` in m³ and pitch `h` in metres, the volume-equivalent
cell count is `V / h³`. The table assumes **2 million m³**, **40% exposed**
and one 16-bit value per sample. Figures use decimal GB and exclude air in
the bounding box, boundary samples, water, field metadata, meshes, colliders,
save buffers and the rest of the game.

| Pitch | Whole iceberg | Exposed portion | Whole field | Exposed field |
| ---: | ---: | ---: | ---: | ---: |
| 10 cm | 2 billion | 0.8 billion | 4 GB | 1.6 GB |
| 5 cm | 16 billion | 6.4 billion | 32 GB | 12.8 GB |
| 2.5 cm | 128 billion | 51.2 billion | 256 GB | 102.4 GB |

Skipping deep ice saves roughly 60% of the solid volume in this example.
It still leaves too many cells for a dense field. Keep intact solid interiors
implicit, retain edited chunks in compressed form and load surface detail
and active flow independently of one another.

### Working set examples

| Item | Estimate |
| --- | ---: |
| 32³ owned signed 16-bit samples at 5 cm | 1.6 m per side, 64 KiB |
| 35³ scratch block with corners and gradient halo | 85,750 bytes per active extraction buffer |
| 128 resident chunks with only the signed field | 8 MiB |
| The same 128 chunks at an illustrative 8 bytes per sample total | 32 MiB before meshes and other overhead |
| 10 m cube at 5 cm, signed field only | 8 million cell equivalents, about 16 MB |
| 10 m cube at 2.5 cm, signed field only | 64 million cell equivalents, about 128 MB |
| Axis-aligned planar surface at 5 cm, two triangles per square | About 800 triangles per m² |
| The same surface at 2.5 cm | About 3,200 triangles per m² |

Size water separately. For example, 100,000 active cells with 16 bytes of
payload each need 1.6 MB before indexing, open-face data and temporary flow
buffers. At 20 Hz that many cells mean 2 million cell visits per second
**per full pass**. Count faces and solver passes as well. A large settled
lake should stop consuming this work but still retain its water.

### Cost of a sustained hand tool

At 5 cm pitch a 10 cm radius brush spans four intervals. With a 4h band
on each side, a centered candidate box covers up to 13³ or 2,197 corners
before visibility and distance rejection. One such evaluation at 20 Hz
means 43,940 candidate visits per second. A moving or widening tool adds
samples. Rebuilding eight entire 32³ chunks at a shared corner every tick
would visit 5,242,880 cells per second just for extraction. Keep a dirty
cell box for each affected chunk. Start with whole-chunk mesh replacement
for simplicity, then compare smaller mesh tiles if extraction or collider
cooking dominates.

A flat channel 1 m long, 10 cm wide and 5 cm deep removes roughly 5 L.
At 5 cm pitch that model channel is only two cells wide and one deep.
Compare its discharge when aligned, offset by half a cell and diagonal.
Use the **narrowest reliable outlet** as a gameplay constraint when tuning
glove power. A tiny visual scratch need not act as a channel.

### Large tools

A 5 m radius sphere inside solid ice covers about 523.6 m³, equivalent to
**4.19 million** cells at 5 cm or **33.51 million** at 2.5 cm. Real impacts
usually overlap less ice. A broad strike also creates up to 523,600 litres
under the trial 1:1 conversion.

Reject chunks outside the effect first. Where a tool genuinely removes
an entire block regardless of resistance, use the stored remaining volume
and replace its interior with a cleared record. Recompute the border and
respect samples shared with other cells. Ordinary heating must process
resistance. Spread large work over visible expanding batches. Account for
all produced water, even when full interior geometry was skipped. Hold
pending volume against its source region until it can enter the flow model.

Do not size the solver on melting the entire stage in 600 seconds. Progress
persists. Size it for the largest local attack, the number of active outlets
and the worst accumulated edits near the end of a stage.

## Prototype sequence

| Trial | Look for | Record |
| --- | --- | --- |
| 1. Flat slab and one brush | Round holes and consistent depth across seams | Volume range, smallest reliable radius, time for field edit, extraction and collider cooking |
| 2. Basin above a cave | Partial drainage, waterfall, no leaks or early payout | Active cells, face transfers, time per tick and volume balance |
| 3. Rising test iceberg | Exposed shelves ready before contact, anchored highlights and a stable walking surface | Peak active chunks, emergence delay and collision latency |
| 4. Retry mid-drain | Same tunnel, pool and paid total after loading | Snapshot size, write and restore time, outstanding water |
| 5. Large strike and long play | Bounded backlog and a usable browser demo | Peak memory, frame-time distribution and time to settle |

A proposed starting scene is a 10 m test block. Run the higher resolution
comparison on a smaller patch first. For a 60 fps target the **whole frame**
has 16.67 ms, or 33.33 ms at 30 fps. A 20 Hz water step arrives every
50 ms and must share frame time with movement, drawing and collision.
Measure median and 95th percentile frame times plus the worst visible hitch.
Avoid assuming every frame can absorb a full update.

On PC and in a browser build, record Unity version, device, graphics API,
stage, pitch, tool and active cells. Evaluate the same first-stage interaction
before reducing visual cost. Refer to [Memory in Unity Web](https://docs.unity3d.com/6000.0/Documentation/Manual/webgl-memory.html)
and [Web technical limitations](https://docs.unity3d.com/6000.0/Documentation/Manual/webgl-technical-overview.html)
as baseline references. Recheck against the project's actual version when
chosen. Keep browser support conditional on the agreed quality of play.
