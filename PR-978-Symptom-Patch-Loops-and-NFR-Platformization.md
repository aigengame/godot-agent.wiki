# Case Study: Escaping a Symptom-Patch Loop and Non-Functional Requirement (NFR) Platformization in PR #978

This case study records why [PR #978](https://github.com/aigengame/godot-agent/pull/978)
did not converge through several design-review rounds, how the team traced the
problem back to its requirements, and how the contract was reset. The PR remained
documentation-only during these rounds. “Implementation” below refers to the
proposed design and its planned implementation, not production code that had
already shipped.

The case is useful because it contains two opposite complexity failures at once:

1. **Symptom-patch accumulation:** each review repaired the latest contradiction
   while leaving the assumption that produced it in place.
2. **NFR-driven platformization:** a non-functional concern without a demonstrated
   product need expanded into artifact identity, cross-platform inventory, and a
   more general launch platform.

The correction must avoid both. Deleting unsupported commitments is not permission
to duplicate stable mechanics; introducing a small abstraction shared by two real
consumers is necessary when duplication would restart the patch loop.

## The actual user outcome

[Issue #841](https://github.com/aigengame/godot-agent/issues/841) came from
GDA-DF-072 in the kung-fu dogfooding project. `gda export run` produced an export
and returned `warnings: []`. The first candidate still loaded the whole game and
reported four WAV-resource leaks when it exited. The export result could not
observe that runtime defect.

The minimum useful capability is:

```text
Run the exported Godot game headlessly on the current host, within a timeout,
optionally let Godot end it normally after a caller-selected frame count, and
return its exit status, stdout, stderr, and recognized diagnostics.
```

That statement does not require artifact identity, signing validation,
attestation, a release receipt, windowed execution, a completion protocol, or a
model of every export format.

## How the contract drifted

| PR head | Local response | Complexity that remained or grew |
| --- | --- | --- |
| [`c6cb6d1d8`](https://github.com/aigengame/godot-agent/commit/c6cb6d1d8) | Reused the `script run` contract and coupled smoke to executable/PCK identity produced by `export run`. | One runtime observation became two coupled feature slices. Script-specific liveness semantics and a content-identity NFR entered the contract. |
| [`7359c8a65`](https://github.com/aigengame/godot-agent/commit/7359c8a65) | A Web-export counterexample replaced executable/PCK identity with a bounded cross-platform file inventory; `script_*` codes were generalized. | The counterexample was closed locally, but the unproven identity goal survived and now required a platform abstraction. Existing public error meanings were broadened for reuse. |
| [`61320b877`](https://github.com/aigengame/godot-agent/commit/61320b877) | Removed artifact identity and restored command-owned smoke codes. | The copied completion-marker policy, executable/PCK observations, headless/windowed mode, and broad launch facade remained. |
| [`0f9178187`](https://github.com/aigengame/godot-agent/commit/0f9178187) | Removed PCK observation and described the executable digest as non-atomic; specified temporary placement disclosure, cleanup, and failure boundaries. | Caveats and lifecycle rules defended residual mechanisms instead of removing mechanisms not required by the user outcome. |
| [`d310a0a`](https://github.com/aigengame/godot-agent/commit/d310a0a) | Reset the contract to one bounded headless run and removed the residual NFR mechanisms. | The reset assumed the game would exit by itself. External timeout termination could not expose the cleanup-time leak that motivated the feature. |

Every step was locally understandable. Taken together, however, the proposal grew
while its functional center stayed almost unchanged.

## Causal chain

### 1. The source mixed capability and release policy

The dogfooding record contained a valid capability gap—nothing ran the exported
game—and a project-specific release portfolio involving hashes, signing tools,
bundle metadata, multiple output markers, and many processes. Treating the whole
record as one product requirement made optional release evidence appear necessary
to the smoke command.

### 2. The design selected a solution before fixing the requirement boundary

Artifact identity was chosen as the way to correlate export and smoke results.
That decision made the smoke depend on changes to `export run`, even though the
observed defect only required executing a caller-selected path. The planned work
became coupled before identity had an evidence-backed use case.

### 3. A counterexample tested the mechanism, not the need

A Web export writes several siblings beside the reported HTML path. This disproved
the executable/PCK model. The response was to invent a bounded inventory that
could cover more platforms. But a bounded inventory still could not establish
complete content identity: two artifacts could differ outside the cap, and an
output path was not an authority over artifact membership.

The important question was not “How can the identity model cover Web?” It was
“What current user outcome requires content identity at all?” There was no such
evidence. The correct response was deletion.

### 4. Whole-contract reuse imported unrelated semantics

`script run` already offered a bounded passthrough result, strict mode, and an
optional completion marker. Reusing that public contract looked economical. The
completion marker, however, is a liveness declaration for one entry script: after
an attributable script error and a silence window, gda may stop waiting for the
declared marker. An exported game has no equivalent single entry script or
project-declared progress contract.

This mismatch caused a sequence of code-policy repairs: generalize `script_*`
codes, undo the generalization, add `smoke_*` codes, then invent a different
arming rule for the copied marker. Each patch preserved the original mistake of
reusing policy instead of mechanics.

### 5. Infrastructure expanded to preserve the derived contract

To accommodate the copied windowed mode and a caller-selected executable,
Headless launch drifted from one-shot Godot headless execution toward a binary and
mode abstraction. Temporary `user://` isolation then gained public placement
rules, cleanup-time reporting, and failure-evidence questions. Executable hashing
gained a non-atomic caveat after PCK discovery was removed.

These details were technically defensible in isolation. They were still the wrong
product commitments because the user outcome did not need them.

## Root cause

The proposal tried to reuse the wrong layers:

- It reused the **public `script run` contract**, although only the lower launch
  and completed-process mechanisms were common.
- It treated a **project release portfolio** as a generic gda policy.
- It treated **technical edge cases** as obligations to model more platforms,
  identities, modes, and lifecycle facts.
- It retained mechanisms after their requirement was removed, then added caveats
  and rules to make the residue internally consistent.

This created a reinforcing loop:

```text
unvalidated assumption
  -> mechanism with a broad contract
  -> counterexample
  -> local exception or generalization
  -> new public commitments
  -> more counterexamples
  -> more local repair
```

The repeated failure to converge was evidence that the review target had to move
upstream—from the latest inconsistency to the requirement and abstraction
boundary.

## The reset

The corrected [ADR-0042](https://github.com/aigengame/godot-agent/blob/34cd0b3510403794a91025a5dc20535758ba15fe/docs/adr/0042-artifact-smoke-runs-the-exported-build.md)
keeps one command:

```text
gda export smoke <artifact> [--arg VALUE ...] [--quit-after FRAMES] [--timeout SECONDS] [--strict]
```

Its product contract is deliberately small:

- resolve a direct host-runnable file, plus the real executable inside a macOS
  `.app` when tested;
- run it with fixed `--headless`, an optional engine `--quit-after`, a bounded
  timeout, a private default `user://`, and ordered caller arguments;
- return artifact path, resolved executable path, exit status, bounded stdout,
  stderr, and diagnostics;
- let normal completion carry a non-zero status as data;
- let `--strict` report only non-zero exit or `shutdown_leak` as `smoke_failed`;
- use one generic not-found code and one generic not-runnable code before launch.

It explicitly excludes completion markers, windowed mode, digests, PCK discovery,
content identity, provenance, receipts, platform-format taxonomies, and project
release policy.

### The reset still needed functional validation

The first reset stated that wall-clock timeout was the only generic end condition
and expected the game to exit by itself. A follow-up Godot 4.6.3 release-template
probe tested the actual defect path:

| Run | Outcome | Shutdown evidence |
| --- | --- | --- |
| `--headless --quit-after 30 --log-file ... -- --foo=1` | Normal exit 0 | Both exit-time leak records reached stderr. |
| No engine exit; external `SIGTERM` after six seconds | Signal exit | No leak record; normal cleanup did not run. |
| `-- --quit-after 30` as caller arguments | Reached the wall-clock timeout | Godot did not parse the engine option. |

Godot [documents `--quit-after` for release
templates](https://docs.godotengine.org/en/4.6/tutorials/editor/command_line_tutorial.html#command-line-reference),
[parses it before the `--`
separator](https://github.com/godotengine/godot/blob/4.6.3-stable/main/main.cpp#L1628-L1640),
and [ends the main loop after the selected process-frame
count](https://github.com/godotengine/godot/blob/4.6.3-stable/main/main.cpp#L4682-L4690).
The kung-fu release script already used `--quit-after 1200` for this reason.

The finding was therefore functional, not a speculative NFR. The minimum change
is a direct optional mapping: a non-negative `--quit-after FRAMES` appears before
Godot's separator; omission or zero disables it. It adds no result field, error
code, state machine, completion marker, or reusable termination framework.

The distinction is important. `--quit-after` lets the engine take its normal exit
path and emit shutdown diagnostics. It does not assert that the game's own smoke
work completed. `--timeout` remains the external wall-clock hard bound and
preserves partial output, but a timeout cannot prove either clean shutdown or the
absence of shutdown-only diagnostics.

## Necessary abstraction is not over-abstraction

Avoiding platformization must not become an excuse for copy-and-paste. Two existing
boundaries are now supported by concrete consumers:

1. **One-shot Godot headless launch** serves the configured editor executable and
   a resolved exported-game executable. It remains fixed to Godot and headless
   mode. It owns spawn, streaming capture, timeout, log placement, decoding, and
   launch failures. It is not an arbitrary-process API.
2. **A completed passthrough result base** serves `script run` and Artifact smoke.
   It holds only their identical exit-status, bounded-stdout, stderr, and diagnostic
   semantics. Each command adds its own path fields and keeps its own policy.

A narrow explicit placement input is also justified so Artifact smoke can request
its private root without changing the existing callers' global placement behavior.

These abstractions remove duplicated causal mechanisms. Their scope is bounded by
present consumers and stable semantics. By contrast, an artifact identity system,
platform-format model, runner registry, or arbitrary process service would exist
mainly to satisfy hypothetical NFRs. The distinction is purpose and evidence, not
whether an abstraction exists.

## Review heuristics from this case

### Detect a symptom-patch loop

- The same requirement survives several incompatible mechanisms.
- Each fix adds codes, modes, lifecycle states, or caveats but removes little.
- A review finding is answered by broadening a type or platform model.
- The change becomes harder to explain from the original user outcome.
- Passing local consistency checks does not reduce total conceptual load.

When these signals repeat, stop reviewing only the latest diff. Restate the user
outcome, list every current commitment, and require an evidence chain from each
commitment back to that outcome.

### Detect NFR-driven platformization

- A quality word such as identity, auditability, portability, safety, or
  observability has no concrete acceptance scenario.
- One edge case expands support to formats or platforms the feature will not run.
- The design needs registries, strategies, manifests, inventories, or provenance
  solely to make a speculative guarantee coherent.
- Complexity is justified by what might be useful later rather than a measured
  current failure.

Technical possibility is not a product promise. A new NFR needs evidence of user
value, a proportionality argument, and explicit acceptance criteria.

### Avoid the opposite error

Do not respond to over-abstraction by preserving duplicated mechanisms. If two
real consumers share the same stable semantics, extract that seam. If they share
only similar-looking policy, keep separate adapters. In this case:

- sharing capture, timeout, decoding, and the completed result core is correct;
- mapping Godot's existing `--quit-after` flag for the demonstrated shutdown path
  is a necessary product input, not a general termination abstraction;
- sharing entry-script liveness policy or release policy is not;
- restoring Headless launch to “editor-only” would also be misleading, because an
  exported Godot game is the second real caller;
- broadening it to “run any process in any mode” would be platformization.

## A practical recovery procedure

1. Freeze the current head and ignore earlier review conclusions as authority.
2. Reconstruct the original observable failure.
3. Write the smallest functional outcome in one sentence.
4. Classify every current contract item as required behavior, necessary shared
   mechanism, project policy, technical possibility, or unsupported NFR.
5. Delete the last three categories from the product contract unless fresh
   evidence promotes them.
6. Reuse the lowest stable mechanisms, not a neighboring command's full public
   contract.
7. Add negative acceptance tests that prove removed concepts did not return under
   new names.
8. Validate the end-to-end user flow, including how the observed failure becomes
   visible. A timeout test does not substitute for a normal-cleanup test.

## Conclusion

PR #978 failed to converge because it repeatedly optimized local consistency
inside an oversized contract. The durable correction was not another exception;
it was a smaller requirement boundary and a more accurate reuse boundary.

The general lesson is dual:

- **Do not manage local complexity with symptom patches that increase total system
  complexity.** Trace repeated failures back to the assumption that keeps
  reproducing them.
- **Do not turn an unsupported NFR into a platform.** Require evidence before a
  non-functional concern gains product obligations, especially across platforms.

At the same time, use the necessary abstraction that present, concrete consumers
justify. The goal is not fewer abstractions at any cost; it is the smallest set of
abstractions that removes duplication and directly serves the verified outcome.
