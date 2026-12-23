# Ice and water walkthrough

[Game design](Home.md) · [Technical documentation](Technical/README.md)

A player melts a pool, opens a waterfall into a cave and drains it to the
sea. Use this sequence to check whether the systems agree. The numbers
are illustrative and assume the proposed 1:1 conversion and pool carryover.

## One pool across two attempts

| Step | What the player sees | Unpaid water | Cumulative paid volume |
| --- | --- | ---: | ---: |
| 1 | The gloves melt 3 L of ice into a closed basin. | 3 L | 0 L |
| 2 | A hole melts through to a cave, producing another 0.5 L. A waterfall feeds the lower pool. | 3.5 L | 0 L |
| 3 | The player cuts a shallow outlet, producing 0.5 L more. Only 1.25 L reaches the sea before flow stops. | 2.75 L | 1.25 L |
| 4 | A new attempt starts with the same cave and channel. | 2.75 L | 1.25 L |
| 5 | The player deepens the channel, melting 0.25 L. All 3 L of remaining water drain. | 0 L | 4.25 L |

The outlet itself produces meltwater. Forgetting this would undercount the
reward even if the original pool drained correctly. The final **4.25 L**
equals the total removed by all four cuts. No money came from the waterfall
inside the cave or from reloading the saved channel.

## If the result looks wrong

| Symptom | First place to check |
| --- | --- |
| The cavity barely changes when the player aims between samples | [Brush radius and grid spacing](Technical/Scale.md) |
| The ice turns blue only briefly, then softens after each cut | [Original layer coordinates](Technical/Ice.md) |
| A bright seam crosses the scoop or a reflection slides as the iceberg rises | [Normals and projection](Technical/Surface.md) |
| The visible outlet stays blocked or a cave earns money before draining | [Open faces and the ocean boundary](Technical/Water.md) |
| The tunnel closes or pays twice on retry | [Changed chunks and the water ledger](Technical/Persistence.md) |

See [the prototype sequence](Technical/Scale.md) for what to measure when
the Unity project exists.
