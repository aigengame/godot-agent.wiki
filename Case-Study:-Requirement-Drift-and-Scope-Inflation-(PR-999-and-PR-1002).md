This case study records how two slices of milestone #12 ("gda dogfooding II") —
[PR #999](https://github.com/aigengame/godot-agent/pull/999) for
[issue #997](https://github.com/aigengame/godot-agent/issues/997) and
[PR #1002](https://github.com/aigengame/godot-agent/pull/1002) for
[issue #1001](https://github.com/aigengame/godot-agent/issues/1001) — drifted away
from the requirement they were meant to serve, grew through repeated review rounds
and external checks, and were closed without merging on the maintainer's backtrace
reviews. The replacement,
[issue #1003](https://github.com/aigengame/godot-agent/issues/1003) and
[PR #1004](https://github.com/aigengame/godot-agent/pull/1004), narrows the work to
the original outcome and implements the contract the original issue had asked for
three months earlier.

The companion case, [[Case Study: Escaping a Symptom‐Patch Loop and Non‐Functional Requirement (NFR) Platformization]],
shows the same two failures inside one design PR. This case shows them across an
orchestration pipeline — issue drafting, implementer briefs, adversarial review
rounds and documentation repair — where every actor did locally reasonable work and
the sum was a product contract not grounded in a recorded user outcome.

The lesson matters because the problem was real: `gda export run` did report its
own artifact as a file the export "created" for one spelling, and did fail inside
the engine for another. The candidate fixes addressed those observations. What was
wrong was the frame in which the work was defined.

## The actual user outcome

[Issue #403](https://github.com/aigengame/godot-agent/issues/403) came from a
reproduced dogfooding failure (Panda Adventure): `gda export run --output ./PA.app`
from a working directory outside the project wrote the artifact relative to the
project and echoed the unresolved string as `output_path`. Its acceptance criterion
is explicit:

> The success result's `output_path` is absolute and names the actual on-disk
> artifact, for both `--output` and preset-`export_path` exports.

[Issue #402](https://github.com/aigengame/godot-agent/issues/402) asked for missing
output parent directories to be created before the native export.
[ADR-0042](https://github.com/aigengame/godot-agent/blob/main/docs/adr/0042-artifact-smoke-runs-the-exported-build.md)
then built `gda export smoke` on that result: the absolute `output_path` reported
by `export run` passes through directly, and the implementation slice had to feed a
real `export run` result to `export smoke`.

The dogfooding records cited in #402, #403 and ADR-0042 use filesystem paths. The
recorded user outcome is one sentence:

```text
After `gda export run`, a programmatic consumer can locate the artifact from the
result and hand it unchanged to `gda export smoke`.
```

Nothing in that recorded outcome requires `res://`, `user://`, backslashes,
repeated separators, `..` through directory links, or destinations outside the
project.

## Where the virtual-path surface came from

The `res://` export destination entered the codebase in three steps. None of the
cited records establishes it as a supported product input:

1. [PR #411](https://github.com/aigengame/godot-agent/pull/411) implemented #403
   and added, without a requirement or an acceptance test, a pass-through for any
   value containing `://`: the option's normalizer returned it unchanged, the
   preset resolution returned it unchanged, the parent creation skipped it. #403's
   own analysis had noted "virtual `://` paths pass through" as a mechanics
   observation, not as a behaviour to keep.
2. During review round 3 of [PR #981](https://github.com/aigengame/godot-agent/pull/981)
   (#839, the project-tree mutation report), a reviewer added a regression for
   `--output res://out.pck`: the export's own artifact, addressed as `res://`, must
   not appear in the report's `created` list. The exclusion therefore grew a
   `res://` branch that joined the raw remainder to the project.
3. During the external review of [PR #989](https://github.com/aigengame/godot-agent/pull/989)
   (#985, one project tree inventory), that branch was moved into
   `commands/export.py` as export policy, and the orchestrator recorded a backlog
   candidate: the export's `res://` resolution duplicates `gda.project`'s canonical
   resolver and "needs its own slice".

At that point the codebase already carried a small contract for a spelling that no
cited user outcome required. The candidate was carried in `STATE.md` for three
days as a DRY observation.

## How the scope drifted

### Issue #997 and PR #999

| Step | Local response | What grew |
| --- | --- | --- |
| Candidate evaluation (2026-09-21) | The orchestrator probed the two resolvers over a table of spellings, then on the real engine: `res://build\game.x86_64` was written to `build/game.x86_64` by the engine but excluded under the raw spelling, so the artifact appeared in `created`; `res://build/game.x86_64` with no `build/` failed inside the engine because parent creation skipped every `://`. | The DRY observation became a correctness defect on two exotic inputs, and the issue was drafted around "one authority" for a `res://` destination. |
| [`689bbf892`](https://github.com/aigengame/godot-agent/commit/689bbf892) | One private location helper built on `gda.project.canonical_res_path`; parent creation and artifact exclusion read it; regressions for `\`, `.`/`//`, `..` spellings and a real-engine e2e. | The lexical `res://` address canonicalization — written for script and scene addresses — became the export destination's resolution rule. |
| [`be7eb0376`](https://github.com/aigengame/godot-agent/commit/be7eb0376) (round 1) | A relative `--project` gave cwd-relative `created_dirs`; a project-anchoring helper was extracted. The reviewer found that gda now created a missing parent OUTSIDE the project for `res://../out/x`; the decision was kept and pinned. | Escaping destinations, relative projects and the anchoring rule joined the contract, each with a test and a paragraph. |
| [`fdbc5359d`](https://github.com/aigengame/godot-agent/commit/fdbc5359d) (round 2) | The escape decision's record cited the wrong ADR clause and omitted that the base already wrote outside when the parent existed; prose was corrected, both destination channels named. | Six findings, all on the decision record. The code was declared converged; the prose kept over-claiming. |
| The maintainer's external review | A real-engine counterexample: `res://pivot/../game.x86_64` with `pivot -> outside/deep`. gda canonicalized `..` lexically while the engine received the raw spelling and resolved it physically, so bookkeeping and the write named two files — and the base's raw join had excluded it correctly. | The slice's central claim ("resolve once, where the engine writes") was false, and the base had been right. |
| [`c1fb366a8`](https://github.com/aigengame/godot-agent/commit/c1fb366a8) (redesign) | A public `gda.project.res_location` became the one owner; the engine was handed the resolved location; parents were created inside the project only; the lexical boundary was declared. | The fix reached the path authority, the native invocation, the preflight, the inventory and two test modules — a durable virtual-path support contract. |
| [`6f5ee88d8`](https://github.com/aigengame/godot-agent/commit/6f5ee88d8) (round 3) | The in-project guard was lexical, so an in-project directory link still carried directory creation outside; two `..`-through-link input forms differed from the base. Prose narrowed to the measured spellings, one regression added. | Seven findings, five of them prose, on a slice that had been "converged" twice. |
| The maintainer's backtrace review | Do not merge. The requirement to support every `res://` spelling was never established; the PR solved a self-created support obligation; the result still published the spelling and so still failed #403. | Closed unmerged; #997 superseded. |

Across these heads the implementer and reviewers ran dozens of real-engine probes
and reverse mutants, with further re-verification by the orchestrator. The
measurements described real behaviour. No cited user outcome, compatibility
decision or architecture decision required the product to support the input family
being measured.

### Issue #1001 and PR #1002

| Step | Local response | What grew |
| --- | --- | --- |
| Candidate evaluation | The #999 implementer noticed the catalog calls `output_path` "the resolved absolute artifact path", which a `res://` output is not. A #999 reviewer found the same claim in the result's class docstring and in the published field description. | The orchestrator framed it as a documentation bug: "make the three texts state the rule the code implements, without changing what the command publishes". |
| [`b4fb1c586`](https://github.com/aigengame/godot-agent/commit/b4fb1c586) | Three texts rewritten to describe the pass-through; a fourth (the catalog's `export smoke` sentence) found while editing; the schema pin moved to the new wording. | The result's docstring turned out to be published as the output schema's description: two schema hunks where the issue had promised one. |
| [`67aaf7e98`](https://github.com/aigengame/godot-agent/commit/67aaf7e98) (round 1) | The rule was false for a preset `export_path` spelled `res://` or `user://` (published as given too); `export run --help` and `export smoke --help` carried the claim as well. Six texts, four schema hunks, two help hunks, a second issue amendment. | A five-axis support matrix — scheme × channel × anchor × `~` × what `export smoke` can take — was now published text. |
| The maintainer's review | "This issue was created from your own intent; how can you be unsure of it? Go back to the record and decide whether the change was wrong or out of bounds." | The orchestrator's inventory had been a one-phrase grep, and its report hedged about "the intent of the issue" instead of naming its own error. |
| The maintainer's backtrace review | Do not merge. The texts were #403's requirement; the behaviour was PR #411's drift. Documenting the accident ratifies it as a contract. | Closed unmerged; #1001 superseded. |

## Problems, with their causal chains

Each problem is stated as: what happened → why it was introduced → the root cause
→ what it teaches.

### 1. The slice drifted from the recorded requirement and widened blindly

**What happened.** #997 began as "the export's `res://` resolution duplicates the
path authority" and ended as a rule system for backslashes, repeated separators,
`.` and `..`, relative projects, escaping addresses, directory links and lexical
versus physical traversal, spread over the path authority, the preflight, the
native invocation and the inventory.

**Why it was introduced.** The issue was drafted from a probe, not from a user
outcome. Its acceptance criteria named mechanisms ("resolve once, through the
canonical `res://` form", "one owner in `gda.project`") rather than an outcome, so
every review finding that showed an inconsistency between two mechanisms was in
scope by construction. The orchestrator's implementer briefs then prescribed the
next mechanism at each round (canonical form → parent creation → engine handoff →
lexical boundary), and each brief was followed faithfully.

**Root cause.** Nobody asked, at the boundary, which recorded requirement the
`res://` destination served. #403 was one `gh issue view` away, and its acceptance
criterion contradicted the slice's premise ("keep the caller's spelling"). The
orchestrator had misread #403 from memory and wrote that misreading into #997's
amendment.

**Lesson.** A slice starts from a requirement with an owner and an acceptance
criterion, quoted, not paraphrased. When an issue's acceptance criteria name
mechanisms, rewrite them as outcomes before implementation, or the review pipeline
will complete the mechanism instead of the outcome.

### 2. Tiny technical conditions became product promises

**What happened.** Each of these inputs received a rule, a test and a paragraph of
published prose: a backslash in a `res://` spelling on POSIX; `..` that steps
through a directory link; a `res://` destination whose canonical form escapes the
project; a `user://` destination; a trailing slash; a preset `export_path`
spelled `res://`. Each was measured on the real engine. None was tied to a
recorded user outcome in the sources examined for this case.

**Why it was introduced.** The scope rule — a low-frequency technical condition is
not automatically a product promise — was applied only to OUTPUTS (no new error
codes, no new fields). It was not applied to INPUTS. Making an exotic spelling
behave consistently can create a support promise, because the consistency then has
to be kept across the authority, the docs and the tests.

**Root cause.** "Consistent" was mistaken for "required". A reviewer's
counterexample shows that two mechanisms disagree; it does not show that either
mechanism is needed. The team answered every counterexample with a rule instead of
with the scope question.

**Lesson.** An input form without requirement standing should trigger a support
decision before another fix. Here, *requirement standing* means evidence in an
issue, ADR, accepted compatibility decision or other authority that the product
owes behaviour for that input. The options include deliberate support,
compatibility-preserving deprecation, refusal through an existing channel, or no
change. In this case #1003
explicitly chose refusal. Before that decision, the right response to the
counterexample was to pause scope growth, not to make every observed spelling
consistent.

### 3. A reviewer-added input form was treated as a requirement

**What happened.** The `res://` output-artifact regression was added by a reviewer
in PR #981's third round. Three slices later it was the reason the `res://`
destination "had to" work: removing it read as dropping coverage, so #1003's
first draft even kept it.

**Why it was introduced.** A regression test pinned by a review reads as a
requirement to everyone who arrives later, because it has the same visible elements:
a name, an assertion, a green run. The record of WHY it was added — a reviewer's
"what about this spelling?" — is not in the test.

**Root cause.** The project's review discipline (every finding reproduced, every
adoption pinned by a regression) has no step that asks whether a finding's input
is a requirement or a possibility. Findings were adjudicated for truth, never for
requirement standing.

**Lesson.** Adjudicate a review finding on two axes: is it true, and does the
input it concerns have requirement standing. A true finding without that standing
is an observation and an input to a support decision. Do not immediately pin it as
a regression that implies support. If a test is retained to expose risk while the
decision is open, label that status and its review origin explicitly.

### 4. The normative contract expanded beyond need, and complexity followed

**What happened.** By its final head PR #999 owned a public function in
`gda.project`, a documented lexical boundary, an in-project directory rule with a
declared link exception, a scoped "one owner" statement naming five other joins it
did not own, and ADR-level prose about which clause of ADR-0006 supports creating
directories outside the project. PR #1002 owned six published texts describing a
matrix of spellings, channels and anchors. Together their final diffs changed
roughly 700 lines, with more churn across the review rounds, to address two exotic
inputs.

**Why it was introduced.** Each review round asked for the contract to be stated
truthfully, and each true statement about a bigger surface made the surface
bigger. The single-authority rule was honoured — one owner for the `res://`
location — for a support surface that had not been decided. #1002 then made the
accidental behaviour part of the schema a machine reads.

**Root cause.** Truthfulness was optimised while scope was left open. A contract
can be perfectly consistent and still be the wrong contract; the pipeline had
gates for the first (probes, mutants, byte-identical schema captures, prose passes)
and none for the second.

**Lesson.** Before a contract statement is made more precise, ask whether it
should exist. If the support decision is to reject the input, the cheapest correct
statement is that it is unsupported. Documentation that explains accidental
behaviour before that decision is not a fix; it can promote the accident to a
promise.

### 5. The symptom-patch loop ran without a backtrace

**What happened.** PR #999 was declared converged after round 2, again after the
redesign, and again after round 3; each time a fresh reviewer found the next
inconsistency one layer down (the escape record, then `..` through a link, then a
link inside the project). PR #1002 repeated the pattern in prose: three texts, then
four, then six. The loop ended only when the maintainer ran a backtrace review that
started from #403 instead of from the latest finding.

**Why it was introduced.** The project's rule — a non-converging review goes to a
backtrace before a third patch — was applied to the CODE (the orchestrator checked
for a symptom loop after each round and concluded, correctly, that the code model
had closed) but not to the REQUIREMENT. A converged mechanism for the wrong
requirement still fails the next review, because the reviewer measures against the
product, not against the mechanism.

**Root cause.** The symptom-loop check asked "is the same helper being patched
again?" and not "does the requirement this slice serves exist?". The first
question has a comforting answer once the code is tidy.

**Lesson.** A second review round on the same slice is the trigger to re-read the
originating issue and its acceptance criterion, in full, before any further patch.
If the slice's premise is not in that record, pause and obtain the missing support
decision or run a backtrace review before another fix.

### 6. Supporting failures in the orchestration itself

- **Inventory by a literal phrase.** #1001's "three texts" came from a grep for
  `resolved absolute`; two help texts and an ADR sentence phrased the same claim
  differently. The bound written into the issue ("help byte-identical") was an
  artifact of that grep, and the fix then grew through amendments.
- **Hedging about one's own intent.** When the bound proved wrong, the report said
  "I judged the issue's intent is…" about an issue the orchestrator had drafted.
  The maintainer's review was direct: the error was the inventory, and the report
  should have named it and decided whether the change was wrong or out of bounds.
- **Briefs that prescribe mechanisms.** Each implementer brief named the next
  helper, the next criterion, the next pin. The implementer's work was exact and
  well measured, which is why the loop was expensive: nothing in it was sloppy.
- **A review pipeline that amplifies scope.** Fresh adversarial reviewers are
  asked to break the model; on an unneeded model they break it in ways that are
  fixed by adding to it. The maintainer cut the pipeline for the replacement slice:
  the orchestrator reviews directly against the issue, and fixes simple findings
  itself.

## Primary control failure and contributing factors

One question was not asked at the boundary where it would have been cheap:

> Which dogfooded user outcome does this input form serve, and where is it
> recorded?

The missing scope question was the primary control failure, not the only cause. The
record supports this causal account:

- **Trigger:** PR #411 left a virtual-path pass-through outside #403's tested
  outcome, and PR #981 later pinned one virtual spelling in a regression.
- **Enabling conditions:** #997 and #1001 were drafted around mechanisms and
  observed behaviour before support for that input family was decided.
- **Amplifiers:** findings were adjudicated for truth without a scope decision;
  tests and prose then made each adopted behaviour look more authoritative.
- **Delayed stop:** the symptom-loop check examined whether the code model had
  converged, not whether the product owed the model at all.

The record cannot prove the counterfactual that one early question would have
prevented every later change. The narrower lesson is that a scope gate would have
forced the support decision before repeated fixes expanded the contract. The
maintainer's review supplied that decision: do not exceed the original requirement;
do not turn a tiny technical condition into a product promise; and backtrace when
patches keep accumulating without clearer user value.

## The reset

The maintainer's two backtrace reviews (on
[PR #1002](https://github.com/aigengame/godot-agent/pull/1002#issuecomment-5757663624)
and on [PR #999](https://github.com/aigengame/godot-agent/pull/999#issuecomment-5758835559))
did what the pipeline had not: they started from #403 and ADR-0042, verified that
PR #411's pass-through had no requirement and no test, and made the support
decision explicit:

- `gda export run --output` accepts filesystem paths only.
- No compatibility or migration work for virtual `--output` values.
- `output_path` is the absolute filesystem path of the artifact the engine was
  given and wrote, and it passes unchanged into `gda export smoke`.

The orchestrator verified each fact against the record and agreed. #999 and #997
were closed; #1002 and #1001 were closed; #1003 was rewritten by the maintainer to
supersede #997 and replace #999, with one further instruction: no new error code —
reuse the existing preflight failure with a message that says a real filesystem
path is required — and no additional input forms.

### What the minimal slice looks like

[PR #1004](https://github.com/aigengame/godot-agent/pull/1004) at
[`fe2d72304`](https://github.com/aigengame/godot-agent/commit/fe2d72304):

- The `--output` normalizer raises one `ValueError` for any `://` value; the argv
  entry builds its params model through the existing shared helper, so the
  refusal renders as the surface's usual usage error, and `--params-json` renders
  it as the existing `invalid_params`.
- The preflight decides an empty and a virtual configured `export_path` at its one
  existing site, through the existing `export_path_unset`, with a message that
  names the value and the remedy.
- The `res://` and other-scheme branches in the exclusion, the `_RES_SCHEME`
  constant and the `://` skip in parent creation are deleted.
- The reviewer-added `res://` regression is removed; two e2e cases that had used a
  `res://` spelling for a filesystem destination are converted, so the filesystem
  exclusion coverage they carried stays.
- PR #1002's proposed rewrites are not retained. The original absolute-path
  statements remain because they express #403's contract. The declared delta is
  one field description plus the params docstring it is published with (two schema
  hunks) and one `--help` line.
- ADR-0006 gains a dated outcome note scoping its virtual-path pass-through out of
  the export destination. ADR-0042 and the bundled skill need no change.
- The run-to-smoke outcome is the existing macOS-gated e2e, which now also asserts
  that the fed `output_path` is absolute.

No new error code, no new field, no resolver, no compatibility mechanism, nothing in
`gda.project`. The orchestrator reviewed it directly: scope check first, then the
gates, the schema and help captures, several real-CLI probes and a reverse mutant.

## Review heuristics from this case

### Establish requirement standing before expanding scope

For every review finding and probe result, before turning it into a fix:

1. Name the input form.
2. Name the authority that gives it requirement standing: a recorded user outcome,
   an accepted compatibility obligation, or a safety or interoperability constraint.
3. If there is none, record the finding as an observation and pause any fix that
   would create an implicit support promise.
4. If current behaviour may matter, ask the responsible owner to choose deliberate
   support, compatibility-preserving deprecation, refusal or no change.

A true finding without requirement standing can become expensive when the pipeline
makes it consistent before deciding whether the product owes that behaviour.

### Read the originating issue before the second round

When a slice enters its second review round on the same helper, stop and re-read
the issue that motivated the slice and the issue that motivated the code it
touches, in full. Quote their acceptance criteria into the review reply. If the
slice's premise is not in that record, pause further scope growth and make the
support decision; use a backtrace review when the premise or causal chain is still
unclear.

### Docs versus behaviour: find out which side is the requirement

When a published text contradicts behaviour, trace the text to the issue or ADR
that wrote it. The text is often the requirement and the behaviour a later
accident. A docs-only fix in that situation ratifies the accident.

### Inventory by meaning, then bound the delta once

Before an issue promises "N texts" or "byte-identical help", sweep every mention
of the FACT by meaning — several phrasings, every file kind: schema descriptions,
docstrings, `--help`, catalog, README, skill, ADRs, error texts, test comments —
and list each home with a verdict. A bound built from one grep becomes a false
premise the implementer works against.

### Decide support before changing the boundary

Once the support decision is explicit, implement the smallest boundary that serves
it. In this case that meant refusing a virtual destination where it entered,
through the existing invalid-input channel, with a message that said what was
required. Another case may require deliberate support, compatibility or deprecation;
the absence of a recorded requirement alone does not select the answer. A new error
code, resolver or field needs justification from that decision rather than from the
technical possibility by itself.

### Brief outcomes, not mechanisms

An implementer brief names the outcome, the acceptance criteria, the boundaries
and the evidence required. When it names the next helper and the next pin, the
implementer delivers exactly that, and the review then measures the mechanism.

### Detect the drift signature

- The issue's acceptance criteria name helpers, owners or forms rather than
  outcomes.
- A review finding is answered by a new rule for an input form, not by a scope
  question.
- The declared delta grows through amendments (three texts → six; one hunk →
  four).
- The prose is corrected every round while the code is "converged".
- The residual-risk section lists input forms, not risks.

Any two of these on one slice are a strong signal to pause further scope growth and
run a scope or backtrace review.

## A practical recovery procedure

1. Pause patching. Do not automatically open a remediation issue for the latest
   finding.
2. Read the originating issue and its acceptance criteria; read the ADR the slice
   cites; read the PR that introduced the behaviour under dispute. Quote them.
3. State, in one sentence, the user outcome. If the slice's premise is not
   derivable from it, determine whether an authority is missing, compatibility is
   intentional, or the slice is wrong.
4. Make the support decision explicit and record it where it belongs: the issue
   (amended or rewritten), a dated ADR outcome note when a decision rule changes
   scope.
5. Reuse the open issue that owns the outcome; supersede duplicate work; close or
   rewrite PRs that implement a rejected premise, stating why.
6. Brief the replacement by outcome and boundary. Require explicit justification
   for any new input form, code, field, resolver or compatibility mechanism.
7. Review the replacement for scope first, then for truth.

## Conclusion

The two slices were built with care: every claim was measured, every adoption was
pinned, and every round received a reply. They failed because the scope frame was
not checked early enough. The premise — "a `res://` export destination must behave
consistently" — moved from a technical possibility to an implicit requirement
before the support decision was made. Each round of consistency then made that
premise more expensive to question.

The replacement slice is focused because the requirement is small: a filesystem
destination in, an absolute artifact path out, handed unchanged to the next
command. The closed slices added consistency for an input family that lacked a
recorded support obligation; #1003 later made the filesystem-only decision
explicit. The next time a probe or review produces a true finding about an unusual
input, first ask what outcome or obligation gives it standing, then make the
support decision before making it consistent.
