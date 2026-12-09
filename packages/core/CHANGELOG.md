# @penpair/core

## 0.13.1

### Patch Changes

- 939fa7e: The project config validator reports every missing required field in one message, with a minimal valid file, instead of one field per run.
- 939fa7e: `penpair marwes tokens snapshot` loads Marwes 1.5.0 and project theme files in plain Node: a `.css` import in the Marwes module graph no longer stops it (an on-demand loader hook answers it with an empty module).
- 939fa7e: `penpair marwes tokens snapshot` resolves each project theme in its own mode, so the Dark overlay no longer carries Light values.

## 0.13.0

### Minor Changes

- 80857c6: `design-release attest --release VERSION` proves that `release/VERSION` equals its sources from Penpot's stored data, with no rendering: 95 frames in about 9 seconds. With `--write --by --note` it records the owner's words and a hash per board in `design/releases/VERSION.attestation.json`; running it again says `already-attested` or names the boards that changed. Needs the personal access token.
- 80857c6: Faster renders.
  
  - `export --frames … --renderer editor --debug-port PORT` captures each frame from the open Penpot tab instead of asking the exporter: 95 frames took 1 min 50 s instead of 8 min 34 s. The image is byte-checked by two matching captures, labelled `renderer: editor-screenshot`, cached apart from exporter images, and never used by approvals or baselines. The editor's viewport and window size are restored afterwards.
  - The copy pixel check and copy evidence now render through the shared render service (concurrent rounds, a deadline, and a stalled render ends with the unfinished frames named).
  - `--cache` reads its fingerprints in a few calls of up to 25 frames instead of one call per frame: an unchanged rerun of 95 frames takes 7 s.
- 80857c6: `export` now reports where its time went. Each single-frame export records layout, stability wait, hashing and, per render, the whole round trip against the time Penpot's own export call took. The figures are printed as one progress line and returned as `timing` in the `export` result.
- 80857c6: `export --frames` renders its frames together, four at a time, instead of one after another, through a new shared render service (`renderFrames`). A frame that cannot be rendered is reported and the rest are kept. A render that never answers ends the run with the unfinished frames named, since a timed-out call still holds the editor; run again and `--cache` keeps what was rendered.
  
  `--concurrency 1-8` sets how many frames are rendered at once (default 4). Each Penpot render has a fixed cost of 5–10 s whatever the frame size, but the exporter handles about four at a time: 95 frames took 8.5 minutes at 4 and 15.5 at 8. Keep the default, and use 2 after an "http error" or a stalled run.

## 0.12.0

### Minor Changes

- ae5181c: Make a native copy land on the page root and never go silent after the paste.
  
  - Fix: Penpot pastes into the board under the last pointer position it saw, so a cursor left over a board nested the copy inside it, and the wait for new page roots then never ended (ten minutes of silence, no receipt). The viewport is now moved to empty canvas and the clipboard transport puts the pointer at the middle of the canvas just before it pastes.
  - A paste that lands inside another board anyway is reported as `status: "misplaced"` within seconds, naming each pasted board and the board it sits in. Nothing is moved or deleted, and it is never reported as `copied`.
  - Every stage after the paste reports progress (`paste`, `identify`, `backend wait`, `structure check`, `pixel check`) and has its own deadline. A stage that runs out of time ends the run as `status: "uncertain"` with `stage` and `seen` (the new root boards and the selection at that moment).
  - New `design-release copy --find-pasted RUN_ID` (and MCP `design_release_copy_recover` with `action: "find-pasted"`): read-only, lists a run's pasted boards at any depth with the board each sits inside, because a listing of the page roots looks unchanged when the paste was nested. `--abandon` now points to it.
  - `design-release copy` exits 3 for `misplaced` and `uncertain`, as it did for `incomplete`.

## 0.11.0

### Minor Changes

- bf044a6: Make `design-release copy --apply` work against Penpot 2.18+ and fast enough for a real release.
  
  - Fix: the clipboard validator accepts shapes wrapped in Transit's `~#shape` tag, so a valid copy no longer times out.
  - Clipboard works while another app has focus (focus emulation), and errors now say what is wrong: lost focus, denied permission, or the session deadline.
  - New `--diagnose --debug-port PORT` (read-only report of focus, permission and readability; with `--apply` it traces every stage) and `--abandon RUN_ID --reason TEXT [--destination-inspected]`.
  - A run that never pasted no longer blocks later copies. After a paste the tool keeps asking while the editor is busy, retries stale or timed-out reads, and releases the writer marker when cancelled.
  - Verification accepts what Penpot really returns: `fill` board sizing, null constraints inside groups and auto layouts, group masks, vector paths compared relative to the board, component instances compared by identity by `design-release copy` only (reported as a caveat; `design-release verify` and `check` still block them), and float noise in sizes. Pixels within 0.05 % of a frame and 16 per channel count as matching, and the measured difference is always in the receipt.
  - Speed: one render per frame and side, with a settled double render only for a pair that differs; renders and inspections run concurrently. 14 heavy frames went from never finishing to under 6 minutes, and the result's `render` field records the route each pair took.
  - Faster, stronger verification with an optional Penpot personal access token (`PENPAIR_PAT_TOKEN`, environment or git-ignored `.env.local`): structure is read from the backend's stored data (one request per page) and compared attribute by attribute, including component references and overrides. 14 heavy frames went from about 340 s to about 100 s. New `--evidence auto|backend|plugin` and `--verify-pixels all|sample|none` (default all); the result names the route (`evidence`), what was compared by pixels and how long the backend trailed the editor. Without a token nothing changes except the items above.
  - When Penpot recomputes an automatic layout while pasting, a source whose stored sizes are stale is copied with the recomputed ones. On the backend route a difference in size or position that sits under an auto-layout board (or in self-sizing text) is no longer a failure: the copy is `copied`, the result lists the boards under `layoutRecomputed`, and those boards are left out of the pixel comparison. Anything else that differs is still a problem. A few localised pixels on hairline strokes are accepted when the stored data is identical.
  - Reads before the paste ask again while the editor is busy; the conflict message after an unfinished run names `--resume` and `--abandon`.
  - MCP: `design_release_copy` takes `evidence` and `verifyPixels`, may run up to 30 minutes instead of the server's 60 seconds (the old limit cut a copy off in the middle of the paste), and forwards progress as MCP progress notifications to clients that ask. New `design_release_copy_recover` (`diagnose`, `abandon`) lets a host without a terminal find out why a copy stopped and release a run that blocks later copies; it never pastes, and abandoning a run that already pasted needs an explicit `destinationInspected`.
  - A copy run whose every step finished and only the final comparison failed no longer blocks a different transfer in the same file; it still blocks a repeat of its own, and an uncertain run still blocks everything.

## 0.10.0

### Minor Changes

- 675b630: Nine correctness and packaging fixes found by reviewing the architecture contracts against the code
  
  Replaying an already-satisfied Marwes token push no longer fails. Pushing the
  same plan twice — after a resume, or from a stale plan — used to abort with
  `theme exists` as an *uncertain* outcome, and token names already present were
  counted as failures. `marwes-create-theme` is now idempotent, attaching only the
  wanted sets it finds missing and never removing one, and `marwes-add-tokens`
  reports already-present names as `skipped` rather than `failed`.
  
  `penpair run` now refuses a project snippet whose body cannot parse, instead of
  sending it to Penpot and failing inside the editor. A project snippet is code
  from outside the core; it was validated only when someone ran
  `penpair snippets check`. Built-in snippets are unaffected.
  
  The local lifecycle commands now check what the instance runs on before they do
  anything. `penpair up`, `down` and `status` run the local profile's preflight
  first, so a stopped Docker reports "Docker is not running. Start Docker Desktop"
  rather than a raw daemon error from whichever subcommand happened to run.
  `penpair doctor` is deliberately exempt — diagnosing a stopped daemon is what it
  is for. Scaffolding a configuration still works with Docker stopped, because
  `init` writes files and needs no daemon.
  
  `penpair reflection plan` no longer drops a mapped baseline that has no
  implementation route. A frame without a route is exported but never checked,
  which is deliberate — but naming one in the mapping is a request to check it, and
  that request was disappearing from both the case list and the pending list while
  the plan still reported itself complete. It is now reported as pending with its
  own reason.
  
  `@penpair/docker` now ships `docs/` and `examples/`, as `@penpair/web` already
  did, so someone who installs the Docker command gets the same documentation.
  Relatedly, the packaging step no longer replaces a package's own README with the
  project one — only a package that maintains no README of its own receives it, and
  the repository's own design records are excluded from the published tarball
  because they are contributor history rather than product documentation.
  
  Every package now ships the `LICENSE` file it declares in `files`. Five of the
  six promised one and did not include it, so those tarballs carried no licence
  text. A test now fails the build if a package promises a file it does not ship,
  or ships a `LICENSE` that differs from the repository's.
  
  Internal: the convention examples now execute the adapter-command template
  rather than only type-checking it; `skills/` is gated by the code-path naming
  check like every other code root; and the doctor row for a skipped browser-tab
  census is a named function with a unit test, rather than an object literal inside
  a command path that cannot be tested without git.
- 675b630: `penpair-guide`, a skill for someone who does not know where to start
  
  The guide reads the project (pinned file, pages, approvals, release status), says
  in plain words which phase it is in and proposes exactly one next step, handing the
  work to the skill that owns it. It never approves a design, writes to the file or
  finishes a release; approval stays the owner's actual words.
  
  The common path it follows is now written down in `docs/project-lifecycle.md`: a
  `Mood` page for references, one Penpot page per site page, `Desktop` (1440),
  `Tablet` (768) and `Mobile` (390) frames derived from the approved desktop frame, and a
  release the guide proposes when every page is approved and leaves for the owner to
  decide. `penpair-construct` now says explicitly that a device-size frame is derived
  from the approved desktop frame of the same page.
  
  A test keeps the guide a pure entry point: it routes to every phase's skill and no
  skill routes back to it, so the order it describes never becomes a dependency.
- 675b630: The ten shipped skills now state what each one owns, and two are renamed
  
  **`penpair-design-release` is now `penpair-release`, and `penpair-recipes` is now
  `penpair-construct`.** Both old names misled. "Release" meant a Penpot design
  release and an npm publication, and the skill opened by disclaiming the second.
  "Recipe" meant three different things — a kit recipe in shipped code
  (`RecipeInfo`, the `recipes` command), a default composition for a screen
  archetype, and that skill — and the skill held none of the recipes its name
  claimed; the compositions live in `design-judgment`. An existing project that
  installs over an older one is told about the leftover folder rather than left
  with two copies: `penpair skills install` reports it with the new name to move
  to. The `design-release` command is unchanged, so the `penpair-release` skill
  drives a command that keeps its old name.
  
  **Every skill opens with a `## What this owns` section** giving one purpose line
  and naming the neighbour that owns the adjacent work. Before this, two skills
  claimed the same work, one instruction appeared in three files, and the skill
  that owns composition decisions was referenced by no other skill — it existed
  only in an install list. Reading any one skill now tells you where its
  responsibility stops.
  
  **Cross-references say which direction they go.** A link is marked `Next:` when
  work flows there once this skill's work is done, or `Requires:` when it produces
  this skill's input. Previously both read as identical prose, which is why the
  skill set looked like a cycle; the successor edges are now acyclic and a test
  keeps them that way.
  
  **Duplicated instructions are gone.** The composition instruction is stated once,
  in `design-judgment`, and the skills that need it point there. The shared
  CLI-help preamble stays in each skill that needs it standalone, but a test now
  asserts the five copies are byte-identical to one fixture, so they cannot drift
  apart.
  
  **Two new documentation pages.** `docs/glossary.md` defines the seven words that
  meant two or three things each — revision, recipe, verify, contract, design,
  successor, prerequisite — citing the guide that owns a term rather than
  redefining it. `docs/skills.md` is generated from the skills themselves and
  asserted byte-for-byte, and is now the only maintained list of which skills
  exist; six pages that each kept their own list, two of them with counts that had
  been wrong for several releases, link to it instead.
  
  **`penpair-verify` now says when it may fix a mismatch itself.** The step told
  the agent to fix mismatches "within scope" and never defined the scope, so the
  boundary with `penpair-handoff` had no stopping rule. It now fixes only where the
  approved reference, mapping and case already exist, the change stays in the
  component's markup or styling, and nothing new is added, and it recaptures at
  most twice. Anything else is reported as outside the skill. A check fails if a
  skill again says "within scope" without defining it.
  
  Internal: six checks plus a cycle check and routing coverage enforce all of the
  above, each one landed only after its failure was observed. Two of those checks
  were found to be passing while testing nothing before that step caught them.

### Patch Changes

- 675b630: First-run polish found by installing the published package in an empty project
  
  `penpair doctor` no longer reports a bare "the MCP endpoint points at another
  Penpot" when the address came from the assistant's own configuration. It now
  names that source (`claude-config` or `codex-config`) and says to run
  `penpair connect`, which stores this project's own address and takes precedence.
  
  `penpair --help` opens with the five commands that set a project up, in order,
  above the full command list. `--all` and `--search` are unchanged.
  
  The README and installation guide now say the guides assume a Mac or Linux
  computer.
  
  The Penpot path to the MCP address is corrected everywhere it is written (guides,
  setup skill, `init` and `connect` messages, error text): profile image, Your
  account, Integration, toggle MCP on, copy the URL.

## 0.9.0

### Minor Changes

- a731b98: Add native delta design-release plans and reviewed adoption, with a complete frozen inventory of changed and retained Penpot frames, immutable predecessor evidence, live continuity verification and per-frame baseline pages. Existing single-page configuration and schema-1 releases remain readable.
  
  Add evidence-derived release status and a state-aware `penpair-design-release` skill with agent routing, explicit recovery guidance and separate design and implementation checkpoints. Copied targets need their own approval; historical references without verifiable owner evidence require actual review. After native copy, refresh overview links through an explicit assembly preview/apply before verification.
  
  Add a native batch comparison bridge using public pinned-engine CLI/report APIs, exact release inventory binding and independently observed evidence. Custom providers remain supported. Native capability and capture/comparator parity must be established before replacing an adopting project's existing provider; installing an engine alone does not establish those guarantees.
  
  Add the opt-in `penpot-native-export-v1` capture policy (`--capture-policy` on `approve` and `baselines`) for Penpot sandboxes that hide the browser. The strict default is unchanged; the profile binds into new approval fingerprints and never promotes earlier approvals. Release status now reports partial assemblies whose map journals are failed or absent.
  
  Multi-page capture changes generated snippets. Preserve existing journal compatibility checks: older runs may require inspection and a fresh reviewed plan rather than resume. No saved or offline check implies current live Penpot or application freshness.
  
  Make auto layout the stated default for everything built or generated in Penpot. The `penpair-design` auto-layout reference now opens with the rule, covers generated output and points to two new Penpot API traps (`resize()` fixes sizing; `fill` on a board is rejected by fidelity). The release, diagram, journey-map and integration-map skills point to it.

## 0.8.1

### Patch Changes

- 934635a: Resolve baseline frame IDs directly instead of recursively scanning the entire
  page. Large release pages no longer exhaust the 10,000-shape listing budget
  before capturing explicitly selected frames. Both initial selection and the final
  source recheck use direct lookup. Mixed name/ID configurations retain top-level
  name matching without traversing descendants. Missing IDs do not fall back to
  names; revision, approval, fresh-capture and atomic-publication guards are retained.
  
  No budget flag or configuration migration is required: existing `frameId` entries
  use the corrected selection automatically.

## 0.8.0

### Minor Changes

- 6622bcd: Add hierarchical offline CLI help with stable topic IDs, search and structured
  JSON discovery. First-party adapters ship static help manifests, read without
  executing adapter code. Help remains usable with missing or malformed config.
  
  Stream export, shots, baseline and release-copy capture phases on stderr using
  `--progress human|json|off` (default human). `--json` still prints one final
  CommandResult on stdout; progress no longer becomes result warnings. Library
  callers may receive structured `onProgress` events while retaining `onStep`.
  
  Before unfamiliar work, read `penpair help TOPIC`; start a design iteration with
  one representative frame before a full capture. Wrappers should inherit stderr,
  parse the entire final stdout JSON and check exit/completeness. Avoid `tail -N`
  and buffered subprocess stderr; use `tee` with `pipefail` when recording logs.
  
  Release copy announces source preparation and run ID before journaled writes,
  including per-frame progress. Preparation alone does not establish a journal or
  a resumable paste. Release/map skills describe manual transfer, cheap probes,
  frame batches and exact-byte WebP evidence. `wake --reload` warns about unsaved
  work before dispatch and retains the warning in JSON; saved state is not verified.
  
  Native map import can reuse byte-identical proposal outputs on a rerun while
  preserving changed existing evidence and writer locks. Changed proposals require
  a new output path; stale temporary filenames do not block a new import.

## 0.7.0

### Minor Changes

- e7046b3: Stable sandbox layout source, explicit flush-root refusal, filter cardinality and clearer diagnostics
  
  `pp.flush({ root })` now refuses an explicitly falsy root before layout or queued
  styles/bindings, naming the received value. A selector that matched nothing can
  no longer silently widen this flush to the whole page. If page scope is
  intentional, omit the key: `pp.flush()` or `pp.flush({ timeoutMs: 10000 })`.
  Valid roots and root arrays remain supported; direct `pp.settle(undefined)` keeps
  its page default. A rejected root leaves queues available for a corrected flush.
  
  Generate sandbox layout policy from the shared TypeScript implementation instead
  of runtime `Function.toString()`. Source tests, built imports and installed kits
  now preserve identical source bytes/hashes without increasing the existing size
  limits. The hello-card example returns flush layout, phase timings and slowest
  binding when it actually builds; an already-built result does not invent timings.
  
  The `@instances` kit gains `pp.find(root, filter, expected)`. It resolves
  descendants by name or predicate and refuses unless the match count equals
  `expected` (default 1), naming the filter and the count, so the fault stops where
  it is written. Use it to resolve a subtree before passing it to
  `pp.flush({ root })`, and read `layout.rootIds` from the flush report to confirm
  the scope.
  
  `penpair doctor` no longer prints a plain green "MCP transport" row beside a
  failing editor check; that row is marked as a warning instead. A browser tab
  census skipped for want of `--debug-port` is now reported as a warning rather
  than omitted silently. Neither changes `doctor`'s exit code.
  
  `penpair probe` now reports whether the pinned Penpot build exposes
  `waitForLayoutUpdate` on a shape, alongside the existing file-level check.

## 0.6.0

### Minor Changes

- 229c152: `penpair export --frames ID=NAME,... --page PAGE` exports several frames in one command and keeps going after a failed frame. `--cache` skips frames whose content fingerprint, scale and output file are unchanged.
- 229c152: `doctor --debug-port` and `wake` list the browser tabs on the Penpot origin and which one holds the pinned file. `wake --reload` reloads that one tab and waits for the plugin. Writer-lock errors name the holding run, operation, process and command. `penpair locks` lists local writer locks and `penpair locks clear` removes those whose process is gone.
- 229c152: Flush and layout failures now say what was pending: queued binds and styles, nodes sampled, the slowest bind and time per phase. The 30,000 ms budget maximum is named in the refusal, and malformed layout geometry names the offending shape.
- 229c152: New `@instances` kit (`--include @kit --include @instances`): `pp.swap` keeps position, texts and sizing, `pp.iconSize` scales nested shapes, `pp.componentName` returns the path with the name, and `pp.libraryIcon` places and recolours a library icon.
- 229c152: `penpair queue run jobs.json` runs an ordered list of journaled `run-file` jobs one at a time, with retries that resume uncertain runs, an optional `wake` after a lost connection, a saved status record and one status line per job. `penpair queue status` shows it offline.
- 229c152: `run-file` now checks layout only at the `layoutRoots` its inspect script reports, instead of sampling the whole page. A run with no roots reports the layout check as skipped, with the reason. `--layout-scope page` keeps the whole-page sample as an opt-in audit.
- 229c152: A journaled write whose readback already holds is reported as `already-satisfied` (with a warning and a `skipped` mark in the journal) instead of a verified write. Readback scripts now receive `CFG.inspection`, the inspection from before the write.
  
  The command result's own `outcome` is `already-satisfied` too (exit code 0), so a script that reads only the outer result does not mistake it for a write.
- 229c152: `penpair repair --page PAGE --empty-shapes` finds shapes without an id on the page root and, with `--apply`, asks Penpot to remove them, then recounts independently. A failed removal is reported, not claimed.
- 229c152: `run-file --stages N` runs a write script once per stage (`CFG.stage`), each stage a journal step that resumes from where it stopped. A stage is never skipped because its readback already passes.

### Patch Changes

- 229c152: Republishing a journey or integration map over an older drawing no longer exceeds the 90 KB snippet limit: the publish write carries a digest of the inspected projection instead of the projection. A raw `radius` value in the build kit now lists the active radius tokens.

## 0.5.0

### Minor Changes

- e4a5061: Add an experimental native board-copy workflow for new or existing Penpot release pages. Preview direct page/frame selections, then explicitly apply through a local browser debugging connection with paste fencing, source preservation, independent readback and stable render evidence. Expose the same bounded operation through the write-enabled MCP toolset and document CLI/MCP package discovery.

## 0.4.1

### Patch Changes

- 0086bb7: Allow scoped layout observation with repeatable `--layout-root` and an explicit
  `--layout-max-nodes` budget. Record roots, sampled node counts and partial
  coverage in layout evidence so large pages can proceed to independent readback.
  Document the tested cross-page copy limitation of the Penpot plugin API.
- 0086bb7: Add an explicit loopback browser wake command for the pinned Penpot file, followed by a fresh read-only readiness check. Report plugin suspension and upstream heartbeat age in doctor without treating activation as sustained keep-alive or replaying uncertain writes.

## 0.4.0

### Minor Changes

- 75c0b2d: Add reviewed journey and integration contracts, editable Penpot map projections, proposal reconciliation and design release pages with guided native screen assembly, immutable evidence and drift checks. Draw compact workflow cards with semantic vector icons, short summaries and separate full descriptions. Keep design agreement and implementation verification separate, and ship focused map and release skills.
  
  Save new design baselines as static lossless WebP using shared exact-byte capture and approval handling. Preserve existing PNG references and approvals unless explicitly migrated through review.

## 0.3.7

### Patch Changes

- 1abd96a: Publish package batches with up to three workers and verify npm visibility concurrently. Pin publication and explicit recovery to the reviewed release SHA so feature merges can continue, retain pending release jobs, and refuse recovery that would move a newer latest tag backward. Preserve whole-family checks, owner approval, OIDC/provenance and explicit partial-release recovery.

## 0.3.6

### Patch Changes

- 412ae50: Allow less than 0.01 CSS px of Penpot frame-size noise per axis when validating baseline case geometry, case approvals and offline coverage. Preserve raw design dimensions in provenance and exact scaled PNG-size checks; real size mismatches still fail.

## 0.3.5

### Patch Changes

- 7ce3748: Remove host-side function-constructor evaluation from layout settling and parse snippet syntax without executing it. Require all four behavior hints on each MCP tool definition, mark offline evidence tools as closed-world, and verify annotations through MCP tool discovery in both write modes.

## 0.3.4

### Patch Changes

- 9c91bfd: Support baseline frameId UUIDs for frames nested inside section boards, with bounded page searches, expected-name rename protection and direct frame-ID case approval. Preserve top-level name-only matching.

## 0.3.3

### Patch Changes

- 6f26260: Offer recommended assistant-guided and manual installation routes with the same
  readiness checks. Teach setup skills to honor the chosen route, preserve progress
  when switching and keep manual instructions separate from executed verification.
- 6f26260: Consolidate installation and repair into one canonical setup skill. Preserve the
  old guide URL as a redirect, report legacy copies for safe migration, reuse existing
  Copilot skill folders and support host-specific offline discovery checks for Codex,
  Claude Code and GitHub Copilot without duplicating the installed skill pack.

## 0.3.2

No changes in this release.

## 0.3.1

### Patch Changes

- 17366ab: Add actionable task-to-skill routing to installed project instructions while
  preserving owner text, selected skill scope and project-owned facts.
  Clarify ordinary-language task triggers and validate skill frontmatter with a
  bounded data-only YAML parser, including quoted and folded descriptions.
  Ship a focused frontend verification skill with real browser evidence, image
  inspection and repair guidance, and correct stale provider-starter documentation.
  Add a project-owned comparative checkpoint template so approved references,
  preserved regions, actual visual findings and next actions survive handoffs.
  Add offline Codex skill discovery/routing diagnostics and a realistic invocation
  trial matrix without connecting to Penpot, executing providers or changing files.
  Include Codex display metadata and explicit starting prompts for all six skills,
  with implicit invocation enabled and visible workflow-selection guidance.

## 0.3.0

### Minor Changes

- c2e52d6: Share bounded auto/native/geometry settling between the SDK and build kit. Expose --layout on run-file, export and shots, with three complete geometry observations after a bounded native fallback.
- c2e52d6: Explain metadata-only token snapshot staleness and explicit ownership migration. Bound doctor origin/transport/fresh execution checks and report each readiness layer with challenge and file/page evidence.
- c2e52d6: Observe page IDs instead of sleeping after navigation, serialize same-client collections, restore the starting page after structural snapshots, and provide optional lease/revision journal traces without relaxing revision conflicts.
- c2e52d6: Add deterministic, bounded offline theme projections with ordered sets, aliases, composite values and explicit unknowns. Share resolution with mode verification and expose tokens preview without changing global selections or claiming native per-frame theme bindings.

### Patch Changes

- c2e52d6: Make companion adapters visible during setup and design-to-frontend handoff.
  Recommend Reflection Check for frontend verification, document matching-version
  installation and registration, and distinguish installed adapters from approved
  references and real browser/provider readiness. Update shipped skills and adapter
  guidance without adding automatic dependencies or claiming a bundled browser.
- c2e52d6: Preserve page-session serialization when queued callers cancel, reject malformed layout/readiness evidence, and bound browser animation-frame observations.
- c2e52d6: Establish consistent readable source formatting and checked contributor examples.
  Split implementation comparison planning, validation, image I/O and command handling
  into focused modules while preserving public imports and evidence approval rules.
- c2e52d6: Group installed help by the complete design-to-implementation workflow, add first-frame composition guidance, and document layout fallback, metadata migration, readiness and snapshot recovery.

## 0.2.0

### Minor Changes

- a5566ed: Add guarded design execution, recovery journals, structured inspection and handoff,
  token reconciliation, explicit case coverage, owner approvals and project MCP tools.
  Add the optional implementation comparison adapter, safer credential storage and
  advisory audits. Document live acceptance gates that remain pending.
  
  Prepare reviewed, whole-family release PRs with Changesets and trusted publishing.
  All six packages move together; no live restore, human trial or native component
  override proof is claimed by this release note.

### Patch Changes

- a5566ed: Allow an explicit, temporary PENPAIR_RELEASE_EXCLUDE_PENPAIR=true publishing
  exception for the blocked short name. Keep all package versions in lockstep,
  verify every other package and clearly report the omitted wrapper. Removing the
  exception restores full-family publishing and explicit catch-up recovery.
