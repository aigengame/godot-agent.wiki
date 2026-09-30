This case study records how the design PR for milestone #16 ("gda scene
inheritance"), [PR #1053](https://github.com/aigengame/godot-agent/pull/1053) for
[issue #1048](https://github.com/aigengame/godot-agent/issues/1048), went through two
review rounds on one point in one morning, why the second review proposed a
compensating patch, and how the maintainer withdrew the rule. The PR is documentation only:
[ADR-0044](https://github.com/aigengame/godot-agent/blob/8bc31ba0a/docs/adr/0044-inherited-scenes-are-edited-by-the-editor-rules-and-read-composed.md),
two glossary entries, and the issue bodies of the milestone's slices. Nothing in the
loop reached code, which is what makes the case cheap to read and worth reading: the
loop ran entirely on claims.

The companion cases,
[[Case Study: Escaping a Symptom‐Patch Loop and Non‐Functional Requirement (NFR) Platformization]]
and [[Case Study: Requirement Drift and Scope Inflation (PR 999 and PR 1002)]], show
the loop across several PR heads and across an orchestration pipeline. This case isolates
one unsupported generalization: a verified fact about two operations, generalized in one
step to a whole class of operations, approved, published across seven places in the
ADR and four other records, and disproved by the next review. The lesson is about the
step between the fact and the rule.

## The actual user outcome

Milestone #16 started from a maintainer question: can gda work on an inherited scene
without opening the editor? A probe on Godot 4.6.3 found that a hand-written inherited
`.tscn` survives every gda mutation, but `node remove` and `node move` on a node the
scene inherits, or on a node inside an instanced child, report success and change
nothing: the packer cannot record the edit, so "success" is what it says by omission.
The editor refuses these edits with its own guard (`_validate_no_foreign`).

#1048 asked for the ADR; [#1049](https://github.com/aigengame/godot-agent/issues/1049)
asked for the refusal. ADR-0044's decision 3, as opened at
[`3b193ebbc`](https://github.com/aigengame/godot-agent/commit/3b193ebbc), stated the
criterion in one sentence:

> The refusal covers the structural edits the format cannot record, and nothing else.

That sentence records the ADR's accepted refusal criterion. It ties refusal to what
an edit can persist. Node shape alone does not establish that result. The rule below
departed from this criterion and was later withdrawn.

## How the rule drifted

All times are 2026-09-30 UTC. The base was `feat/scene-inheritance-dev` at
`ccee96424` throughout.

| Time, head | Local response | What grew |
| --- | --- | --- |
| 04:06, [`3b193ebbc`](https://github.com/aigengame/godot-agent/commit/3b193ebbc) | ADR-0044 opened. The `Foreign node` glossary entry covered both shapes (inherited, instance-internal) and promised in one sentence that overriding properties, attaching a script, connecting a signal from the node, duplicating it and adding a child under it "stay allowed". | The promise had been verified on inherited nodes only, and the sentence did not say so. |
| 04:40, review round 1 | Finding P2: `node set` on `Hud/Sprite` (an instance-internal node in a plain scene) returns success, the file gains no override, a fresh read reports the old value. Bounded correction: "qualify this sentence to inherited nodes. Preserve the explicit editable-children exclusion; no new instance-editing feature or code fix is required here." | Nothing yet. The finding was true and its correction was one qualifier. |
| 05:08, [`04f4fb2e3`](https://github.com/aigengame/godot-agent/commit/04f4fb2e3) | The orchestrator re-ran `node set` and `script attach` (both silent), read the packer's node filter at `packed_scene.cpp` L797-L799, and inferred that "nothing about such a node reaches the file". It proposed, and the maintainer approved, Option A: every mutating command that addresses an instance-internal node refuses with `cannot_target_foreign`. The reply disclosed the gap: "Only `node set` and `script attach` were probed; `node add` under, `node duplicate`, `connect-signal` and `move --to` follow the same packer rule and are #1049's e2e to prove." | The per-operation criterion became a per-shape rule. It was written into seven places of the ADR (Context item 4, decision 1, decision 3, the registry row, option 6, Consequences, Docs), the glossary, #1048, #1049's required outcome and acceptance criteria, and the PR body. Option 6 added a "conservative refusal" of an editable instance's internals "until it is decided". |
| 05:36, [re-review](https://github.com/aigengame/godot-agent/pull/1053#issuecomment-5904820627) | Two counterexamples on the same head: `node duplicate --node Hud/Sprite` saves a typed copy owned by the root; `connect-signal --from . --to Hud/Sprite` saves, and its `disconnect-signal` saves. The engine passages: the node filter drops a node entry with its subtree, the connection parser has its own source filter, and a target is stored by path. The reviewer's proposed correction: keep the policy, "identify it as a conservative product restriction, describe the affected successful operations", and narrow #1052's local-connection allowance to match the new endpoint refusal. | A third patch was proposed: a label for the rule, a disclosure of the three working operations it would now refuse, and a narrower allowance in a sibling issue. This proposal was not implemented. |
| Maintainer instruction | Run a backtrace review before any further change; avoid requirement drift, scope inflation, and turning a tiny technical case into a product promise. | The loop stopped here. |
| 05:58, [`46202ec7a`](https://github.com/aigengame/godot-agent/commit/46202ec7a) | Option A withdrawn on the maintainer's decision. The ADR returned to the per-operation criterion; the verified per-operation facts went under "Not decided here"; the glossary entry classifies the node and no longer decides the other writes; #1048 and #1049 returned to their approved scope with one out-of-scope line each; #1052 untouched. | Two files, 49 insertions, 46 deletions, against round 1's 100 and 52 in the same two files (which also carried the two adopted findings). |
| 08:16, [`8bc31ba0a`](https://github.com/aigengame/godot-agent/commit/8bc31ba0a) | The five reported successes became one bounded defect issue, [#1054](https://github.com/aigengame/godot-agent/issues/1054), outside the milestone and blocked by #1049. | The ADR bullet names the issue. Nothing else. |

## The facts, once they were all on the table

The re-run for the withdrawal probed every write against the same node. On a plain
`Host.tscn` with `Hud` instanced from `BaseEnemy.tscn` and no `[editable]` entry,
gda at `ccee96424`, Godot 4.6.3:

| Write on `Hud/Sprite` | Reported | File |
| --- | --- | --- |
| `node remove`, `node move` with it as target | success | unchanged (the #1049 no-ops) |
| `node set`, `script attach` | success | no entry |
| `node add --parent Hud/Sprite` | success | no entry |
| `node move Loose --to Hud/Sprite` | success | the local node's entry is LOST |
| `connect-signal --from Hud/Sprite` | success | no entry |
| `connect-signal --to Hud/Sprite`, then `disconnect-signal` | success | saved, both |
| `node duplicate --node Hud/Sprite` | success | saved as a local typed node |

And, found while drafting #1054: with `[editable path="Hud"]` in the same file, all
five silent writes save (an override entry under `Hud`, a script, children with
`parent_id_path`, a connection from `Hud/Sprite`).

These results depend on each operation's persistence path. The node-entry filter at
L797-L799 skips a node the scene root does not own unless the root holds the node's
owner as an editable instance. Connections use a separate source filter and can
store a target by path; duplication changes ownership before packing.
`Node.is_editable_instance` is bound to GDScript. For the five silent writes, the
ownership and editable-instance conditions explain the difference between the two
fixtures. The rule approved in round 1 refused eight operations by node shape,
including three writes that save without an `[editable]` entry. Option 6's
"conservative refusal" would also have refused writes that save with one.

## Causal chain

### 1. A promise was written for two shapes and verified on one

The glossary entry at `3b193ebbc` merged the inherited and instance-internal shapes
under one term, `Foreign node`, and the "stay allowed" sentence rode along with the
term. The allowed set had been probed on inherited nodes. The term itself was sound:
the two shapes share the structural refusals. The sentence about the other writes did
not belong to the term, and the reviewer's first finding was exactly that.

### 2. The minimum correction was on the table and was passed over

Round 1's bounded correction was one qualifier: "stay allowed on an inherited node".
The reviewer added, unprompted, that no code fix and no instance-editing feature was
needed. The orchestrator adopted the qualifier and then proposed a broader refusal,
using the two re-run probes and the node filter as its technical rationale.

### 3. A verified fact about two operations became a rule about eight

The step that produced the loop was one inference: the packer skips a node the root
does not own, therefore nothing about such a node reaches the file, therefore every
write addressing it is a false success, therefore refuse them all. The first clause
was read from engine source and was true for a node ENTRY and its subtree. The second
clause was not read anywhere. It failed for a duplicate (gda re-owns the copy to the
root, in its own `node.gd`) and for a connection whose source the root owns (the target
is stored by path, in the connection parser, a different filter). Two probes supported
a rule covering eight operations without establishing that those operations shared
the cited persistence path. The unequal counts were a warning; the missing proof
across those paths was the causal error.

### 4. The gap was disclosed, which is not the same as closed

The round-1 reply said so in its validation column: only two operations were probed,
the rest "follow the same packer rule and are #1049's e2e to prove". A disclosed gap in
a reply does not stop the claim from entering the ADR as a decision, the glossary as a
definition, and #1049 as an acceptance criterion. A delta disclosed in a handoff
does not authorize expanding scope. Here the broader rule received explicit approval,
but its unverified premise was then stated as fact in the decision records.

### 5. A disproved premise requires the owner to reconsider the decision

The [round-1 reply](https://github.com/aigengame/godot-agent/pull/1053#issuecomment-5904509285)
records approval of Option A with the rationale that none of these writes reaches the
file. The re-review correctly recognized that approval: "The maintainer reply
explicitly authorizes the broader refusal. Its requirement standing is established."
It then made keeping the policy a condition of its proposed correction.

The counterexamples disproved the recorded technical rationale. They did not
automatically revoke the approval, and the public record does not establish all of
the maintainer's reasons for it. But the record also established no independent
product need to refuse the three saving writes. Approval alone did not resolve that
gap. The reviewer should have returned the corrected facts and the consequences of
retaining or withdrawing the rule to the owner, without prescribing retention.
The [round-2 reply](https://github.com/aigengame/godot-agent/pull/1053#issuecomment-5905095992)
records the maintainer's withdrawal. That decision ended the policy's standing.

### 6. A compensating patch was proposed; platformization was not established

The re-review proposed keeping the rule and adding three things: a label
("conservative product restriction"), a disclosure that three working operations would
become refusals, and a narrower allowance in #1052. Its instruction was to "Keep the
recorded blanket policy and explicitly qualify #1052’s local-connection allowance and
its acceptance text for instance-internal endpoints." That would exclude the saved
local connection from the allowance. It was not an exception preserving disconnection.
The proposal was not implemented; #1052 remained unchanged.

This was a compensating patch proposal: it would reconcile downstream claims while
retaining a restriction whose technical basis had failed and whose independent need
had not been established. It risked further symptom-patch accumulation. The later
withdrawal reply described glossary uniformity as the reason such a restriction would
remain; the earlier re-review did not independently establish that motive.

Contract drift is demonstrated, and the compensating proposal is recorded. NFR-driven
platformization is not established by this record. The proposal identifies no reusable
infrastructure or continuing variant, extension, or lifecycle obligations. A wider
rule and changes to help, tests, and a sibling issue do not alone establish that mechanism.

## Root cause

An operation-wide inference was made from one serialization path without establishing
that the other operations used it. ADR-0044 decision 3 already read "the structural
edits the format cannot record, and nothing else". Option A replaced that criterion
with node shape and therefore included writes the format does record. The re-review
found the counterexamples but proposed retaining the rule before the owner had
reconsidered its need with those facts.

The reinforcing loop, in this case:

```text
true fact about two operations
  -> mechanism read from engine source, one clause too far
  -> per-shape rule, presented as mechanism, approved
  -> written into ADR, glossary, issues, PR body
  -> counterexamples on the same head
  -> proposal to keep the rule, relabel it, narrow a sibling allowance
  -> owner reconsiders after a backtrace review and withdraws the rule
```

Two supporting failures made the step easy to take:

- **The gap was in the validation column, not in the decision.** The reply disclosed
  that other writes remained to be probed; the ADR said "the packer records nothing about such
  a node" without qualification. The decision records presented an unverified
  generalization as an established fact.
- **The fact's evidence was used to justify the broader policy.** The verified no-save
  on `node set` and `script attach` deserved a place in the ADR's Context. The refusal
  of eight operations needed both evidence for its scope and a product decision on
  its need. The records did not keep those questions separate. Separate edits were
  not required; an explicit distinction within the same edit would have exposed the gap.

## The reset

The maintainer asked for a backtrace review and named the risks to avoid. The review
re-ran every write against the node, re-read the three engine passages at
`4.6.3-stable`, and traced the repeated changes. It recommended withdrawal. The
maintainer withdrew Option A. The contemporaneous review also called the proposal
symptom-patch accumulation with a platformization tail. The evidence supports the
compensating proposal and its risk of further accumulation; the platformization label
was not established, for the reasons above.

What the withdrawal did, at `46202ec7a`:

- ADR-0044 decision 3 reads its opening sentence again. Decision 1, the registry row,
  option 6, Consequences and Docs carry no instance-internal write refusal. Option 6
  lost its "conservative refusal" sentence; gda still authors no `[editable]` entry.
- The verified table above is recorded under "Not decided here", as facts, with the
  engine lines beside each, and the five reported successes are named a
  mutation-integrity defect of the instanced-children contract (#399, #400; the #64
  boundary), outside this ADR.
- `Foreign node` classifies the node. It states what the two shapes share (the
  structural refusals) and hands the other writes to the instanced-children contract,
  per operation.
- #1048 and #1049 are back to their approved four reproductions. #1052 was never
  touched: the conflict the re-review found existed only under the withdrawn rule.
- The round-2 reply adopted every fact the reviewer proved and did not adopt the
  relabel, stating why: no recorded outcome, acceptance criterion or public promise
  asked for the rule; its only standing had been the round-1 approval, now withdrawn.

### The defect issue, bounded by the engine's predicate

The maintainer asked two questions before allowing a defect issue: is the silence
Godot's or gda's, and would an issue restart the loop or turn a tiny case into a
promise.

The answer to the first is split cleanly. The engine's boundary is design: without
Editable Children the editor does not show these nodes, and the packer does not save
them. The false success is gda's: it addresses any node by path, mutates the
instantiated tree, and reports the mutation without asking whether the re-pack records
it. Truthful mutation reporting is an existing contract (the #64 mutation-integrity
boundary), so the issue restates no promise; and one of the five loses a local node,
which is a data-integrity constraint whatever its frequency.

The answer to the second is in how #1054 is bounded:

- Five named invocations, each reproduced with its command, result and file state.
- The refusal condition is the packer's own predicate, read from the tree the mutation
  already holds, one condition beside #1049's owner check in the same helper. An
  editable instance's internals stay writable, and the acceptance criteria say so
  with a control: the same five writes reach the file under `[editable path="Hud"]`.
- Two more controls, so the fix cannot repeat round 1: the three saving writes still
  save; the same writes on an inherited node still save.
- Out of scope, by name: editable children as a feature, making the five writes reach
  the file, the three saving writes, the structural edits (#1049), inherited nodes,
  reads.
- No new error code, no README row, no new ADR. The five command guard sites will use
  the helper and error code that #1049 provides.

## Review heuristics from this case

### Check the proof behind the generalization

Before a fact becomes a rule, identify which operations the evidence actually covers.
Here: two operations were probed, eight were refused. That difference was a warning,
not a proof that the rule was wrong. Source analysis can establish a common invariant
across several operations, supported by representative boundary probes. It must trace
all relevant paths. In this case, duplication changed ownership and connections used
another parser, so the cited node filter could not establish the generalization.

### Verify per operation what the criterion says is per operation

The ADR's criterion was "what the format cannot record". A per-shape rule changed that
criterion. Check whether a correction changes the refusal boundary, supported behavior,
or public promise. Establish both its technical basis and the product need or hard
constraint it serves. The designated owner decides any added scope; technical evidence
and an existing approval do not by themselves justify retaining the wider rule.

### A disclosed gap is not an allowed gap

If a reply says "the rest follow the same rule and are the next slice's e2e to prove",
the ADR and issue must not present that inference as an established fact. State the
evidence, inference, and validation limit consistently. If an owner accepts a proposal
before validation, record that decision and its conditions separately from the
unverified technical claim.

### Reconfirm a decision when its premise fails

When evidence disproves a decision's technical rationale, identify any independent
product need, existing promise, or hard constraint that still supports it. Return the
corrected facts, affected behavior, and alternatives to the owner. Do not prescribe
retention or withdrawal. The owner can retain, change, or withdraw the policy on an
informed basis. Keep dependent scope expansion paused while that decision is open.

### Distinguish facts from policy in the existing record

A verified no-save is a Context fact. A refusal is a Decision that also needs a reason
to change product behavior. Make the distinction explicit in the existing ADR, issue,
or reply; separate commits or another tracking process are not necessary. The
withdrawal's "Not decided here" section records the evidence and identifies the
contract that owns the open question without deciding it.

### Trace persistence conditions across operation paths

Read the engine's ownership and editable-instance conditions and trace how each
operation reaches them. Check transformations before packing, such as duplication's
ownership change, and separate paths, such as connection sources and targets. A node
shape alone did not predict persistence here. Validate decisive differences by saving
and loading a fresh instance, including controls that a blanket rule would wrongly refuse.

### Detect this loop early

- A review finding with a one-word correction is answered with a rule.
- The reply's validation column lists operations "to prove later" that the ADR already
  decides.
- The next review proves the rule wrong and proposes keeping it with a label.
- A sibling issue needs a narrower allowance to stay consistent with the new rule.

An unsupported expansion of the contract is enough to recheck the requirement and
authority before dependent work continues. Repeated corrections on the same point
also call for that check. The signals above are clues, not a required count or proof
of symptom-patch accumulation or platformization. This case showed all four within an hour.

## A practical recovery procedure

1. At an unsupported contract expansion or repeated correction, pause dependent
   changes. Re-read the originating goal, refusal criterion, preserved behavior, and
   hard constraints.
2. Trace the claimed common mechanism across the affected operations. Use focused
   counterexamples and boundary controls on the same head with a save/reload oracle.
   Probe each operation if the shared mechanism remains unproven; that was useful here.
3. Separate verified facts, remaining inferences, and policy. Identify the independent
   product need or hard constraint and the approval behind the rule. Present corrected
   facts and the effects of retention, change, and withdrawal to the owner.
4. Apply the owner's decision and reconcile each affected record. If withdrawn, remove
   the rule while preserving its evidence and history. If retained, state its independent
   justification and any reduction of working behavior. In this case, the owner withdrew it.
5. Keep unresolved observations in the existing record and name the contract that owns
   them. An accurate technical observation does not itself create a support obligation.
6. Before filing remaining work, check its current requirement standing and independent
   need. #1054 had the existing mutation-integrity contract, demonstrated local-node
   loss, and owner approval. Bound the remedy by the validated operation paths and
   persistence conditions; preserve controls for working behavior and explicit exclusions.
7. Reply with the adopted facts, the owner's decision and reason, the changed records,
   and the validation limits.

## Conclusion

PR #1053 lost one round to a single inference: a fact verified on two operations was
stated as a mechanism for all of them, approved on that statement, and published in
the ADR, glossary, #1048/#1049, and PR body. The next review disproved the technical rationale
with saving counterexamples, but proposed to retain the rule on its existing approval
without establishing an independent need for it. The backtrace review returned the
question to the maintainer, who withdrew the rule.

The durable output is smaller than what was withdrawn: an ADR that states its
criterion once, a table of what each write actually does, and one defect issue bounded
by verified persistence conditions and an existing integrity contract. The preventive
lesson is to distinguish four questions: what was observed, what supports the
generalization, what product need justifies the rule, and what the owner decides with
those facts. Evidence for one question does not answer the others.
