This case study records how a capability question — can an agent build Resource-based
components with `gda` and no Godot editor? — first produced two workarounds, why the
maintainer rejected them, and how a backtrace review found one root cause beneath three
separate gaps: no part of a headless workflow owns the engine's class index. It also
records how the review kept the fix from growing a freshness platform. The work happened
on 2026-10-02 at `gda` main
[`837ad47c4`](https://github.com/aigengame/godot-agent/commit/837ad47c4) with Godot
4.6.3-stable on macOS, and it produced
[milestone #18](https://github.com/aigengame/godot-agent/milestone/18) ("gda
resource-based components") with five issues.

The companion cases,
[[Case Study: Escaping a Symptom‐Patch Loop and Non‐Functional Requirement (NFR) Platformization]],
[[Case Study: Requirement Drift and Scope Inflation (PR 999 and PR 1002)]] and
[[Case Study: A Verified Fact Generalized into a Blanket Refusal (PR 1053)]], show loops
that ran on code or on claims. This case stopped before a loop started. Two workarounds
were on the table and nothing was merged. It shows what a backtrace review finds when it
runs early: the workarounds pointed at an older fix that addressed only the part of the
problem that `gda` could see.

## The actual user outcome

The maintainer brought a common Godot pattern, "Implementing behavior with Resource-based
components":

```gdscript
# attack_component.gd
class_name AttackComponent extends Resource
func attack(): print("Default attack")

# fire_attack.gd
class_name FireAttack extends AttackComponent
func attack(): print("Fire attack")

# enemy.gd
class_name Enemy extends CharacterBody2D
@export var attack_component: AttackComponent
func _ready() -> void: attack_component.attack()
```

The question was whether each step works through `gda` on a headless project, with no
editor, and in particular:

1. Create and save an `extends Resource` script as a resource (`.tres`).
2. Link that resource to a node through the `@export` typed with the project class.
3. Set **Local to Scene** or use `.duplicate()`, so that each enemy instance gets its own copy.

The outcome is a user path, not a command list: an agent on a fresh checkout writes the
scripts, creates the resources, links them, and gets an enemy that runs.

## The first answer and two workarounds

The first assessment built the pattern on a project the editor never opened and ran each
step:

| Step | Result | Gap |
| --- | --- | --- |
| 1. `resource create --type AttackComponent` | Works. ADR-0032's static fallback resolves the class from source. | — |
| 2a. A script typed `: AttackComponent` | `script attach` and `script validate` fail until an editor import pass writes `.godot/global_script_class_cache.cfg`. | GAP 1 |
| 2b. `node set --value res://attack_component.tres` | `unsupported_property_type`: assignment to a script `class_name`-typed property is deferred by ADR-0033. | GAP 2 |
| 3. `resource set --property resource_local_to_scene --value true` | Works. At runtime, two instances get distinct copies (true) or the same object (false). | — |
| 3, read side | `node get` and `scene get-exports` report the value as the string fallback `():<Resource#…>`, while `node set` echoed `{type, resource_path}`. | GAP 3 |

Two workarounds made steps 2a and 2b pass:

- **W1.** Run `gda resource import res://<any>.gd`. Import evidence reads a `.gd` as
  `missing`, so the command always runs the engine's project-wide pass, and the pass
  writes the class index. The asset then settles as `not_importable`.
- **W2.** Retype the export to `Resource` with `script set`, run `node set`, then retype
  it back.

The maintainer rejected both. Each could start a symptom-patch loop, and each had side
effects. They asked for the root cause, through a backtrace review, and for a reliable
system solution, with further exploration and experiments where needed.

The rejection was correct on the facts:

- W1 depends on a quirk, not on a contract. Nothing documents that importing a `.gd`
  refreshes the class index. A later fix to import evidence (a `.gd` is not an importable
  asset) would remove the remedy with no failing test, and `resource import` would own an
  index that its contract does not name.
- W2 rewrites the user's script twice, so the final file depends on two edits that
  reverse each other exactly. It also skips the check that ADR-0033 deferred instead of
  answering it.

## Tracing back

### The engine index has no owner in a headless workflow

The engine source at `4.6.3-stable` gives the facts that decide the design:

- Only the editor filesystem scan writes the index.
  `ScriptServer::save_global_classes` and `store_global_class_list` are not bound to
  scripts, and no non-editor code calls them.
- Every other engine process reads the index once, at startup
  (`ScriptServer::init_languages`).
- The GDScript analyzer resolves a global class name only through that list. So
  `var a: AttackComponent`, `extends AttackComponent` and `@export var c: AttackComponent`
  do not compile until a scan has written it.
- The command line has no scan-only flag. `--import` boots the editor importer path
  (`editor=true`, `cmdline_tool=true`, `wait_for_import=true`, `quit_after=1`), waits for
  the first scan, and exits. An export also waits for that scan.

GAP 1 is this fact. GAP 2 is a separate deferral that was tied to it. GAP 3 is unrelated
and is a defect of its own (see below).

### ADR-0032 fixed the part of the problem that gda could see

[ADR-0032](https://github.com/aigengame/godot-agent/blob/837ad47c4/docs/adr/0032-project-local-class-name-resolution-static-fallback.md)
came from #342 and dogfooding (#359, #360). `node add --type` and
`resource create --type` resolved a project `class_name` through
`ProjectSettings.get_global_class_list()`, which is empty on a project the editor never
opened. The ADR added a third tier: a static scan of the project's `.gd` sources, used
when the engine list misses.

That fixed `gda`'s own lookups. It did not, and could not, reach the engine compiler.
The review found the gap that remained: on a fresh clone,
`resource create --type FireAttack` (a class that extends another project class) still
fails, because instantiating the script compiles it.

The ADR rejected the option that would have reached the compiler, an editor scan
before the lookup, for three reasons:

1. It needs an editor launch shape that `gda` did not have.
2. It writes `.godot/` into the project as a side effect.
3. It is slow and fragile under headless and CI runs.

Two of the three premises have since become false in the codebase. `gda resource import`
(#668) and `gda export run` launch the editor importer path with `--path <project>`,
and both report the files they write (#839, #985). The third was measured (E1, E5 below): about
2.3–2.5 s on a small project, and an import error does not fail the pass. The rejection
also described an implicit scan before a lookup. That is not the same as a scan that the
caller runs on purpose.

The tier-3 walk then needed four corrections in six days. Each one moved `gda`'s copy
closer to the engine's own scan rules:

- #712 (2026-08-28): the boundary became the root cache path, not a directory name.
- #760 (2026-08-31): the boundary became the cache's filesystem identity.
- #804 (2026-09-02): the walk skips what the engine's scan skips, which reversed a trade
  that #712 had accepted.
- The #808 review (2026-09-02) recorded a second, unplanned reversal: the nested cache.

Each change was correct. Together they show the cost of a copy of an engine
responsibility: each engine rule that the copy does not have is a future counterexample.

ADR-0032 also judged one edge acceptable: "The known edge — a stale cache that resolves a
since-renamed class — stays consistent with today's behavior". E2 measured what that edge does. It is a
false success that writes a wrong file.

### ADR-0033's deferral depended on a resolver that it did not need

ADR-0033 deferred assigning a resource to a script `class_name`-typed property and tied
the deferral to the ADR-0032 resolver. E3 showed that the engine already makes the
decision: the property's typed member accepts a matching class and its subclasses, and
rejects other values. No `gda` resolver is involved.

## The experiments

Each experiment named the result that would disprove its assumption before it ran. All
ran on Godot 4.6.3-stable, macOS, with `gda` main `837ad47c4` where `gda` was used.

| # | Question | Result |
| --- | --- | --- |
| E1 | What does `--path <project> --import` write, and how long does it take? | About 2.3–2.5 s on an 8-file project. Pass 1 creates a `.uid` for each `.gd` and `.gdshader`, a `.import` for the SVG, and the `.godot/` tree. `project.godot` is unchanged. A pass with no source change writes nothing outside `.godot/`. A pass after a new script creates only that script's `.uid` outside `.godot/`. Every pass rewrites or touches files in `.godot/`. |
| E2 | What does a stale index do? | After a rename (`AttackComponent` → `AttackComp`) with no scan, `resource create --type AttackComponent` reports success and writes `script_class="AttackComp"`: a false success. `script validate` reports scripts that still use the old name as valid. One pass fixes both. |
| E3 | Can the engine decide a `class_name`-typed assignment? | The property entry is `type=OBJECT, hint=RESOURCE_TYPE, hint_string=AttackComponent, class_name=AttackComponent`, and `ClassDB.class_exists("AttackComponent")` is false. `set()` then a read back keeps `AttackComponent` and `FireAttack` and rejects a plain `Resource` and an unrelated class. A walk of the script chain agrees. |
| E4 | What does a fresh clone report today? | `node set` reports `unknown_property`, and `resource create --type FireAttack` reports `uninstantiable_script` ("no longer compiles"). Neither names the cause. `scene preflight` correctly reports `started=false`. |
| E5 | Does an import error fail the pass? | With a corrupt PNG and a script that does not compile, `--import` exits 0 with three `ERROR` lines and still writes the index, the broken script's class included. |
| E6 | What project code does the pass run? | The `_init` of `@tool` autoloads and the `_enter_tree` of enabled editor plugins, besides importer code. Plain autoloads do not run. CONTEXT.md says the import pass runs "WITHOUT the autoloads", which is incomplete. |
| E7 | Can a gda-written index replace the scan? | Yes: with a hand-written one-entry cache, validation passes. Feasible, but see the rejected options. |
| E8 | Can file timestamps tell when the index is stale? | Not reliably. Right after a clean first pass, the project root directory is newer than the index. After the second pass nothing is newer. Deleting `sub/sub_thing.gd` makes only `sub/` newer. |
| E9 | What does the engine say for each index state? | Missing index: `Could not find base class "AttackComponent"` and `Could not find type "AttackComponent" in the current scope`. A class added after the scan: `Could not find type "Late"`. A class deleted after the scan: `Could not parse global class "AttackComponent" from "res://attack_component.gd"` and `Could not resolve super class "AttackComponent"`. A rename where references keep the old name compiles with no error. |
| D3 | Can a validate process see that its verdict used a stale entry? | Yes. See [Revisiting D3](#revisiting-d3-close-the-harm-not-the-state). |
| GAP 3 | Why does the read side lose the reference? | `node get` and `scene get-exports` instantiate the packed scene with no edit state, so the engine makes a path-less copy of a local-to-scene resource. With `GEN_EDIT_STATE_MAIN`: `edit_state=0 path=''`, `edit_state=2 path='res://attack_component.tres'`. The scene store already uses that edit state for its mutations. |

## Root cause

In a headless workflow, nothing owns the engine-derived class index. The editor scan is
its only writer. `gda` copied the part it needed for its own lookups (ADR-0032 tier 3),
so the missing owner was visible only where `gda` could not copy it: the engine
compiler. Each symptom then got its own local treatment — a static scan, alignment
amendments, a deferral tied to the resolver, and in this session two workarounds —
while the owner stayed missing.

```text
editor scan is the index's only writer
  -> headless project has no index
  -> gda copies the lookup it needs (tier 3)
  -> the copy needs alignment with the engine's walk (#712, #760, #804, #808)
  -> the compiler still has no index (GAP 1); a stale index writes wrong files (E2)
  -> a related check is deferred on the copy (ADR-0033, GAP 2)
  -> workarounds proposed: a quirk (W1), a double edit (W2)
  -> backtrace review: give the engine scan an explicit, caller-run owner
```

GAP 3 is not part of this chain. It is a defect against a published promise: the set echo
description says the reference projection is "the same shape a subsequent get reads
back".

## The options

Accepted:

- **S1. An explicit project scan.** `gda project scan` runs the engine's own pass through
  the shared Headless launch, reports the files the pass created and rewrote (the
  `export run` mutation model), and reports the classes as the engine holds them. The
  engine stays the only writer of the index.
- **S2. One-seam failure diagnosis.** When a headless op fails, one CLI-side seam reads the
  engine's own class-resolution errors (E9). It adds one exact fact, whether the index file
  is absent, and names the unresolved classes and the scan.
- **S3. The engine decides `class_name`-typed assignment** (E3). ADR-0033 gets a dated
  Outcome note, and the dependency on the resolver goes.
- **S4. A post-check where a stale index would write.** `node add --type` and
  `resource create --type` confirm that the loaded script's global name equals the
  requested name, and refuse with nothing written on a mismatch.

Rejected:

- **A gda-generated index (P2).** Feasible (E7), but it makes a second authority beside the
  engine scan. Each entry's base type comes from a recursive computation with five branches
  (`GDScriptLanguage::_get_global_class_name`), and `gda` would copy and track it.
- **An automatic scan inside read or write commands.** It adds side effects to commands
  that do not name them, and it needs a freshness rule to avoid a scan on every call.
- **Extending tier 3** to more call sites. It is the copy that needed four corrections, and
  it still cannot reach the compiler.
- **W1 and W2**, for the reasons above.

## The decisions

The maintainer decided on 2026-10-02:

- **D1.** The command is `gda project scan`, in the existing `project` group, which
  already holds whole-project operations.
- **D2.** Retiring ADR-0032's tier 3 is deferred until a requirement change.
- **D3.** Reporting index freshness on successful `script validate`, `scene validate` and
  `scene preflight` results is deferred until a requirement change. (Revised the same
  day: see [Revisiting D3](#revisiting-d3-close-the-harm-not-the-state).)
- **D4.** File the work as issues, merged as far as possible, in a new milestone whose
  goal is the Resource-component workflow; record risks and unverified items as a
  `needs-triage` issue, and record out-of-scope findings as issues.

## Keeping the scan on demand

The first draft of S2 had a freshness predicate: compare file timestamps with the index,
as the engine's own `_scan_fs_changes` does. The maintainer's amendment stopped it (translated from the original Chinese):

> The rule "do not compare only modification times" needs special care: it can easily
> grow into an NFR platform feature. Build a minimal and effective scan-update strategy,
> for example on-demand scans, and run further experiments if needed.

The concern was correct, and E8 and E9 supplied the evidence:

- A plain timestamp rule gives false results. E8 shows that a rule over directory
  timestamps reports "stale" right after a clean pass, and that a deletion changes only
  its own directory's timestamp, so a rule over file timestamps alone does not see it.
  Each correction (ignore the root, walk the directories, keep a
  snapshot, write a stamp file) adds state that `gda` must own and keep aligned with the
  engine. This is the same pattern as the tier-3 walk.
- The engine already reports the states that matter (E9). Missing, added and deleted
  classes all fail with an engine message that names the class. The one stale state that
  compiles, a rename where references keep the old name, matters to `gda` only where a
  stale resolution leads to a write, and S4 checks exactly that.

The strategy is therefore:

- The caller runs `gda project scan` on a fresh checkout or a never-opened project, and
  after it adds, renames or deletes a `class_name` script. `--help`, the command catalog
  and one SKILL line state this rule.
- `gda` never scans implicitly and keeps no freshness state: no timestamp predicate, no
  snapshot, no stamp file, no parse of the index file.
- On failure, S2 adds the remedy from the engine's own words and one exact fact. The
  message is definitive when the index is absent and conditional when it is present.
- S4 refuses the one false write.

As first filed, the strategy left one residual open: after a rename, `script validate`
could still report old-name references as valid until the caller scans. That was D3,
deferred. The next section records how it was closed the same day.

### Revisiting D3: close the harm, not the state

The maintainer asked whether the D3 residual could be fixed at its root within the
milestone, and whether other modules needed coordination. The answer depended on one
assumption: can a validate process tell, without freshness tracking, that its verdict
used a stale index entry? One more experiment answered it, on the renamed project from
E9 and on a copy scanned after the rename as a control:

```text
renamed, not scanned:
  load res://enemy.gd ok=true, load res://fire_attack.gd ok=true
  entry AttackComponent -> res://attack_component.gd
    cached before the compile: false, after: true, get_global_name(): AttackComp
control, scanned after the rename:
  load res://enemy.gd ok=false, load res://fire_attack.gd ok=false
  Could not find type "AttackComponent" in the current scope.
```

The compile itself loads the script behind each index entry that it uses, and the loaded
script reports the name it declares now. So the verdict can be checked with the S4
predicate — does the script at the entry's path still declare the entry's class? — over
the entries already loaded in the process. This does not predict staleness, keeps no
state, adds no compile, and runs no extra project code.

The maintainer approved the revision:

- `script validate` and `scene validate` apply the predicate after their compile and report
  invalid on a mismatch. A valid verdict states readiness, and the next pass (a scan, the
  `resource import` engine pass, `export run` or the editor) makes such a project fail.
- `scene preflight` does not change. With the stale index the scene does start, and
  `started` reports that runtime fact.
- The work joins #1073, because S4 and the validation use share one predicate and one
  code.

The question about coordination found three points, all inside the milestone:

- **One predicate, one issue.** Writes and validation use the same check, so they belong
  to the same change.
- **The failure seam's channels.** `project scan`, the `resource import` engine pass and
  `export run` run the pass themselves. After it, a class-resolution error is a real
  source error, and "run `gda project scan`" would be wrong advice. The seam covers only
  the sentinel operations and `gda script run`. This was a gap in #1073 as first filed.
- **The other writers of the index.** The `resource import` engine pass and `export run`
  rewrite the index as a side effect, so either can change a later validate verdict. The
  glossary term for the scan says so.

The engine APIs behind the predicate were measured on 4.6.3 only. #1077 carries their
check on 4.4 and 4.5.

The review of the five issues (2026-10-02) found one limit of the predicate as first
written. The engine sets a script's declared name only when its compile succeeds, so a
`class_name` script that does not compile declares no name, and the predicate would call
its entry stale. A scan writes the same entry again, so the advice to scan would never
clear. The predicate therefore applies only to a script that compiled; a script that does
not compile keeps its compile error. The same review moved the correction of what the
engine import pass runs from #1076 into #1073, so that the glossary never states two
contradictory facts about one pass.

## Outcome

[Milestone #18](https://github.com/aigengame/godot-agent/milestone/18), "gda
resource-based components":

| Issue | Scope | Order |
| --- | --- | --- |
| [#1073](https://github.com/aigengame/godot-agent/issues/1073) Project scan: own the engine class index in a headless workflow | S1, S2, S4; the stale-entry check in validate (D3, revised); the E6 correction (moved from #1076); ADR-0032 Outcome note; CONTEXT, catalog, SKILL, READMEs | First |
| [#1074](https://github.com/aigengame/godot-agent/issues/1074) Read a local-to-scene resource back as its stored reference | GAP 3 | Any time |
| [#1075](https://github.com/aigengame/godot-agent/issues/1075) Assign a Resource to a script class_name-typed export | S3; ADR-0033 Outcome note; the milestone's tracer e2e | After #1073 |
| [#1076](https://github.com/aigengame/godot-agent/issues/1076) Project-code execution surface: measure export run and align the texts | Measure `export run`; align the other texts | Last |
| [#1077](https://github.com/aigengame/godot-agent/issues/1077) Project scan: unverified cost and platform behavior | `needs-triage`: large-project cost, Windows, engine versions 4.4 and 4.5 | Last |

The tracer e2e in #1075 runs the whole user path on a project the editor never opened:
scripts, `project scan`, `resource create`, `node set` with a base class and a subclass,
`resource_local_to_scene`, `scene preflight`, and a runtime check of distinct and shared
instances.

## Review heuristics from this case

### Ask who owns an engine artifact before copying its logic

A `gda` fallback that reproduces engine logic fixes `gda`'s own reads. The engine's other
readers still see the missing artifact. Before a copy, find the engine's writer and ask
whether `gda` can run it on purpose.

### Re-check a rejected option when its premises change

ADR-0032 rejected the engine scan for reasons that were true when it was written. Later
work (#668, #839) made two of them false. A rejection is a dated judgment. When a later
change removes its premises, the option is open again.

### Measure an edge before accepting it

"A stale cache that resolves a since-renamed class" read as harmless in prose. Measured,
it is a false success that writes a wrong class name. An accepted edge needs its
consequence observed, not only described.

### A workaround that depends on a quirk is a hidden contract

W1 worked because import evidence reads a `.gd` as `missing`. A remedy that depends on
an accident makes that accident load-bearing, and the code that owns it does not know.

### Prefer the engine's own diagnosis to a gda freshness rule

When the engine already reports a state in its own words, read those words at one seam.
A predicate that tries to predict the same state adds state, alignment work and false
results.

### Close the harm of a residual before you track its state

The D3 residual looked like a freshness problem, which would have needed a freshness
mechanism. The harm was narrower: one false verdict. The operation already had the facts
that decide it — the entries it loaded and the names the engine compiled — so an exact
check closed the harm, and no state was added.

### Separate the capability from its quality attributes

The capability was "a headless project has a class index". Freshness tracking was a
quality attribute that nobody required. Building the capability with the smallest rule
that keeps it correct (the caller scans, `gda` refuses the false write) kept the NFR out.

## A practical recovery procedure

1. When a workaround appears, stop before adopting it. State the user outcome and what
   the workaround depends on.
2. Find the owner of each artifact that the failing step reads. For an engine artifact,
   read the engine source for its writers and readers.
3. Trace the earlier decisions in the same area. Re-check each rejected option against
   the current code, and measure each edge that a decision accepted.
4. Run small experiments that can disprove each assumption. Record the version, the
   environment and the result that would disprove the assumption.
5. Choose the remedy that gives the artifact one owner. Reject copies and implicit
   triggers unless the evidence requires them.
6. Before adding a quality rule (freshness, compatibility, traceability), ask whether the
   engine or the user path already gives the signal. Keep the rule only where a false
   result would otherwise be written.
7. File the work by user outcome, with deferred decisions and unverified items recorded
   where the next reader will find them.

## Conclusion

The question was whether an agent can build Resource-based components without the
editor. The first answer found three gaps and offered two workarounds. The backtrace
review showed that two of the gaps came from one missing owner: the engine's class index
has no writer in a headless workflow, and `gda`'s earlier fix copied the index's lookup
instead of running its writer. The third gap was a separate read-side defect.

The durable result is small: one command that runs the engine's own scan when the caller
asks, one seam that turns the engine's own errors into a remedy, one check that refuses
the one false write and the one false valid verdict, and the removal of a deferral that the engine can already decide.
The maintainer's warning about freshness kept the fix from becoming a platform. The
general lesson is to find the owner of the artifact before patching the reader, and to
let the engine's existing signals do the work that a new `gda` rule would otherwise
take on.
