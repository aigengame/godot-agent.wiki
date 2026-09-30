This case study records how the design PR for milestone #16 ("gda scene
inheritance"), [PR #1053](https://github.com/aigengame/godot-agent/pull/1053) for
[issue #1048](https://github.com/aigengame/godot-agent/issues/1048), went through two
review rounds on one point in one morning, why the second round was a symptom patch
on the first, and how the rule was withdrawn. The PR is documentation only:
[ADR-0044](https://github.com/aigengame/godot-agent/blob/8bc31ba0a/docs/adr/0044-inherited-scenes-are-edited-by-the-editor-rules-and-read-composed.md),
two glossary entries, and the issue bodies of the milestone's slices. Nothing in the
loop reached code, which is what makes the case cheap to read and worth reading: the
loop ran entirely on claims.

The companion cases,
[[Case Study: Escaping a Symptom‐Patch Loop and Non‐Functional Requirement (NFR) Platformization]]
and [[Case Study: Requirement Drift and Scope Inflation (PR 999 and PR 1002)]], show
the loop across several PR heads and across an orchestration pipeline. This case shows
the smallest form of it: one verified fact about two operations, generalized in one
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

That sentence is the recorded outcome. It is per operation, and it is decided by
evidence about what the file can hold. Everything below is a departure from it and a
return to it.

## How the rule drifted

All times are 2026-09-30 UTC. The base was `feat/scene-inheritance-dev` at
`ccee96424` throughout.

| Time, head | Local response | What grew |
| --- | --- | --- |
| 04:06, [`3b193ebbc`](https://github.com/aigengame/godot-agent/commit/3b193ebbc) | ADR-0044 opened. The `Foreign node` glossary entry covered both shapes (inherited, instance-internal) and promised in one sentence that overriding properties, attaching a script, connecting a signal from the node, duplicating it and adding a child under it "stay allowed". | The promise had been verified on inherited nodes only, and the sentence did not say so. |
| 04:40, review round 1 | Finding P2: `node set` on `Hud/Sprite` (an instance-internal node in a plain scene) returns success, the file gains no override, a fresh read reports the old value. Bounded correction: "qualify this sentence to inherited nodes. Preserve the explicit editable-children exclusion; no new instance-editing feature or code fix is required here." | Nothing yet. The finding was true and its correction was one qualifier. |
| 05:08, [`04f4fb2e3`](https://github.com/aigengame/godot-agent/commit/04f4fb2e3) | The orchestrator re-ran `node set` and `script attach` (both silent), read the packer's node filter at `packed_scene.cpp` L797-L799, and inferred that "nothing about such a node reaches the file". It proposed, and the maintainer approved, Option A: every mutating command that addresses an instance-internal node refuses with `cannot_target_foreign`. The reply disclosed the gap: "Only `node set` and `script attach` were probed; `node add` under, `node duplicate`, `connect-signal` and `move --to` follow the same packer rule and are #1049's e2e to prove." | The per-operation criterion became a per-shape rule. It was written into seven places of the ADR (Context item 4, decision 1, decision 3, the registry row, option 6, Consequences, Docs), the glossary, #1048, #1049's required outcome and acceptance criteria, and the PR body. Option 6 added a "conservative refusal" of an editable instance's internals "until it is decided". |
| 05:36, re-review | Two counterexamples on the same head: `node duplicate --node Hud/Sprite` saves a typed copy owned by the root; `connect-signal --from . --to Hud/Sprite` saves, and its `disconnect-signal` saves. The engine passages: the node filter drops a node entry with its subtree, the connection parser has its own source filter, and a target is stored by path. The reviewer's bounded correction: keep the policy, "identify it as a conservative product restriction, describe the affected successful operations", and reconcile #1052's local-connection allowance with the new endpoint refusal. | A third patch was on the table: a label for the rule, a disclosure of the three working operations it would now refuse, and an exception in a sibling issue. |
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

So the true predicate was never the node's shape. It was the packer's own condition at
L797-L799: the scene root does not own the node AND does not hold the node's owner as
an editable instance. `Node.is_editable_instance` is bound to GDScript. The rule the
maintainer approved in round 1 refused eight operations on a shape; the file refuses
five, and only when that predicate holds. Option 6's "conservative refusal" of editable
instances would have refused writes the file records.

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
needed. The orchestrator adopted the qualifier and then went further, because the two
re-run probes looked like a defect that wanted a rule.

### 3. A verified fact about two operations became a rule about eight

The step that produced the loop was one inference: the packer skips a node the root
does not own, therefore nothing about such a node reaches the file, therefore every
write addressing it is a false success, therefore refuse them all. The first clause
was read from engine source and was true for a node ENTRY and its subtree. The second
clause was not read anywhere. It failed for a duplicate (gda re-owns the copy to the
root, in its own `node.gd`) and for a connection whose source the root owns (the target
is stored by path, in the connection parser, a different filter). The probe count was
two; the rule count was eight; the gap was six unverified claims.

### 4. The gap was disclosed, which is not the same as closed

The round-1 reply said so in its validation column: only two operations were probed,
the rest "follow the same packer rule and are #1049's e2e to prove". A disclosed gap in
a reply does not stop the claim from entering the ADR as a decision, the glossary as a
definition, and #1049 as an acceptance criterion. A delta disclosed in a handoff
is not an allowed delta. Here the delta was six operations, and it was allowed by
being written down.

### 5. Approval on a false premise is not requirement standing

The maintainer approved Option A on the orchestrator's presentation, which stated the
inference as a mechanism ("the packer records nothing about such a node") rather than
as an extrapolation from two probes. The re-review then treated that approval as
established standing: "The maintainer reply explicitly authorizes the broader refusal.
Its requirement standing is established." That is the loop's engine. Once the premise
was disproved, the reviewer's correct instinct was to keep the decision and repair its
rationale, because decisions are the maintainer's. But the decision had been made ON
the rationale. A rule whose only support is an approval, and whose approval was given
on a claim that turned out false, has no standing of its own. The right move was to
take the question back to the decision owner, not to relabel the rule.

### 6. The proposed third patch was a symptom patch with a platformization tail

The re-review's correction kept the rule and added three things: a label
("conservative product restriction"), a disclosure that three working operations become
refusals, and an exception in #1052 so a local connection to an instance-internal
target could still be disconnected. Each was locally accurate. Together they preserved
a rule that no recorded outcome asked for, at the cost of refusing three operations
that work, plus a sibling-issue carve-out, plus help text and e2e for six commands.
The rule's only remaining motive was the uniformity of a glossary term, one sentence per
shape. That is a consistency NFR promoted to a product restriction, the same mechanism
as the companion cases at smaller scale.

## Root cause

One inference was made where a per-operation probe was required, and it was made in
the one place the project's own criterion had said not to: ADR-0044 decision 3 already
read "the structural edits the format cannot record, and nothing else". Option A
replaced "what the format cannot record" with "what the node's shape is", which is
cheaper to state and wrong.

The reinforcing loop, in this case:

```text
true fact about two operations
  -> mechanism read from engine source, one clause too far
  -> per-shape rule, presented as mechanism, approved
  -> written into ADR, glossary, issues, PR body
  -> counterexamples on the same head
  -> proposal to keep the rule, relabel it, add a carve-out
  -> (stopped by a backtrace review)
```

Two supporting failures made the step easy to take:

- **The gap was in the validation column, not in the decision.** The reply disclosed
  that six operations were unprobed; the ADR said "the packer records nothing about such
  a node" without qualification. Two records, two truth levels, and the stronger one was
  the one with authority.
- **Recording a fact and deciding a policy were done in one edit.** The verified
  no-save on `node set` and `script attach` deserved a place in the ADR's Context. The
  refusal of eight operations was a policy that needed its own evidence. Both went in
  at once, so the fact's evidence looked like the policy's.

## The reset

The maintainer asked for a backtrace review and named the risks to avoid. The review
re-ran every write against the node, re-read the three engine passages at
`4.6.3-stable`, and traced the point that had been patched twice. It classified the
round-2 proposal as symptom-patch accumulation (same point, third patch, rule kept
under a new label) with a platformization tail (a term's uniformity turned into a
restriction), and recommended withdrawal. The maintainer withdrew Option A.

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
- No new code, no README row, no new ADR.

## Review heuristics from this case

### Count the probes, count the claims

Before a fact becomes a rule, write both numbers down. Here: two operations probed,
eight refused. Any rule that covers more operations than were run is a hypothesis with
a plan, and the plan belongs in the validation column, not in the decision. A source
citation does not close the gap: engine source proves what the cited lines do, not
what the operations built on other lines do.

### Verify per operation what the criterion says is per operation

The ADR's criterion was per operation ("what the format cannot record"). A per-shape
rule is a different criterion, not a shortcut to the same one. When a correction
changes the KIND of predicate, from evidence about an operation to a property of a
target, treat it as a design change that needs its own approval and its own evidence,
even if it looks like a summary.

### A disclosed gap is not an allowed gap

If a reply says "the rest follow the same rule and are the next slice's e2e to prove",
the ADR and the issue must say the same, or the claim must not enter them yet. One
truth level per fact, and the stronger record wins, so put the weaker statement in the
stronger record.

### Approval inherits the premise it was given

When a maintainer approves a rule on a mechanism claim and the claim is later
disproved, the approval does not stand on its own. Do not repair the rationale under a
decision. Take the decision back to its owner with the corrected facts, and expect it
to change. The reviewer's "keep the policy, fix the claims" is the right instinct for a
decision made on values and the wrong one for a decision made on a fact.

### Record facts and decide policy in separate edits

A verified no-save is a Context fact. A refusal is a Decision. Writing both in one edit
lets the fact's evidence pass for the policy's. The withdrawal's "Not decided here"
section is the shape to aim for: the full per-operation table, engine lines beside it,
and a sentence saying what it is NOT deciding.

### Prefer the engine's predicate to a shape

Where the engine exposes the exact condition it uses (`is_editable_instance`, the
owner), read it. A shape rule ("instance-internal") is a guess about that condition and
was wrong on the editable case within the same day. The cost of reading the predicate
is one bound call; the cost of the guess was two rounds.

### Detect this loop early

- A review finding with a one-word correction is answered with a rule.
- The reply's validation column lists operations "to prove later" that the ADR already
  decides.
- The next review proves the rule wrong and proposes keeping it with a label.
- A sibling issue needs an exception to stay consistent with the new rule.

Any two of these on one point are the trigger to stop and run a backtrace review before
a third patch. This case hit all four within an hour.

## A practical recovery procedure

1. Stop at the second round on the same point. Re-read the ADR's own criterion and the
   originating issue, and quote them.
2. Probe every operation the rule covers, on the same head, with an oracle that reads
   the file back. Put the whole table in front of the decision owner.
3. Trace the rule to its support. If its only support is an approval given on a claim
   that the table disproves, say so and ask for the decision again.
4. Withdraw at the cause: every place the rule was written, in one commit, back to the
   approved criterion. Do not relabel.
5. Keep the facts. Record the table where the ADR keeps what it does not decide, with
   the engine lines, and name the contract that owns the open question.
6. If a defect remains, file it bounded by the engine's own predicate, with control
   cases that make the previous over-generalization fail the acceptance criteria.
7. Reply with every fact adopted and the rule not adopted, and the reason in one
   sentence.

## Conclusion

PR #1053 lost one round to a single inference: a fact verified on two operations was
stated as a mechanism for all of them, approved on that statement, and published across
every record the milestone had. The next review disproved it in the ordinary way, with
two commands, and proposed to keep the rule anyway, because a maintainer had approved
it. The backtrace review found that the approval had nothing under it once the claim
fell, and the maintainer withdrew the rule.

The durable output is smaller than what was withdrawn: an ADR that states its
criterion once, a table of what each write actually does, and one defect issue bounded
by the condition the engine itself evaluates. The lesson is the step, not the rule:
between a verified fact and a general rule, count the probes, count the claims, and
put the difference in front of the person who decides.
