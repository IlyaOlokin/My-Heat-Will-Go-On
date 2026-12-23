# Water and payment

[Technical index](README.md) · [Ice data](Ice.md) · [Persistence](Persistence.md) · [Walkthrough](../IceAndWater.md)

**Agreed.** Use a volumetric grid. Meltwater can fill a depression, cross a
ledge, fall through a tunnel and collect in a cave. Income comes from water
reaching the ocean or being evaporated. The following local flow model is
a prototype proposal. It approximates gravity and leveling. It does not
attempt a complete simulation of turbulence, buoyant forces or pressure.

## Capacity and connectivity

Start at the same pitch as the editable ice, allocating water storage only
near active or stored water. A 5 cm cube has **125 mL** of capacity when
completely open. A 2.5 cm cube holds **15.625 mL**. A partially carved cell
has less room.

- Subtract the [measured solid volume](Ice.md) from cell volume to get
  capacity. Use the same 16 vertical intervals to estimate how much water
  fits below any height. Invert this monotone relation to estimate the local
  water level. Cache geometry until the field changes.
- Use the surface extraction's face contours. Record open area, lowest
  passable height (sill) and which neighboring void each opening connects to.
  Assign each shared face one owner, including at a chunk seam. Diagonal
  corner contact alone cannot carry flow.
- If a cell contains two disconnected pockets, use separate water records.
  Assign the sampled free intervals to the corresponding pocket. A single
  fill value could otherwise move water through a wall. If an opening has
  no measurable capacity at this resolution, flag it for inspection before
  treating it as a usable channel.
- When a cut connects pockets, combine their previous water exactly once.
  When geometry moves into water, redistribute the displaced amount into
  connected space or hold it in a pending record. Never discard liquid
  by clamping it to a smaller capacity.

## Creating meltwater

For the first trial use a **1:1 volume conversion**. This tuning choice lets
a freshly carved cavity hold the water produced by the cut. The 40% exposure
rule controls iceberg rise separately. Neither value sets the other.

Use integer microlitres and 64-bit totals. One m³ is 1,000,000,000 µL.
A fully open 5 cm cell holds 125,000 µL. Calculate the change in quantized
solid volume once per committed cell. Add that much unpaid water to the
newly opened space. If the water needs time to fall there, count it as in
transit. Rebuilding an unchanged chunk creates zero water.

## One fixed step

Start at **20 Hz** and compare other rates after profiling. Within each
pass, read a snapshot and apply accepted transfers together.

1. **Refresh geometry.** Consume committed changes. Wake the affected
   pockets, their neighbors, any fall paths and the moving waterline.
2. **Downward pass.** Transfer through open bottoms first. A blocked floor
   retains water. For a clear vertical drop, use the falling-water rule below.
3. **Sideways pass.** Read the updated snapshot. Find the free-surface
   elevation of each connected vertical column, stopping at solid roofs.
   Use the difference in levels above the shared sill to propose flow.
4. **Settle and pay.** Resolve approved sea exits and evaporation, then
   commit the ledger. Put quiet pools to sleep after several stable ticks.
   Preserve their levels and unpaid volume. A new cut anywhere along the
   pool boundary must wake the relevant connected columns.

### Bounded transfers

For a higher donor column with level `Ha`, lower receiver `Hb`, sill `S`
and gravity `g`, a first sideways flux estimate is

```text
head     = max(0, Ha − max(Hb, S))
proposal = k × wettedOpenArea × sqrt(2 × g × head) × dt
```

Use metres, seconds and m³ here. Convert once to ledger units. The adjustable
coefficient `k` controls damping. Limit each proposal to the amount that
could leave above the sill and to the amount needed to level the two columns.
For a low opening in a deep pool, draw from the connected column and refill
bottom-up. A full bottom cell can supply an outlet even when its local fill
is unchanged.

Compute every shared transfer once. First scale competing proposals by the
donor's available volume, then by the receiver's remaining capacity. Apply
constraints across outlets at different heights, reserving only water above
each sill. A column sending to several neighbors must not overshoot their
equilibrium. Dampen or substep if the levels oscillate. Round accepted
amounts down, retain fractional flux for slow flows and subtract and add
the same integer amount. Rejected water stays at its source. A closed
outlet invalidates any queued proposal.

Repack from the bottom only within vertically connected resting segments.
Do not fill across a roof or instantly teleport through a dry shaft. Verify
a U-shaped tunnel separately. Sustained pressure through fully flooded
bends may need a later pressure step.

### Falling water

At 5 cm and 20 Hz, one cell per tick caps a waterfall at **1 m/s**.
For a clear shaft, track a parcel with volume, position and downward speed.
Advance by `v × dt + g × dt² / 2` and update speed by `g × dt`. Check all
crossed openings for obstructions. Deposit at the first pool, ledge or sea
exit. If the landing region is still loading, keep the parcel pending.
A 2 m fall from rest takes about **0.64 s** at 9.81 m/s². Use that as a
visual reference when testing.

Render pool surfaces from levels. Use flow direction and rate to drive
stream ribbons, foam and particles. Visual effects never own liquid volume.

## Ocean boundary and income

Treat the open ocean as a sink. Mark exterior connections starting from
known open sea faces and crossing submerged openings. A sealed cave below
sea level is still a cave. Height alone cannot trigger payment. Restrict
the first trial to known outlets and a narrow waterline band. For more
complex stages, retain connectivity summaries for dormant submerged regions.
If connectivity is unknown, defer discharge until resolved.

| Event | Unpaid meltwater | Income |
| --- | --- | --- |
| Transfer to a cell or falling parcel | Unchanged in total | None |
| Confirmed discharge into open sea | Reduce by accepted amount | Credit that amount once |
| Evaporation of unpaid liquid | Reduce by amount actually removed | Credit once at the configured rate |
| Ocean water entering a passage, if enabled | Zero new payable water | None |
| New waterline, load, mesh rebuild or moving a solid chunk | No automatic consumption | None |

Use a separate nonpayable quantity if seawater ingress is enabled. Preserve
fractional currency until it reaches a spendable unit. If income and spending
rates change during a run, keep cumulative paid **volume** separate from
the wallet balance. Money from discoveries belongs to its own transaction.

### Accounting invariant

```text
total generated = stored in pools and cells + in transit or pending
                + discharged to sea + evaporated + explicitly retired
```

Count each unit in exactly one category. Retired water is zero unless a
stage transition or reset policy explicitly removes unpaid water. Never use
this category to hide a simulation discrepancy. Validate at the end of a
step and after loading a snapshot.
