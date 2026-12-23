# MyHeatWillGoOn agent guide

## Working with the owner

- Discuss the project in Russian and keep project documentation in English.
  The owner can dictate ideas in any order. Organize them yourself and preserve
  their meaning, terminology, numbers, units and exceptions.
- Start with [the game design document](Docs/Home.md). The current phase is
  design. Develop the concept and resolve contradictions before building the
  first playable prototype. Wait for the owner's go-ahead to start development.
  A request to document, review or propose something only covers that work.
- Take care of routine decisions and execution. When implementing a feature,
  handle the relevant scripts, assets, Inspector setup, references, verification
  and documentation. Leave the owner as little manual work as possible.
- Keep the project easy to inspect and change by hand. Use descriptive names,
  predictable folders, clear scene hierarchies and editable Inspector values.
  Explain where to find the result and which settings the owner can adjust.
- Work in small, coherent iterations. Preserve the owner's edits and unrelated
  systems. Report the outcome, meaningful assumptions and verification limits.

## Design and documentation

- Use `Docs/` as the Obsidian vault. Keep the current design in `Home.md`.
  Edit the relevant sections in place, merge repeated ideas and remove obsolete
  wording. Keep the document readable without the chat history.
- For implementation work, start at [Technical documentation](Docs/Technical/README.md)
  and read the matching notes. Keep the design and technical notes in sync.
  Distinguish approved choices, proposed parameters, calculations and measured
  results. Update the relevant page when a mechanism or its data format changes.
- Treat direct decisions as settled. Keep tentative ideas and agent proposals
  separate from agreed rules. If a new idea contradicts an earlier decision,
  record both interpretations and what depends on the choice. Ask focused
  questions when the difference matters. Apply clear corrections directly.
- Resolve questions by updating all affected sections and removing the open
  item. Record the reasoning behind significant decisions when known. Keep
  prototype scope, deferred ideas and implemented behavior distinct.
- As the project grows, split long topics into linked notes only when useful.
  Keep stable paths, relative Markdown links and navigation from `Home.md`.
  Add a map of source entry points and a backlog when there is content for them.
  Keep each rule in one place and link to it from related notes.
- Read relevant system notes and authoring guides before changing an area.
  Check behavior against source when it matters. Follow the owner's design and
  balance rules. Treat old observations and existing assets as references.
  Inspection and documentation alone do not authorize balance changes.
- Update affected notes when behavior, responsibilities, saves or verification
  change. Record relevant findings and follow-ups. Recheck recorded risks before
  calling them bugs and update their status after investigation. Distinguish
  source inspection, historical checks and checks performed in the current task.

## Scope and verification

- Inspect the relevant document, code or asset and its nearest analogue first.
  For Unity source start in `Assets/`, then check `Packages/manifest.json` and
  `Packages/` for dependencies. Use `Library/PackageCache/` as read-only source.
  Skip unrelated systems and generated caches.
- Keep searches, file ranges, Console entries and tool output focused. Reuse
  what you have inspected. Broaden the review for an agreed survey. Ask if an
  essential entry point, rule or owner decision remains unclear.
- Write tests only on explicit request. Perform the smallest relevant check
  for the change. Additional suites, builds, audits and repeated checks require
  an explicit request. This scope takes precedence over task guides.
- For documentation, check sources and links. For C# changes, check compilation
  or current Console errors. For visual changes, inspect the affected scene or
  prefab and capture the relevant view when needed. Check a related batch
  together and fix straightforward issues within scope.

## Unity authoring

- Prefer built-in Unity tools, components and suitable official packages.
  Reuse established project patterns. Add custom code or dependencies only
  when they solve a concrete need. Keep prototype architecture simple.
- Keep mechanics replaceable where the design is still evolving. Separate
  simulation, rewards and presentation so changing one does not require
  rewriting the others. Avoid building abstractions for hypothetical features.
- Author static objects, UI layout, images, text, fonts, materials, effects and
  serialized references in scenes or prefabs. Keep reusable data in editable
  assets when useful. Use runtime code for behavior, dynamic content,
  visibility, values and animation. Save assets in the project, preserve their
  metadata and wire references as part of implementation.
- Use authored or generated sprites for artwork and Unity particle systems,
  trails or shaders for effects. Avoid custom C# meshes and procedural UI
  graphics when standard authoring tools fit.
- Follow the existing animation approach. If DOTween is already in use, reuse
  its patterns where suitable. Respect object lifetime and time scale. Cancel
  owned transitions on retarget, hide, disable or destruction as appropriate.
  Retarget from the displayed value without completing the old transition.
  Avoid competing coroutines or per-frame interpolation.

## Live Unity Editor

- For Unity CLI commands that discover or contact the live Editor, use
  `sandbox_permissions: require_escalated` and explicitly target
  `--project-path C:/UnityProjects/MyHeatWillGoOn`. The restricted shell can
  block loopback and process inspection. Keep sandbox and descriptor permissions
  intact. Confirm the target project before making changes.
- Check the installed tools and available commands. Wait for Editor readiness
  after compilation or domain reload. If a mutation times out, inspect the
  resulting state before deciding whether to retry. Preserve Undo support
  where available and save only the intended changes.

## Artwork and player-facing text

- For standalone icon requests, use built-in image generation by default.
  Deliver four separate opaque 256×256 PNG variants outside `Assets/` unless
  directed otherwise. Import and assign when requested. For prompt-only work,
  provide a short English subject and action. Use Scenario only on request.
  Check its available icon workflow, preserve its settings and four variants,
  and leave results there unless download or import is requested.
- Keep gameplay descriptions concise. State the trigger, conditions, chance or
  quantity and result where relevant. Avoid examples and parentheses. Include
  only real exceptions and supported limits or durations.
- Keep names and titles plain. Split descriptions by meaning. When localized,
  give each paragraph its own key and preserve display order. When a glossary
  exists, link named effects to shared rules, preserve existing IDs and links,
  avoid nested keyword tokens and verify references after edits.
