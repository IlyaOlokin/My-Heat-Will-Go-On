# Persistence and stage transitions

[Technical index](README.md) · [Ice](Ice.md) · [Water](Water.md) · [Game design](../Home.md)

**Agreed.** The player keeps every cut between attempts. Each stage has
one authored shape. Completing an iceberg advances the campaign even when
the Titanic later crashes into another one.

## Save a consistent moment

Use the authored stage plus a snapshot of changes. Save complete states
at simulation boundaries. Keep run resets separate from saving and loading
the current run. Loading must never grant a fresh timer or repeat a reward
just because the application was closed.

| Record | Proposed contents |
| --- | --- |
| Identity | Format version, stage ID, authored shape version, pitch, chunk size, field encoding and last complete step |
| Campaign | Cleared stages, active stage, pending next stage or ending, elapsed run time, last granted outcome |
| Ice | Changed corner blocks, explicit cleared regions, incomplete heat progress, detached solids if enabled, collected object IDs |
| Rise | Current root height and target, original and remaining volumes, layer summaries for reconstruction |
| Water | Unpaid cell or pocket volumes, in-flight parcels, pending transfers, flow remainders and totals from the [ledger](Water.md) |
| Progress | Money, fractional income, equipment, upgrades and one-time rewards with stable IDs |

Store edited regions by integer chunk coordinates. Use sparse changed runs
for light edits and a compressed block when it is smaller. One sample has
one owner. Store empty regions explicitly so clearing a whole block cannot
restore the original ice. Never persist duplicate border data, display
meshes, collider meshes or disposable surface effects.

### Commit and restore

1. Finish a complete revision of ice, water and money. Defer half-finished
   edits. Capture immutable changed blocks and the matching totals.
2. Write a new generation of changed blocks. Reuse unchanged block references
   from the previous complete generation. Publish the new manifest only when
   all referenced blocks and the matching ledger are available.
3. Keep the previous complete generation until the new one can be opened.
   On interruption, select the newest complete snapshot. Respect the storage
   backend's actual completion signal, especially in the browser.
4. Load the matching authored shape. Reapply changed blocks before filling
   shared borders. Rebuild the waterline and nearby surfaces, openings and
   colliders. Restore water directly into the reconstructed space without
   generating any new water or payout.
5. Check loaded volumes and the stage outcome. Activate the player only when
   nearby ground and the return route are ready. If versions differ, migrate
   explicitly or keep the old snapshot intact and explain the mismatch.

Changing the grid pitch or the base shape changes the meaning of stored
coordinates. Keep comparison trials in separate saves.

## End of a run

| Situation | Transition |
| --- | --- |
| Current iceberg survives impact | Keep the current stage and cuts. Show the wreck and guide the player to the boat. Start the new timer on the next attempt. |
| Stage 1 or 2 is cleared | Record the clear and pending next stage once. The second collision belongs to the reveal. On restart select the new stage's intact base shape. |
| Stage 3 is cleared | Record completion and play the true ending. Avoid a further retry prompt. |
| Demo reaches its content limit | Keep completion separate from loading a playable second stage. The demo's final presentation is open. |

Use the original stage volume as the clearance denominator. A 1% tolerance
on 2 million m³ would allow **20,000 m³** to remain. At 0.5% the allowance
is **10,000 m³**. Before adopting either, check whether a single dangerous
block could remain in the ship's path. Consider a separate limit for the
largest connected piece if the ending looks implausible.

## Decisions still needed

For a trial, stop new heating at impact, let existing water drain on the
return trip and carry the rest into the next attempt. This preserves a
player's unfinished reservoir. It may also encourage waiting after impact.
Compare freezing flow at impact if that behavior dominates. Neither rule
is approved yet.

Decide separately what happens to water left at a stage clear, which
purchases survive, and when upgrades are granted. A grant must be recorded
in the same complete snapshot as its triggering outcome.
