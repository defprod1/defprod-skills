# Changelog

All notable changes to `@defprod/skills` are documented here. The format roughly follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) — within reasonable judgement for a skills package where "breaking" usually means a slash-command rename.

The **source of truth for release notes is the [GitHub Releases](https://github.com/defprod1/defprod-skills/releases) page** for this repository. Each entry below mirrors a GitHub Release; click the version heading to read the full body, including any breaking-change upgrade guidance.

## [1.32.0] — 2026-12-21

### Changed

- **`defprod-realize-product-from-template` shapes the copy with your starter options.** It confirms the name, slug and team, asks the starter repo's options before copying, and passes them to the copy, so areas and stories for features you left out are not copied. It then reports what was actually left out. The parent directory is resolved to an absolute path before the command is built.
- **The realized product is linked to every generated application package**, not just the front end, so the new repo's own connection never needs to change the mapping.
- **Verification runs the new repo's own full check** and passes on the generator's next steps; anything that could not run is reported, never worked around.
- **A safer hand-off.** Create a "One repository" connection on the Connect page, remove any existing `defprod` entry, add the connection's own address, and check that `whoAmI` shows repository scope before onboarding. Reusing the general address silently reused a team-wide sign-in.
- **`defprod-onboard-repo` never unlinks a product** to change its packages, and points a product that already has a definition to `/defprod-analyze-discrepancies` instead of `/defprod-onboard-product`.

See [v1.32.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.32.0) for the full body.

## [1.31.0] — 2026-12-08

### Changed

- **`defprod-realize-product-from-template` creates the product over MCP and registers its repo.** The definition is copied with `copyTemplateAsProduct`, with the name, slug and team you choose. The skill then creates the new repo's record, links the product to it, offers a suite only when the repo will hold several products, writes `.defprod/defprod.json`, and hands off to the new repo to connect and onboard. It stops early when the session's connection cannot see the template's team.

See [v1.31.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.31.0) for the full body.

## [1.30.0] — 2026-12-08

### Changed

- **`defprod-realize-product-from-template` asks for the starter repo's bootstrap parameters.** A template's starter repo can declare parameters beyond `{{appName}}` and `{{parentDir}}`: values or flags, required or optional, with a description, choices and a default. Step 3 asks for each one, then builds the command. Sections (`{{#name}}…{{/name}}`) are kept only when that parameter is set, the whitespace is normalised, and values are shell-quoted. An option you don't choose leaves nothing behind in the command. A repo that declares no parameters behaves exactly as before.

See [v1.30.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.30.0) for the full body.

## [1.29.0] — 2026-12-06

### Added

- **Suite-aware onboarding.** `defprod-onboard-repo` proposes one suite per product line that has two or more products, and nothing is created until you confirm. `--suite <slug>` starts the grouping from an existing suite, and each product's suite is recorded in the onboarding document. `defprod-onboard-product` places the product in that suite and reads the suite and its sibling products for context.

### Changed

- **`defprod-change` counts suite siblings.** A product whose suite has more than one member is treated as multi-product, so its change keys are qualified.

See [v1.29.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.29.0) for the full body.

## [1.28.0] — 2026-11-18

### Added

- **Onboard a repository straight into a template.** `defprod-onboard-product --template` creates the definition as a template ("<Name> Template"). The onboarded repository becomes its starter repo, and the skill proposes a bootstrap command for the author to confirm, edit or skip. It never runs that command. Template mode is opt-in, so onboarding a product is unchanged. (TEMPLATE-17)

See [v1.28.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.28.0) for the full body.

## [1.27.0] — 2026-11-08

### Added

- **`defprod-get-started` skill.** It takes a person from nothing installed to connected to DefProd, then hands over to repository onboarding. It adds the server by its address alone, says what the person will see in the browser and inbox, and treats an authentication timeout after a slow sign-up as the expected re-authenticate. It never handles a password, email code, card or token.
- **Claude Code plugin.** `/plugin install defprod --marketplace defprod1/defprod-skills` installs the DefProd MCP server and every official skill, namespaced `defprod:*`.
- **Plugin checks in `npm run verify`.** The plugin's version must match the package's (kept in step by the `npm version` hook). The server must carry no headers or key. The marketplace entry must exist, and the installer must copy no plugin files.

See [v1.27.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.27.0) for the full body.

## [1.26.0] — 2026-11-01

### Added

- **A change can join its ticket's change group.** The tracker adapter's `fetch` may report a `changeGroup` key (`GRP-NN`) or a `parentChange`. `/defprod-change` passes a named group to `createChange` without asking. It offers a parent change's open group, defaulting to yes. A hint that does not resolve never blocks the change, and resumed changes keep their membership.

See [v1.26.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.26.0) for the full body.

## [1.25.1] — 2026-10-10

### Fixed

- **`/defprod-sync-story-test-status` matches `@defprod/scripts` 2.0.0.** `--skip-run` requires `--dry-run` (a coverage-only run never posts), `--adopt-only` is documented, and a covered story with no result in the current run posts as not run.

See [v1.25.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.25.1) for the full body.

## [1.25.0] — 2026-09-30

### Changed

- **A prepared unattended review is stamped as started.** At a `human` review, an unattended run stamps the review's start with `oversight: human`, runs it in `prepare` mode, and parks with the review in progress for the person who finishes it, as an attended review waits for approval.
- **The parked-work count includes an open human stage**, so stamping the start cannot loosen `maxParkedUnattendedChanges`.
- **The stage loop takes an in-progress stage** rather than skipping past it.

See [v1.25.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.25.0) for the full body.

## [1.24.0] — 2026-09-28

### Added

- **Unattended runs mark their changes.** `/defprod-change --unattended` sends `unattended: true` when it creates a change, and patches it on when it resumes one. While the repository does not set `allowUnattendedLand`, a server that supports the mark holds the change for a person at `review`.
- **`prepare` mode for `/defprod-change-review`.** It returns ranked review findings, stamps nothing and changes no code.

### Changed

- **A human review is prepared, not skipped.** At a `human` review, an unattended run runs the review in `prepare` mode, records the findings in the parked commit and the exit report, and leaves the stage unstarted for the person who finishes it.

See [v1.24.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.24.0) for the full body.

## [1.23.1] — 2026-09-25

### Fixed

- **Stage stamps carry the full commit sha.** The six stage skills and `/defprod-change` now say that a `commitSha` attached to a stamp comes from `git rev-parse HEAD`, never `--short`. It is the stamp's idempotency key, and `--short` scales its length with the repo, so two abbreviations of one commit read as two keys. The CI hooks already send the full sha.

See [v1.23.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.23.1) for the full body.

## [1.23.0] — 2026-09-24

### Renamed

- **The stage field `driver` is now `oversight`**, following the server rename. It names the right party: under `human` the agent still performs the stage and simply may not finish it without approval. Values are unchanged (`human` | `agent` | `cicd`). The six stage skills report `oversight` on their stamps, and `/defprod-change` reads it from each pipeline entry and stamps the start with it. "Driver overrides / overlay" become oversight overrides / overlay, and `<stage>=<driver>` becomes `<stage>=<oversight>`. The flags themselves are unchanged.

### Compatibility

- Against a server that predates the rename, a pipeline entry's `driver` is read when `oversight` is absent, and a stamp whose `oversight` is refused is retried as `driver`, then without the field. Neither is a stage failure.
- The pin persists the overlay as `oversightOverrides`. A pin carrying the legacy `driverOverrides` is read as the same thing and rewritten, so a change already in flight resumes with its overlay.

See [v1.23.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.23.0) for the full body.

## [1.22.0] — 2026-09-22

### Added

- **`/defprod-change --unattended` — a run mode for a session with nobody in it.** It claims one eligible ticket, drives it through the stages its risk band allows, and **parks** where the next stage needs a person, leaving the change active for `/defprod-change` to resume. Parking invents no state: an active change whose next stage carries `human` oversight *is* parked. Crucially it sets **no driver overlay** and refuses to combine with one — reusing `--auto` would have driven a `high`-risk change past every human stage it has, which is the inverse of the point. Three repository fields govern it, each conservative when unset and read live: `allowUnattendedLand` (unset = false, so a run parks before merging), `claimUnownedWork` (unset = false), and `maxParkedUnattendedChanges` (unset = 3, where `0` is a real value meaning claim nothing while any of mine is parked). The skill's own default is to park; a field can only ever loosen from that, so a host that never opted in is never moved. An unreadable policy is never a permissive one, and an uncountable cap stops the run rather than being treated as generous.
- **An optional fourth tracker-adapter operation, `listClaimable()`**, reporting candidate tickets and their ownership (`agent`, `unowned`, `person`). What ownership *means* is the tracker's convention and so the adapter's business; whether unowned work counts is the repository's. Teams that never run unattended can leave it unfilled, and a run against an adapter without it stops cleanly rather than improvising a definition of "claimable".
- **A stage-ceiling trailer on interim park commits**, so a commit that delivered half a change cannot later walk it to `ship`.

### Changed

- The six stage skills now state what to do when blocked with nobody to ask — raise a review item and park, rather than guessing or failing silently. Review items are this mode's output, never its input.
- `/defprod-implement-feature` and `/defprod-fix-bug` forward `--unattended` verbatim, as they already do for the driver overrides.

See [v1.22.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.22.0) for the full body.

## [1.21.0] — 2026-08-24

### Changed

- **The orchestrator now stamps a stage's start before dispatching it, so a stage can no longer be finished with no record of when it began.** Only the stage skills called `startChangeStage`, so a skill that was substituted, run standalone, or bypassed left no start time and no trace that one was owed. That is worse than it sounds: a stage with no `startedAt` contributes to *neither* the work nor the wait half of the stage-time breakdown, so it vanishes from delivery analytics entirely rather than reading as unmeasured — and because nothing refuses the finish, the gap accrues silently for as long as the harness misbehaves. Measured across a real deployment it reached a double-digit percentage of all finished stages. The stage loop now calls `startChangeStage` itself immediately before dispatch, passing the **overlay-resolved** driver, which it alone can know since the per-run overlay never reaches the server. This is **added, not moved** — the stage skills keep their own start stamp because they are documented as working standalone and would otherwise lose it when invoked directly, and double-stamping costs nothing under a first-write-wins contract. Step 4 is corrected to match: the orchestrator stamps only the start, and still never finishes delegated stage work, because only the skill knows whether the done-condition was met and whether a human approved it.
- **An override skill now carries an explicit obligation to stamp the stage it runs.** The capability-dispatch note used to reassure ("stamping behaviour is identical because each stage skill stamps itself"); it now states the requirement. The orchestrator's own start stamp covers the start, but nothing covers the finish, so an override that does not stamp leaves the change parked at a stage it has actually completed.
- **Enumerated values are explicitly allowed in acceptance criteria.** "Acceptance criteria state capability, not implementation" was being read as forbidding the values themselves, which makes a criterion untestable exactly where the capability *is* a fixed set of states. "Records whether the time was measured, corrected, recovered or inferred" is checkable; "records the time's provenance" hides the set. The field holding the values is still implementation and still stays out.

See [v1.21.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.21.0) for the full body.

## [1.20.1] — 2026-08-19

### Changed

- **The trailer stage ceiling is now a stated convention in the published skills, not only a mechanism in `@defprod/scripts`.** `defprod-change-design` says that a committed design doc must suffix its trailer with `:design`, because an unsuffixed trailer on an interim commit claims the whole change permanently and every later deploy range re-reads that claim. `defprod-change-land` states the complement: land emits the trailer unsuffixed, because land *is* the landing. Both include the `supports-trailer-stage-ceiling` version probe, since an older `defprod-stamp` truncates a suffix and silently restores the defect it exists to prevent. The design skill also records what a suffix is *not* — a guarantee — and points at the server-side guard that is.

See [v1.20.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.20.1) for the full body.

## [1.20.0] — 2026-08-16

### Added

- **A `bug` change is now asked what kind of defect it repaired.** The change stage loop gains a numbered step after `code` that classifies the defect via `recordChangeDefect` — who it affected, how severe the impact was and on what evidence, how it was found, what had to be fixed, the nature of the mistake, and how old the code was. The classification is the *realised* counterpart of the risk assessment: impact severity is scored on the same Severity anchors used to *predict* a change's severity, so "did the changes we scored Low actually cause anything?" becomes a subtraction rather than a mapping table somebody has to invent. It exists as a numbered step rather than merely a field because the field already existed and nobody filled it in — the backend's causal link had been writable and server-validated for months and was populated on **0 of 183** bug changes in production, while `riskAssessment` (far more complex, equally advisory, but carrying a named tool, a numbered step and a UI section) sat at **93.5%**. Complexity was never the barrier; prompt was. The step is an activity rather than a pipeline stage, anchored to the `code` boundary because pipelines are per-band configurable and hanging it off `review` would skip exactly the low-risk changes whose defect data is most worth having — and it never blocks: a tool that is absent, refused, or on a server too old is one line of note and the fix ships anyway.

### Fixed

- **The skill verifier recognises `recordChangeDefect`.** Its MCP cross-reference list is hand-maintained, so a skill referencing a genuinely new server tool failed verification until the list caught up.

See [v1.20.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.20.0) for the full body.

## [1.19.1] — 2026-08-15

### Added

- **The code and land stages now advance an in-scope user story's `status`, so a definition stops reporting shipped work as unbuilt.** Nothing in the pipeline ever wrote the field: the change record was stamped meticulously while the stories it was built from stayed exactly where they started, and the only writer was whoever created the story by hand. One team found 28 stories across two areas still reading `backlog`/`ready` months after the work shipped and deployed. The transition splits by what each stage can actually know — `defprod-change-code` owns `backlog`/`ready` → `inProgress`, and `defprod-change-land` owns → `completed`, because a story is delivered when the change carrying it lands (the test stage verifies every AC but nothing has shipped yet; a CD ship hook has the delivery fact and no AC knowledge). Only a **wholly** delivered story completes: land enumerates every AC of each linked story, not just the ones this change targeted, and otherwise holds at `inProgress` and names the outstanding ones — a story can be in scope for several changes, and completing it on the first one to touch it overstates delivery, which is worse than leaving it open because nothing later corrects it. Both writes are made silently and reported rather than prompted (the failure being fixed is stories rotting through inaction, so a confirmation is one more place for the write not to happen), both are forward-only so a `completed` story being extended is never dragged backwards, and neither can fail the stage it runs in.

### Fixed

- **A change promoted from a ticket records where it came from.** The origin was never an output of intake — the word appeared nowhere in `defprod-change-tracker`, whose `fetch` contract named only title, url and intent material, and its one mention in `defprod-change` tied it to `source: external`. So work tracked in a team's own backlog (internal, carrying an origin — the normal case) read as work that should have none, and the promotion recorded the change key on the ticket while the change recorded nothing. `fetch` now returns `origin: { system, ref, url }` independently of `source`, Step 3 separates the two questions they answer, and Step 4 confirms the link points both ways after the write-back — at that boundary specifically, because a shipped change is frozen and the repair window closes before anyone notices.

See [v1.19.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.19.1) for the full body.

## [1.19.0] — 2026-08-13

### Added

- **The stage driver is reported, so a change record can finally answer what oversight it *received*.** The six change-stage skills pass `driver` when they stamp — `agent` in autonomous mode, `human` in interactive mode, the inverse of the driver-to-mode translation that got them there. The field has been on the server for a while with nothing writing it, so every stage read "not reported" and the record could only describe the oversight a change was *selected* for. First report wins, the value is never inferred from configuration, and a stamp refused by an older server is retried without the field rather than failing the stage. Nothing is backfilled: stages already stamped keep reading "not reported", because re-deriving a driver from the pipeline would fabricate the fact the comparison exists to expose.

### Changed

- **A change is driven by the pipeline its risk category selected, where its repository grants that authority.** The orchestrator's stage loop takes its driver map from the change's own `effectivePipeline` rather than resolving the product's configuration itself, and reports `effectivePipelineSource` — the confirmation, the current category, or the configuration. An older server that lacks the field falls back to the previous behaviour. The per-run driver overlay is unchanged and still sits on top, so `--auto` is autonomous whatever the category selected.
- **Every observe-only instruction is gone.** The skills no longer assert that risk selects nothing: whether it does is a repository decision the server resolves and reports. A rise at the `design` or `code` boundary now genuinely tightens a run where authority has been granted, and still only names the stricter pipeline where it has not. A repository that has granted no authority behaves exactly as it did in v1.18.0.

See [v1.19.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.19.0) for the full body.

## [1.18.0] — 2026-08-10

### Added

- **A third landing shape — local-merge trunk flow — and the rule that the trunk is never rebased.** `defprod-change-land` documented only Branch/PR flow and Trunk flow ("commit on the default branch"), so a repo that keeps a branch per change, merges it locally into the trunk and pushes from there had no procedure at all and improvised its integration of a diverged trunk. One such improvisation rebased the trunk, which rewrites the commits every outstanding change branch was cut from — merging any of them then re-attaches the originals beside their rewritten copies and the trunk carries each commit twice under two hashes. The failure is silent: it does not fail the land, it surfaces later as double-counted commits in release notes. Integration is now fast-forward, falling back to a merge commit, and the new section carries a portable pre-merge check (`git cherry main HEAD`), the recovery path when it objects — rebase *your branch*, never the trunk — and the caveat that patch-id comparison cannot see a copy altered by conflict resolution.

See [v1.18.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.18.0) for the full body.

## [1.17.1] — 2026-08-09

### Fixed

- **A change stage run standalone no longer skips the installation's pipeline policy.** The six change-stage skills read `SKILL.local.md` from their own directory, but policy for the *whole* pipeline is recorded with the orchestrator (`defprod-change/SKILL.local.md`) — so invoking a stage directly (`/defprod-change-code` rather than `/defprod-change`) silently skipped it. The stage skills advertise standalone use, so this was a supported path, not misuse. It bit hardest on anything the installation binds to a change for its lifetime — a worktree or environment claimed for it, an isolated database, a running session — because those are claimed and released by orchestrator-level policy, leaving the claim behind after the change had shipped. Every stage skill now reads the orchestrator's local file as well.
- **The land stage no longer instructs the wrong action on the worktree pin.** Step 4 said to *delete* `.defprod/change` on hand-off. Where tooling wrote that pin, deleting the file half-releases: the pin goes, the rest of the claim stays, and the next change finds the environment still held. Step 4 now says to clear the pin through whatever owns its lifecycle, and names where an installation records that it does.

## [1.17.0] — 2026-08-09

### Added

- **Pipeline confirmation at the `accept` boundary — the missing third of the risk rail.** `defprod-change/SKILL.md` now freezes onto the change, in full, the pipeline its risk category selected, via the new `confirmChangePipeline` RPC. This closes the gap that shipped with v1.15.0: that release specified *assess → report → confirm*, but only the first two thirds could be built, because nothing in the product could write `confirmedPipeline` and `patchChange` refuses it by design. The record is deliberately self-contained rather than a pointer at configuration, so it still answers *"what oversight did this change receive?"* after the repo's pipeline has been edited. As with scoring, the category is derived and never supplied — the server reads it from the change's own assessment — so a caller cannot confirm lighter oversight than the evidence earned.
- **Auto-confirmed bands cost no human touchpoint.** Where a repo declares a band it confirms automatically (`low` unless it says otherwise), `assessChangeRisk` performs the confirmation itself and the orchestrator reports it rather than calling again — a second call would add a duplicate entry for a confirmation that did not change. This is what keeps a routine change free of a pipeline-confirmation prompt under `changeTrackingScope: all`, where every piece of work carries a record.

### Changed

- **A category move now re-confirms, because the server invalidates.** Re-assessment at the `design` and `code` boundaries (v1.16.0) can land a change in a band the repo does not auto-confirm, and the server then **clears** the existing confirmation rather than leaving it standing — otherwise a change assessed `low`, auto-confirmed, then re-scored `high` would carry a record reading "low oversight confirmed" against high-risk work. The orchestrator's rise branch therefore re-confirms, which is what makes v1.16.0's *"re-selection is forced"* concrete instead of purely narrative.
- **Confirmation is where a human sees the oversight level.** Consent follows the driver as elsewhere: with a human in the loop — including under `--auto`, which preserves the `accept` gate — the pipeline is presented and confirmed before it is recorded; under `--auto-all` it is confirmed unprompted. Combined with auto-confirmed low bands, a human is asked only when a change is genuinely risky.

Still **observe-only**: a confirmed pipeline records what the category *selected* and changes nothing about how the change is actually driven. Confirming and applying are separate, and only the first exists today. If confirmation is unavailable (flag off, older server) the orchestrator notes it and continues — it never blocks change work.

## [1.16.0] — 2026-08-09

### Added

- **Risk re-assessment at the `design` and `code` boundaries.** `defprod-change/SKILL.md` now re-scores the change at the end of `design` (scope and approach known) and at the end of `code` — the point the diff exists and the rubric's lookups can finally run for real, the `accept`-time score being the least-informed one a change ever gets. `accept`-time evidence is rewritten rather than carried forward, and the overlay can switch from `core` to `dbm` once a migration is known to be in play, which is where the write-set and side-effect declarations become required. Application is a one-way **ratchet on the band**: a risen category forces the stricter pipeline and is announced, while a fallen one is only ever proposed to a human and is recorded-and-ignored under `--auto` / `--auto-all`. Still observe-only, so both branches are reports today. Re-assessment lives in the orchestrator rather than the stage skills, so it survives a repo substituting its own stage skill and cannot double-score; a stage skill invoked standalone does not re-assess.

See [v1.16.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.16.0) for the full body.

## [1.15.0] — 2026-08-09

### Added

- **Risk assessment in the change orchestrator, at the `accept` boundary.** `defprod-change/SKILL.md` gains a step that scores each new change on severity / occurrence / detection with per-axis evidence via `assessChangeRisk`, then reports the risk category the server derives from that vector alongside the pipeline that category *would* select. It is **observe-only**: the run continues under the pipeline actually in force, so the category is recorded and read rather than applied. Assessment is an activity *within* `accept`, never a pipeline stage — as a stage, every later re-score would be a backward jump that wiped the recorded stamps of design, define, code and everything after them. The agent scores and the server resolves: `category` is not an input, and supplying one is rejected. If assessment is unavailable (flag off, older server, insufficient scope) the orchestrator notes it and continues — it never blocks change work.

### Changed

- **The risk category sets the design-depth floor.** `defprod-change-design/SKILL.md` now floors a `medium` or `high` change at walk-the-decisions, replacing the hand-maintained trigger list, which is retained as the fallback for changes carrying no assessment. Risk and depth remain orthogonal, so the category sets only the floor; the cosmetic / global-rule-regression ceiling is unaffected by it.

See [v1.15.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.15.0) for the full body.

## [1.14.0] — 2026-07-29

### Changed

- **Change-key qualification now covers commit prose, PR text, and tracker write-backs — gated on repo cardinality.** Product-qualified change keys (`<product-slug>/CHG-NN`) previously covered only the commit trailer (v1.7.0) and the branch name (v1.13.0); every other human-readable rendering still fell back to a bare `CHG-NN`, which is ambiguous in a multi-product monorepo. `defprod-change/SKILL.md` now determines whether a repo hosts one product or several as part of its Step 1 resolution, states the qualification rule once, and persists it as `multiProduct` in the `.defprod/change` pin. `defprod-change-land` (commit subject/body, PR title/body), `defprod-change-tracker` (link/close write-backs), and `defprod-change-design` (recorded design text) all render qualified in a multi-product repo and bare in a single-product one. The commit trailer and branch name are unchanged — still unconditionally qualified whenever a product resolves, regardless of cardinality.

See [v1.14.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.14.0) for the full body.

## [1.13.0] — 2026-07-23

### Changed

- **Product-qualified change branches.** The change workflow now creates branches as `chg/<product-slug>/CHG-NN-<slug>`, so the branch tail matches the `Change: <slug>/CHG-NN` commit trailer and names its product at a glance in a multi-product monorepo. Every stage skill's context resolution accepts both the new nested form and the legacy `chg/CHG-NN-*`; the land-stage consistency guards were updated to match. Pairs with `@defprod/scripts` v1.4.0.

See [v1.13.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.13.0) for the full body.

## [1.12.0] — 2026-07-17

### Added

- **`defprod-onboard-product` guide-UI progress tracking.** New *Progress tracking* section patches `onboardingProgress.completedSteps` (the `ProductOnboardingStep` enum) after each phase, idempotently signalling workflow progress to the guide UI.
- Phase 4 now emits a full product-level **Validation Report** (four categorised discrepancy tables); Phase 5 gains a medium-depth architecture tree example and element-type list.

### Changed

- `defprod-onboard-product` Phase 1b honours partial-mapping include/exclude paths and follows shared libraries for context only; Phase 2 orders areas by importance (`order` field); brief persona/requirement field shapes corrected to match the Brief schema. (Merges the last monorepo-side fork of this skill into canonical.)

See [v1.12.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.12.0) for the full body.

## [1.11.1] — 2026-07-17

### Fixed

- `defprod-create-definition` now lists the required `positioning` field (market category, differentiation, competitive context) in the Phase 2 brief population step — it was previously omitted, leaving new definitions missing a required Brief field.

See [v1.11.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.11.1) for the full body.

## [1.11.0] — 2026-07-17

### Added

- **Per-run driver overrides for `/defprod-change`.** Steer who drives each pipeline stage for a single run without editing the product's pipeline config: `--auto` (skill-backed stages → `agent`), `--auto-all` (also auto-confirms intent + `accept` gate), `--interactive` (→ `human`), and fine-grained `<stage>=<driver>` pairs (combinable, explicit pairs win). The resolved overlay is echoed at run start, persisted in `.defprod/change` as `driverOverrides` (survives a CI/CD-handoff → resume), and re-applied each loop iteration — never written back to the product config. The `/defprod-implement-feature` and `/defprod-fix-bug` shims forward override args verbatim.

See [v1.11.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.11.0) for the full body.

## [1.10.0] — 2026-07-17

### Changed

- **Concurrency-safe change sessions.** The `.defprod/change` pin is now a lock: `defprod-change` refuses to claim a worktree already pinned to a different *active* change (override with `--force`), so two sessions can't silently share one tree. As a mid-stage backstop, `defprod-change-land` re-validates branch/pin consistency before committing and aborts on mismatch — preventing a commit from landing on the wrong branch when the tree drifts underneath a running stage.

See [v1.10.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.10.0) for the full body.

## [1.9.1] — 2026-07-16

### Fixed

- `defprod-untracked-change` Land step now cites `[skip ci]` instead of `[skip cd]`, matching the convention adopted across the toolchain. Documentation-only; no behavioural change.

See [v1.9.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.9.1) for the full body.

## [1.9.0] — 2026-07-05

### Added

- **Local skill customization via `SKILL.local.md`.** Every shipped `SKILL.md` now points to an optional `SKILL.local.md` companion in the same directory; the agent reads it and folds it in, with local content taking precedence on conflict. This lets you customize a skill **without editing (and freezing) the shipped file** — the shipped `SKILL.md` stays pristine and keeps receiving updates, while `SKILL.local.md` is never touched by `install`/`update` and never enters the lock. Both commands report which installed skills have one, and `verify` asserts every shipped skill carries the pointer. See the "Customizing a skill locally" section of the README.

See [v1.9.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.9.0) for the full body.

## [1.8.0] — 2026-07-04

### Changed

- `defprod-change-review` now reviews against a fuller, still repo-agnostic set of lenses — **correctness & regressions** (incl. silent behaviour changes for existing callers: return shape/nullability, breaking contract/response shapes), **error handling & resilience**, **security** (authz/access-scoping, multi-tenant isolation, input validation, secrets, injection), **test coverage** (report gaps as findings), **scope fidelity**, and **conventions & standards** (incl. type-safety escape hatches a typechecker won't flag). Context-gathering gains a **callers & tests** step and a **known-traps** prompt (consult a repo's own recurring-pitfalls docs). Findings now carry a **severity** (blocking / important / minor) and a `file:line` / what / why / fix shape, orthogonal to the existing confidence pass; the stage finishes when no blocking or important finding is unresolved. No new host-specific tooling — the skill stays self-sufficient and portable.

See [v1.8.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.8.0) for the full body.

## [1.7.0] — 2026-07-03

### Added

- Product-scoped change selection for monorepos. `defprod-change` resolves the target product via the repo↔product linkage (`.defprod/defprod.json` `repoId` → products by `repoId` → `repoPackagePath` → changed-files' route/area → ask), keeping a single `productId` as the single-product fast path.

### Changed

- `defprod-change-land` writes the product-scoped commit trailer `Change: <product-slug>/CHG-NN` (was `Change: CHG-NN`); the `.defprod/change` pin now carries `productSlug`. All stage skills still tolerate the legacy bare `Change: CHG-NN` on existing history. Requires `@defprod/scripts` ≥ 1.3.0 to resolve the slug in CI. Builds on DefProd CORE-42.

See [v1.7.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.7.0) for the full body.

## [1.6.1] — 2026-06-16

### Changed

- `defprod-change-review` is now self-sufficient and agent-portable: removed the deference to a host-specific review command (e.g. `/code-review`) as its primary path, so the same review runs on any host. Added a context-gathering step (repo rules + git history/blame) and a single-pass confidence-scoring step (score each finding 0–100, discard below 80) to ground findings and cut false positives.

See [v1.6.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.6.1) for the full body.

## [1.6.0] — 2026-06-14

### Added

- `defprod-untracked-change` — the front door for *recordless* work (ADR0004): quality-gated (code/test/review/land, reusing the stage skills context-free) but with no change record, no stamping, and no `Change:` trailer. Escalates to `defprod-change` the moment a design decision, a definition change, or a trackable decision appears.

### Changed

- `defprod-change-land` honours the stage's pipeline `driver` for merge/push consent: an `agent`/`autonomous` stage proceeds without prompting (the driver config is the standing consent); a `human`/`interactive` stage confirms first. Replaces the blanket consent prompt that overrode the `agent` driver.

### Fixed

- The `.defprod/change` change-context carrier is now self-healing: every stage skill validates a resolved carrier and treats a shipped/cancelled pin as no-context (deleting it); `defprod-change-land` clears the pin at hand-off; the orchestrator clears it on cancel and overwrites a stale pin. Stale pins no longer trip later runs.

See [v1.6.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.6.0) for the full body.

## [1.5.0] — 2026-06-13

### Added

- `defprod-exhaustive-discussion` — a structured, high-rigor design review that walks each branch of a design decision tree in dependency order. The `defprod-change-design` stage escalates to it for large or ambiguous changes.

### Changed

- All change stage skills (`design`, `define`, `code`, `test`, `review`, `land`) gain an explicit `autonomous` / `interactive` execution mode derived from the stage's pipeline driver.
- `defprod-change-land` stamps the `merge`/`push` stage start before the operation and finish after it succeeds (both sides), superseding the finish-only shortcut.

See [v1.5.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.5.0) for the full body.

## [1.4.0] — 2026-06-13

### Added

- The change workflow: `defprod-change` (end-to-end orchestrator with driver-gated stage loop), six self-stamping stage skills (`defprod-change-design/define/code/test/review/land`), and the user-owned `defprod-change-tracker` adapter template (fetch/link/close; installer never overwrites local edits). Requires a DefProd server with change records (Lifecycle v2).
- `defprod-realize-product-from-template` — realize a new product from a DefProd template end-to-end: copy the template's definition, scaffold a working codebase from the template's linked starter Git repo (running its `bootstrapCommand`), onboard and link the new repo, and verify it builds. Degrades to a definition-only copy when the template has no starter repo bound.

### Changed

- `defprod-implement-feature` and `defprod-fix-bug` are now thin shims that invoke `/defprod-change` with the type preset; their former phase content lives in the stage skills.

See [v1.4.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.4.0) for the full body.

## [1.3.1] — 2026-05-26

### Added

- Installer auto-prunes retired skill directories on `update`. Uses an explicit `retired-skills.json` list (never wildcard); pristine-check matches each file's hash against `known-shipped.json` before deleting. Locally-modified retired skills are kept and reported.
- `install` now warns if retired skill directories are present locally (no deletion at install time).
- `CHANGELOG.md` ships in the npm tarball; README links to it.

### Changed

- `npx @defprod/skills update` output gains a `pruned <N>` count and a separate "retired skills" section.

See [v1.3.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.3.1) for the full body.

## [1.3.0] — 2026-05-26

### Added

- New `defprod-create-area-tests` dispatcher skill — surface-aware: walks every story in an area, groups by `surface` (explicit or inferred), and invokes the matching per-surface sibling for each group.
- Granularity contract and decomposition pass in `defprod-create-area-stories` (Phase 2c variant matrix, Phase 2d decomposition for Add-more mode, Phase 3.0 contract, coarse-title / matrix-row-uncovered lint).

### Changed

- The four per-surface test-creation skills now filter their area's stories by effective `UserStory.surface` (explicit value, or inferred from story-key prefix per [CORE-38](https://github.com/defprod1/defprod/commit/436813bb)). Each skill tags inference-routed stories in its Phase 5c coverage summary so users can decide whether to backfill `surface`.
- Coverage summaries gain a `Surface` column and an "Out-of-scope stories" section so skipped surfaces are visible, not silent.

### Renamed (breaking — see [v1.3.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.3.0) for upgrade guidance)

- `defprod-create-area-tests` *(Playwright e2e)* → `defprod-create-ui-tests`. The old name is reused for the new dispatcher.
- `defprod-create-api-area-tests` → `defprod-create-api-tests`
- `defprod-create-mcp-area-tests` → `defprod-create-mcp-tests`
- `defprod-create-cli-area-tests` → `defprod-create-cli-tests`

## [1.2.5] — 2026-05-15

See [v1.2.5 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.2.5).

## [1.2.4] — 2026-04-22

See [v1.2.4 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.2.4) (auto-generated).

## [1.2.3] — 2026-04-22

See [v1.2.3 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.2.3) (auto-generated).

## [1.2.2] — 2026-04-22

See [v1.2.2 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.2.2) (auto-generated).

## [1.2.1] — 2026-04-17

See [v1.2.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.2.1) (auto-generated).

## [1.2.0] — 2026-04-12

See [v1.2.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.2.0) (auto-generated).

## [1.1.1] — 2026-04-12

See [v1.1.1 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.1.1) (auto-generated).

## [1.1.0] — 2026-04-05

See [v1.1.0 release notes](https://github.com/defprod1/defprod-skills/releases/tag/v1.1.0) (auto-generated).

## [1.0.0] — 2026-04-05

Initial public release.

[1.20.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.20.0
[1.19.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.19.1
[1.19.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.19.0
[1.18.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.18.0
[1.17.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.17.1
[1.16.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.16.0
[1.15.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.15.0
[1.14.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.14.0
[1.12.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.12.0
[1.11.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.11.1
[1.11.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.11.0
[1.10.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.10.0
[1.9.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.9.1
[1.9.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.9.0
[1.8.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.8.0
[1.7.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.7.0
[1.6.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.6.1
[1.6.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.6.0
[1.5.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.5.0
[1.4.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.4.0
[1.3.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.3.1
[1.3.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.3.0
[1.2.5]: https://github.com/defprod1/defprod-skills/releases/tag/v1.2.5
[1.2.4]: https://github.com/defprod1/defprod-skills/releases/tag/v1.2.4
[1.2.3]: https://github.com/defprod1/defprod-skills/releases/tag/v1.2.3
[1.2.2]: https://github.com/defprod1/defprod-skills/releases/tag/v1.2.2
[1.2.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.2.1
[1.2.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.2.0
[1.1.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.1.1
[1.1.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.1.0
[1.0.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.0.0
[1.20.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.20.1
[1.21.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.21.0
[1.22.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.22.0
[1.23.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.23.1
[1.23.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.23.0
[1.32.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.32.0
[1.31.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.31.0
[1.30.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.30.0
[1.29.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.29.0
[1.28.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.28.0
[1.27.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.27.0
[1.26.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.26.0
[1.25.1]: https://github.com/defprod1/defprod-skills/releases/tag/v1.25.1
[1.25.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.25.0
[1.24.0]: https://github.com/defprod1/defprod-skills/releases/tag/v1.24.0
