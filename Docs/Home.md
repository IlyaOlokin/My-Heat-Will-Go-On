# MyHeatWillGoOn

> **Game design document** · Unity · Design phase
>
> **Melt the iceberg before the Titanic hits it.** Start by rubbing the ice
> with gloved hands. Carve a channel to the ocean, watch the meltwater rush
> out and spend the proceeds on a better way to melt the next patch.

[[#Game concept]] · [[#Campaign and demo]] · [[#The first 30 seconds]] · [[#Run structure]] · [[#Ice and water]] · [[#Tools and progression]] · [[#Visual direction]]

[[#First prototype]] · [[#Platforms and performance]] · [Technical documentation](Technical/README.md) · [[#Open questions]] · [[#References]] · [[#Decisions]]

## Game concept

A **first-person 3D incremental game** with a **roguelite** structure. A
time traveler has a short window to save the Titanic. The player can shape
any exposed ice. Each cut changes where the water goes.

Two kinds of progress matter. **Melting ice brings the ship closer to safety.
Getting rid of meltwater earns money.** A player can make a deep pool in the
middle of the iceberg and still have nothing to spend. One well-placed cut
can release the water they have been collecting.

## Campaign and demo

The full game has **three progressively larger icebergs**. Each is a stage
that can take several attempts to clear. The **demo covers the first iceberg**.

| Stage | Scale and pacing | What happens when the player clears it |
| --- | --- | --- |
| 1 · Demo | Smallest. Aim for **60–90 minutes of total play** across attempts. | The Titanic sails through the empty stretch of water. Everyone celebrates. The camera pulls back, a larger iceberg emerges from the fog and the ship hits it. |
| 2 | Larger than the first. Size and playtime are open. | The apparent rescue repeats. A third, even larger iceberg appears and the ship collides with it. |
| 3 · Finale | Roughly the scale of the historical iceberg. Use **about 2 million m³** as a planning estimate. | The Titanic finally passes safely. This is the true ending. |

Each stage starts with a fixed, authored iceberg. **The clock resets between
attempts. The ice stays as the player left it.** A channel, tunnel or missing
section is still there on the next visit. The game never rerolls the shape.
After each reveal, the next attempt starts directly at the newly revealed
iceberg. Cleared stages stay cleared.

The first two volumes will be tuned through playtesting. The final volume
is a technical planning target, with room for balance changes.

## The first 30 seconds

The current opening puts the player aboard a motorboat beside the iceberg.
They step out of a time machine, walk onto the ice and rub the surface with
their gloved hands. The ice slowly recedes and water gathers in the hollow.

### Movement and traction

The player is human and spends most of the run walking on the iceberg.
At first, their feet slide a little when they stop or turn. Better boots
progressively improve traction until the player can stop without sliding.
If they fall in, they can swim freely on the surface of the relatively calm
ocean. They cannot dive. They return to the boat on foot or by swimming.

## Run structure

1. **Race the Titanic.** The current target is **10 minutes until impact**.
2. **Shape the ice.** Decide where to melt and how the water will escape.
3. **Earn and reinvest.** Drain or evaporate meltwater, then return to the
   motorboat to buy upgrades and tools during the same run.
4. **Resolve the attempt.** If too much ice remains when the Titanic arrives,
   the ship hits the current iceberg and sinks. Clearing it advances the
   [[#Campaign and demo|campaign]], even if the ship hits the next iceberg.
5. **Return to the time machine.** After a wreck, go back to the boat.
   The next attempt continues from the [[#Campaign and demo|current stage]]
   with all previous melting preserved.

### After the collision

The player watches the Titanic crash. A message then asks them to return to
the time machine on the motorboat. The player makes the trip themselves.

- **Machine off screen.** An exclamation mark sits at the edge of the screen
  in the direction of the machine.
- **Machine in view.** As the player turns toward it, the same marker moves
  just above the machine and tracks it as the player approaches.

### Clearing an iceberg

The working goal is to melt the **entire iceberg**. Submerged ice counts
toward the total and becomes accessible as the iceberg rises. A passage
through the visible part can still leave ice in the ship's path.

Allowing **0.5% or 1% of the original ice volume** to remain would keep tiny
stray fragments from spoiling a run. Both values are candidates for playtesting.
Detached ice still counts toward the remaining volume.

## Ice and water

### Waterline and rising ice

The main iceberg rises vertically as the player removes exposed ice. Its
horizontal position and orientation stay fixed. It cannot drift, tip or roll.
The player can only work on ice above the ocean surface.

For initial tuning, treat **40% above water** as a target share of the
remaining ice volume. As the upper layers melt, more ice comes within reach.
This proportion is adjustable. The speed and smoothness of the rise are open.

### Freeform melting

The ice gives way where the player aims. Holding a tool in place deepens a
hollow. Sweeping it across the surface cuts a groove. The player can carve
overhangs, full tunnels and caves, including passages beneath an intact roof.
Watching the surface change should be satisfying even with the weakest tool.

Aim for **hand-sized cuts**, with an initial brush radius around **5–10 cm**.
The heated area can grow with distance. For example, a hair dryer can leave
a broad, rounded hollow at the end of its stream. The hollow should read as
a continuous curve with small irregularities that catch the light as the
player moves. The ice should feel unevenly melted even in a low-poly world.

### Ice layers and discoveries

The outer and upper layers are pale, slightly translucent and easy to melt.
Farther inside and lower down, the ice becomes bluer, denser and more
resistant to heat. The same tool makes slower progress there. The change in
color should help the player anticipate when an upgrade will pay off.

Treasures, secrets and Easter eggs can be frozen into the iceberg. Melting
the surrounding ice releases the object. Possible rewards include an
achievement, a bonus or money. The reward for each discovery is open.

### Water flow

Meltwater follows gravity and the shape the player carves. It runs downhill,
falls over ledges, collects in depressions and spills over the lowest rim
when a basin fills. A cut through the floor of a pool can feed a waterfall
into a cave. If that cave has no lower outlet, an underground lake forms.

These features arise from the player's cuts and the available water.
An underground lake needs a source of water, such as melting ice inside
the cave or runoff from above. Its location and size follow from the terrain.

### Meltwater and money

**Ice becomes water before it earns money.** Meltwater stays in the space
the player carved until it can flow away or the player removes it.

| What happens | Effect on run money |
| --- | --- |
| Ice melts into a closed basin | No income. The pool grows. |
| Water flows into another hollow or cave | No income. The water is still on the iceberg. |
| Water reaches the ocean through a channel, tunnel or spill over an edge | Pay for the meltwater that reaches the ocean. |
| A tool evaporates pooled meltwater | Pay for the water removed by evaporation. |

**Proposed payout rule for the prototype.** If a channel drains only the top
of a pool, the water below the outlet stays behind. Cutting the channel deeper
releases more. Each portion of meltwater can earn money once. Ocean water
entering a cut cannot generate income. Rates and additional ways to remove
water are open.

### Detached pieces

The following behaviors are **provisional**. Their cost and effect on play
will determine how much of this simulation to keep.

| Situation | Intended response |
| --- | --- |
| A cut leaves a chunk unsupported above other ice | The chunk falls and merges with the ice below. A smooth join is desirable. A direct geometry merge on contact is the simpler starting point. |
| The player is caught where the ice lands | Push the player clear with an impulse so they do not get trapped inside the merged ice. |
| A chunk falls separately into the ocean | It floats, then a current carries it back toward the iceberg's fixed position. |

## Tools and progression

### During a run

The current starting tool is a pair of gloves. The **upgrade terminal is on
the motorboat**. The player must return to it to improve the gloves, unlock
tools or buy better boots. Purchases take effect during the current run.
**The countdown continues while the shop is open.**

| Candidate | What the player does |
| --- | --- |
| Hair dryer or flamethrower | Aim a stream of heat at the ice. |
| Microwave | Set it directly on the iceberg and let it try to melt the ice underneath. |
| Energy sword | Cut through the ice with a glowing blade. |
| Spellbook | Cast fireballs at the iceberg. |
| Orbital strike or dragon flyover | Call down an attack from above. |

These are ideas for the range and tone of the tools. The unlock order and
exact effects are open. Automation is undecided. The prototype does not
depend on drones or an autonomous tool system.

### Between runs

Each attempt contributes to the same cumulative goal. Measure the remaining
ice against the **original stage volume**, even after several trips through
time. Lasting upgrades are also planned. The reward formula and carryover
rules for equipment, boots, money and pooled water are open.

## Visual direction

Use **low-poly 3D** with a playful, absurd tone. A person stepping out of a
time machine to save the Titanic by rubbing ice with their gloves sets the
tone. A microwave sitting on a vast iceberg should be funny at a glance.
Leave room for visual jokes, references and Easter eggs.

The detailed art style is open. The player should be able to see the shape of
a cut, the edge of a pool and the direction water is flowing at first-person
distance.

## First prototype

**Required interaction** · Freeform melting, water that collects and flows
through player-made cuts, and payment when meltwater is removed must work
together in the prototype.

### Proposed first playtest

1. Start on foot near the edge of the iceberg with the gloves. Melt a small
   basin. Water should collect visibly while the money counter stays still.
2. Cut a shallow channel from the basin to the sea. Watch the water run out
   and income begin as it reaches the ocean.
3. Check that the flow stops at the outlet height. Deepen the channel and
   collect the rest of the payout. An empty channel should earn nothing.
4. Return to the boat, buy a glove upgrade at the terminal and repeat the
   cut. Check whether the improvement is obvious from the ice and water alone.

**Additional water test.** Carve a cave beneath a basin, then open a hole
in the basin floor. Look for a waterfall, a pool filling below and zero
income until the water reaches the sea or evaporates.

**Proposed persistence check.** End an attempt with a partly carved tunnel.
Return to the boat using the marker. Start the next attempt and continue
digging from the same tunnel face. Check that the volume counter agrees
with the shape and that the player can still walk through the opening.

Observe whether players enjoy shaping the ice, understand why the first
pool earned nothing and can predict where to cut next. We still need to
decide how much of a full run to include and whether to prototype evaporation
and detached chunks in this first pass.

## Platforms and performance

**PC via Steam is the primary target.** Aim to run at least the demo in a
browser, with the same core mechanics as the standalone version. Consider
both targets during prototyping. If browser constraints prevent an acceptable
level of quality, the browser release can be dropped.

- Use a chunked voxel field and Marching Cubes for the ice. Keep untouched
  regions compact and load detail around changes. Skip deep underwater
  rendering and simulation while preserving the data needed as ice rises.
- Aim for the most convincing water behavior the CPU and GPU can sustain.
  Tune simulation detail against performance while keeping player-made
  channels, waterfalls, overflow and cave pools predictable.
- Use a volumetric grid for water. Compare costs on the intended platforms
  before committing to CPU or GPU acceleration.

See [technical documentation](Technical/README.md) for implementation choices
and [the ice and water walkthrough](IceAndWater.md) for a complete example.

## Open questions

| Priority question | Why it matters |
| --- | --- |
| What makes it worth moving inland instead of melting along the shoreline? | At the edge, water may drain straight into the sea without any planning. |
| How does the player get back onto a steep or undercut ice face after swimming? | The player can melt away their own route back. |
| How quickly should the iceberg rise, and how should the boat stay accessible? | A changing shoreline can disrupt drainage and the route back to the terminal. |
| Can water flood a tunnel from the ocean, and can players enter a flooded passage? | This affects movement, drainage and how we distinguish meltwater from seawater. |
| Which tools can evaporate water, and how does the payout compare with drainage? | Easy evaporation could remove the incentive to plan channels. |
| Can players keep melting ice after impact? What happens to water already in motion? | The return trip could otherwise give unlimited extra working time. |
| Do pools carry over to the next attempt? | Stored water has potential value. The reset must not pay twice or silently discard that value. |
| What determines the reward after a failed run? | Melted volume and water removed reward different decisions. |
| Which upgrades and funds survive a retry or a stage change? | The starting tools and lasting upgrades determine how much harder the next stage needs to be. |
| How much automation, if any, belongs in the game? | The answer affects how much ice the player personally shapes late in the campaign. |
| Does the demo end on the second iceberg reveal? | The first stage can lead into the full campaign without making the second iceberg playable in the demo. |

**Working title** · The folder is named `MyHeatWillGoOn`. The spoken title was
transcribed as “My hit will go on.” The display title remains open. This does
not block design work.

## References

[No Asteroids](https://store.steampowered.com/app/5527800/No_Asteroids/)
is the gameplay reference for first-person excavation under an approaching
deadline. Here the player also shapes the drainage routes that fund upgrades.

## Decisions

| Decision | What it means for the project |
| --- | --- |
| Use Unity | Prefer built-in tools and keep the project easy to inspect and edit in the Unity Editor. |
| Document the design first | Agree on the first playable sequence and its scope before implementation begins. |
| Start with a prototype | Use playtest observations to guide subsequent iterations and update the design as decisions change. |
