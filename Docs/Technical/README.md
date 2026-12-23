# Technical documentation

[Game design](../Home.md) · [Walkthrough](../IceAndWater.md)

> **Design stage.** The Unity project is set up. These notes describe the
> planned prototype. Frame rate, memory budget and hardware requirements
> remain open.

## Editor setup

Unity CLI 1.0.1 connected to Unity 6000.0.37f1 through Unity Pipeline 1.2.0.
The Editor reported `ready` with no Console errors or warnings. Run
`unity status --project-path "."` from the project root to check the connection.

Unity Version Control 2.6.0 compiled with this Editor revision. Version 2.15.0
called an unavailable overload of `DoDisplayEditorMenu`, which stopped
compilation and prevented Pipeline from starting.

## Decisions and boundaries

| Agreed direction | Implementation choice still open |
| --- | --- |
| Chunked voxels with a Marching Cubes surface | Sample spacing, chunk dimensions and mesh update budget |
| Keep untouched ice compact and skip work deep underwater | Streaming distance, representation of the original shape and distant rendering |
| Preserve the actual cuts across attempts | Save encoding, water carryover and post-impact rules |
| Hand-sized 5–10 cm heat radius, rounded hollows and uneven highlights | Heat curve, smallest reliable opening and material settings |
| Volumetric grid water with paid discharge or evaporation | Flow model, detail, sea ingress and CPU or GPU cost |

The rest of this section describes a **proposed baseline**. Values labelled
as examples or starting points are adjustable. Calculations estimate scale.
Record measurements with the build, platform and scenario that produced them.

## Where to work

| Task | Read first |
| --- | --- |
| Set up the fixed iceberg, edit it and expose new ice | [Ice data and tools](Ice.md) |
| Build smooth cavities, moving highlights and walkable surfaces | [Surface and collision](Surface.md) |
| Route water, fill caves and issue money once | [Water and payment](Water.md) |
| Save a run, restore it and advance a stage | [Persistence](Persistence.md) |
| Choose resolution, plan memory or evaluate a build | [Calculations and prototype plan](Scale.md) |

## One change from tool to reward

```mermaid
flowchart TD
    A["Tool contact and heat"] --> B["Edit local ice samples"]
    B --> C["Measure the change in solid volume"]
    B --> D["Build the surface and nearby colliders"]
    C --> E["Update water capacity and openings"]
    C --> F["Update the target waterline"]
    E --> G["Move unpaid meltwater"]
    F --> G
    G --> H["Discharge or evaporation"]
    H --> I["Credit the player once"]
```

**One committed state per simulation step.** Collect contacts, apply them to
a working copy and derive the changed cells, water sources and openings from
the same revision. Prepare collision and visible geometry together near the
player. Publish complete regions at a physics boundary. Run flow against
published geometry and finish transfers before a save. If work runs late,
keep the last complete state and defer the next batch. Reject obsolete mesh
results by revision, including results from a previous stage.

## Unity authoring

Use a scene with a fixed ocean plane, a vertically moving iceberg root, a
boat and the player. Keep chunk positions local to the root. Use the Inspector
for stage shape, ice layers, tool radius and power, flow settings and material
controls. Reuse shared profiles as ScriptableObjects. Runtime state belongs to
the active run and save file. Editing a shared profile must never be how a
run records damage.

Start with CPU data for geometry, flow and money. Use Unity meshes, physics
components and a shared shader for presentation. Keep the CPU path usable
without background threads or GPU readback for the first browser comparison.
Revisit work placement only after measuring the slowest step.

## Keeping these notes useful

When implementation starts, add actual scene, script and asset paths to the
page that owns each system. Record the chosen parameters beside the results
that justify them. When a rule changes, update [Home](../Home.md) and its
dependent technical pages. Flag changes to saved data for migration review.
