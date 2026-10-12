# Case Study: Cross-Platform Contracts, Testing, and Boundaries in gda

**Case study · 12 October 2026**

This article reviews godot-agent milestone #20, “Close Windows Platform Capability Gaps and Strengthen Cross-Platform Adaptability.” Its purpose is to provide design and validation methods for future technical products. The recommendations do not automatically become new gda rules or support commitments. Each case conclusion is limited to the cited revision and evidence.

## 1. Case Background: One Platform Gap Revealed Three Types of Problems

gda is a toolchain that drives Godot through a CLI, MCP, and an Agent Skill. It performs one-shot Headless operations and provides persistent Live operations through a daemon and a game-side harness. The early implementation primarily targeted macOS and Linux. Its Live communication, discovery, mutual exclusion, and process cleanup depended on Unix mechanisms.

The initial Windows audit found that platform restrictions excluded 24 commands in the Live stack. Existing Headless functionality also suffered from encoding, workspace routing, and test fixture problems. The project set clear limits for this work: deliver real capabilities, preserve the existing core layers, and prefer additions at adaptation boundaries. It would not build a general platform framework, expand into a CJK encoding compatibility project, or introduce Windows CI.

The work became difficult because three types of problems overlapped:

1. **Missing capabilities.** Windows lacked daemon communication, discovery, and owned process-tree mechanisms that met the product contract. These required product adaptations.
2. **Existing behavior that violated a contract.** Examples included Unicode JSON that could not be emitted, MCP operations that wrote to the wrong workspace, and bundled file copies that changed bytes. These required fixes at product boundaries.
3. **Tests that did not establish valid conditions.** Examples included setting only HOME, using POSIX chmod to simulate access denial, and using shell scripts to stand in for Windows subprocesses. These required changes to the validation method.

Each type needs a different response. Treating every failed test as a product defect adds irrelevant compatibility code. Treating every difference as a test problem lets real defects escape.

### Results and Evidence Limits

| Complete Windows e2e run at a fixed revision | Selected | Passed | Failed | Setup errors | Skipped | Warnings |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Initial audit: `6d5da3df` | 859 | 655 | 48 | 32 | 124 | 29 |
| Integration validation: `08de860a` | 954 | 905 | 1 | 0 | 48 | 0 |

The two runs selected different test sets. Their totals cannot directly answer “how many defects were fixed.” Identity reconciliation found 857 original node IDs with exact matches in the later run: 810 passed and 47 skipped. The 97 added or changed IDs produced 95 passes, one failure, and one skip. Two old IDs had been renamed or split into parameterized cases, with traceable successors.

One supported rendered UI case still failed in the later run. `input action ui_accept` returned the expected route, but the subsequent UI snapshot did not observe the held state. Its cause was not established by the evidence reviewed for this article. Partial Windows and Linux evidence also cannot replace final acceptance on all three platforms. This article therefore examines the accumulated design and engineering experience without presenting the milestone as a completed platform-parity success story.

## 2. Which Compatibility Goals Belong in the Initial API Specification?

Good candidates are behaviors that callers can observe, depend on, or use to decide what to do next. The specification should state which semantics are consistent across platforms, which values carry host differences, and how the API responds when a runtime prerequisite is missing. The implementation can choose the underlying system calls later.

### 2.1 Define Representations Before Implementing I/O

The same string can represent protocol text, a native filesystem path, a resource address, or a command line. If those meanings are not distinguished, later adaptations tend to rely on global replacement rules.

| Specification area | Requirements worth stating from the start | Minimal acceptance example |
| --- | --- | --- |
| Protocol text and standard streams | Use UTF-8 for machine interfaces. Separate machine results from diagnostics. Correct operation must not depend on the host locale. | A real entry point round-trips Chinese text and emoji under a non-UTF-8 default environment. Both success and failure results remain parseable. |
| File content | Distinguish generated text, existing text that must be preserved, and artifacts that must remain byte-for-byte identical. Define encoding, newline, and comparison rules for each. | A copied bundled file has identical bytes. A reversible operation preserves the original bytes of an existing CRLF configuration file. |
| Paths | Distinguish native paths, logical addresses such as `res://`, and file URIs. Define relative-path bases, resolution priority, URI authority, and escaping. | Workspace routing handles spaces, non-ASCII characters, and percent signs. Writes reach only the selected project. |
| Launch arguments | Define argument boundaries and whether shell semantics are supported. Preserve structured argv internally where practical. Define the syntax boundary of string-based overrides. | A real subprocess receives empty arguments, quotes, backslashes, and argument order intact. |
| Configuration and dependencies | Define priority among explicit options, environment variables, and other sources. Define responses to missing configuration, insufficient versions, and execution failure. Distinguish unknown, unconfigured, and unprobed provenance. | The highest-priority setting wins. Missing configuration produces an actionable error before launch. In gda, unknown install origin uses `install_kind="unknown"`; an unconfigured engine uses `godot.binary=null`; an unqueried engine version is omitted with `version_unavailable_reason`. |
| Platform values in results | Keep result shapes and meanings stable. Use suitable types and nullable fields for concepts that truly differ. | A Unix socket path remains a path. A Windows TCP endpoint uses transport/address fields, with the socket-path field null. |
| Failures | Keep public error meanings and recovery guidance stable. Retain necessary native status. Distinguish missing configuration, access denial, busy state, loss of contact, and crashes. | A caller can choose to reconfigure, wait, or restart. Successful stdout does not override abnormal process termination. |
| Lifecycle | Distinguish an existing process, an authenticated daemon, and a ready session. Define state after timeout and resource ownership. | Readiness verifies the target scene. Stop, crash, and failed startup handle owned resources while preserving unrelated processes. |
| State and side effects | Define consistency boundaries, idempotency, write and rollback scope. Receipts report resources actually created or removed. | Repeated installation does not rewrite current files. A denied write restores original bytes and does not delete pre-existing user files. |
| Observable effects | Define the effect and observation point of input and rendering operations. Distinguish accepted, applied, and consumed by the target. | UI state and pixels change as expected. Frame and session receipts identify the run that produced the observation. |

gda's choice to prioritize `--godot` over `GDA_GODOT`, without automatic PATH discovery, is a product-specific determinism rule. Other products may choose automatic discovery, but they still need explicit priority, ambiguity handling, and provenance for the executable actually used. Host differences should not silently decide policy.

Path specifications do not need to force every result to use the same separator. Native paths can use host representations, while logical resource addresses retain a stable representation. Tests should check a field according to its meaning. Semantic comparison of native paths and exact comparison of opaque bytes cannot share one universal normalization rule.

### 2.2 Include Runtime Prerequisites in the Support Scope

“Supports Windows” is not enough to describe a capability. A rendering command may need a supported engine version, an accessible interactive desktop, and an operable project directory. Export may also need matching templates.

The specification can express support in two layers:

- **Static support scope:** the platforms, engine versions, and modes in which an operation is offered.
- **Dynamic prerequisites:** whether this execution has the required desktop, permissions, dependencies, and valid configuration, and how missing prerequisites are reported.

These declarations answer different questions. A successful desktop precheck still needs real rendering validation. A live process still needs authentication and session-readiness validation. Support tables, schemas, runtime guards, and help text should refer to a consistent capability definition. A clear authoritative source and targeted checks can maintain consistency at first; automation can be considered when the mechanism has matured enough to justify it.

A common contract should also retain necessary platform differences. A product can offer a cross-platform “controlled local connection” implemented with UDS or TCP. An operation that depends on a platform-specific feature can declare its scope and unavailable response. Reducing every interface to the smallest common feature set loses product value. Simulating every host feature on every platform rapidly increases implementation cost.

### 2.3 Leave a Few Adaptation Points Behind Shared Semantics

gda uses local TCP on Windows and retains UDS on macOS/Linux. Framing, operation handlers, state consistency, and result structures remain shared. Windows locking and process-tree management also stay within the existing daemon boundary. The core does not acquire reverse imports from the daemon or CLI.

The reusable method is to identify the host mechanism that actually needs to change, then place it within an existing responsibility boundary. Two known mechanisms can share an existing interface without introducing a registry, provider system, or generic lifecycle framework for possible future platforms. A few entry-point encoding settings do not need to become public infrastructure.

### 2.4 Keep Specification Cost Proportionate

Early API design can reduce rework, but specifications have a cost too. Three levels keep that cost manageable:

1. **Write product-wide conventions once.** Maintain one authoritative source for encoding, error envelopes, path kinds, configuration priority, and general side-effect rules.
2. **Add only API-specific differences.** State the operation's particular argument meanings, prerequisites, state changes, results, and failures. A file-I/O-only API does not need desktop or process-tree clauses.
3. **Run a small experiment for uncertain mechanisms.** When permissions, process ownership, or a new transport first matter, verify the key assumption on the real system early. Do not wait for a complete platform matrix.

A new API can start with six questions: How are inputs interpreted? What does the result mean? How does a missing prerequisite fail? What state changes? Who owns and cleans up resources? Which real user path can prove these behaviors? Refer to product-wide conventions for answers that already exist.

The following hypothetical resource-installation API shows how short such a specification can be. It is a design example, not a new gda interface:

```text
install_bundle(project)

Input: project is a native host project path. Resolve relative paths against
       an explicit caller working directory.
Content: install the published bundled bytes exactly. Do not rewrite files
         whose bytes already match.
Side effects: manage only the designated installation files. Preserve other
              user files.
Failure: report an explicit error if the target is not writable. Clean up
         temporary resources created by this invocation.
Result: report actual changes. Subsequent reads observe the installed version.
Validation: install through the real entry point, read back bytes, repeat the
            call, and inspect residual resources and original files after denial.
```

This already constrains Windows newline, permission, and cleanup behavior without choosing system calls or building a general permission model. Define a multi-file transaction boundary only when user requirements call for it. Each API's clauses should stay within the behavior it owns.

Extend this minimal specification as evidence develops. Implement differences that affect current user paths or promised compatibility. Avoid expanding “improve cross-platform behavior” into “simulate all operating-system behavior.”

## 3. A Compatibility Test System: Verify Shared Semantics and Real Differences

### 3.1 Give Each Test Layer a Clear Job

| Layer | Main question | gda examples | What it cannot prove alone |
| --- | --- | --- | --- |
| Fast contract and structural checks | Are specifications, layers, data shapes, and deterministic logic correct? | Schemas, configuration priority, error classification, copied bytes, import direction | Real permissions, subprocess behavior, and rendering availability |
| Native mechanism and public-entry checks | Do host mechanisms integrate correctly with the public entry points? | Actual stdio subprocesses, permission probes, lock contention, owned-process cleanup, real CLI/MCP calls | Every command combination and the final complete capability scope |
| Complete integration and effect acceptance | Do critical paths still work when the slices are combined? | Full selections covering Headless, Live, rendered, native export, and smoke tests | Unrun platforms, cases with unmet prerequisites, or zero probability of future faults |

Reuse tests around common contracts first. Let test support establish native conditions. Keep dedicated tests for dedicated mechanisms: Windows process-tree ownership needs real Windows evidence, while Unix execute-bit behavior retains Unix validation. This reduces duplicated cases without erasing genuine differences.

A test can simulate an external program while still exercising real process creation, pipes, argv, clocks, and termination. gda's Windows work replaced unlaunchable shebang and shell stand-ins with programs launched through the host Python interpreter. The tests retained real lifecycle observations. A mock that only replaces an internal function cannot provide the same evidence.

Organize the coverage matrix around capabilities, then mark platform, runtime mode, installation form, and permission prerequisites. Exhausting the Cartesian product of all dimensions is unnecessary. A new path kind needs real resolution and I/O evidence. A new process adapter needs startup, readiness, normal stop, and failed-startup cleanup evidence. Add combinations when evidence shows that a dimension changes those behaviors. Run affected contracts and native witnesses for each change, then complete selections at integration points to balance feedback speed and regression coverage.

### 3.2 Validate the Fixture Before Interpreting the Product Result

Compatibility tests can carry their own platform assumptions. In this case, the following assumptions were enough to produce many failures:

- `/tmp` exists, and `/abs/x` is an absolute path on the host.
- HOME controls every user-directory lookup.
- A made-up `~unknownuser` necessarily fails to expand.
- chmod necessarily prevents reading or writing.
- The current process can create both directory and file links.
- Text I/O preserves newlines, and POSIX shell tokenization fits Windows commands.

An access-denial fixture should attempt the target read, write, or directory enumeration to confirm that the restriction actually holds. It should restore original permissions after both normal and exceptional exit. If the file under test is replaced, the restriction must be re-established on the new file identity. Successful execution of chmod or an ACL command does not prove the test prerequisite.

A substitute fixture needs evidence that its semantics match the case being tested. A directory junction can cover some directory-alias cases, but it does not automatically represent a file symlink or prove equivalent resolution of a link followed by `..`. A result from one directory substitute should not be recorded as a pass for every link scenario.

Likewise, changing `sys.platform` does not change the host filesystem, path classes, and permission model. It can test pure policy branches, but it cannot replace execution on the target system.

### 3.3 Classify Failures to Find the Right Owner

| Observation | First check | Appropriate response |
| --- | --- | --- |
| Product behavior violates a promised contract | Public entry point, actual result, raw status, and specification | Fix the product boundary that owns the behavior and add a corresponding regression |
| A fixture did not establish its input or restriction | Native probe, path and file identity, actual call chain | Repair the fixture while retaining the original business assertion |
| The environment lacks an explicit prerequisite | Whether the missing capability is necessary and how support is declared | Record a clear skip or acceptance gap; do not count it as a pass |
| A genuine native-platform difference | Whether the behavior is promised on the target platform | Retain validation on applicable platforms; add an equivalent, proven witness where needed |
| An external dependency failed, or the cause is unknown | Raw termination status, output, control experiments, and attribution limits | Retain the failure and assign an owner; implement only evidence-backed, bounded fixes or dispositions |

Shared setup failures need particular care. One setup failure can prevent many test bodies from running. Those observations count as test errors, but they do not establish the same number of independent product defects. The unexecuted test bodies also cannot be declared passing.

### 3.4 Test Effects Beyond Command Acceptance

A correct route in an `input action` receipt only proves that the command reached the relevant branch. The UI may not have consumed the state, or it may already have lost it. gda uses `game get`, actual signals from standard Controls, and screen-pixel checks to observe effects together. This exposes problems that an injection-receipt-only test cannot cover.

The broader principle is to choose observation points from the user's expected outcome. Read content back after a write. Check the destination of a workspace operation. Inspect artifacts and receipts after installation. Check owned-process termination and unrelated-process survival after lifecycle operations. For asynchronous browser, game-engine, and service operations, also define observation timing and the meaning of completion.

### 3.5 Control Test Environments and Evidence Contamination

Enabling UTF-8 mode for an entire suite can hide entry-point encoding defects. Overriding HOME, USERPROFILE, or data roots suite-wide can change path resolution, hide export templates, or make a dangerous write test appear correct. A case that needs an environment change should scope that control to its own invocation and temporary resources, and declare which condition it changes.

Parallelism also needs measurement. This case used four workers and grouped windowed tests that shared the desktop. Earlier macOS experiments observed time-budget contention when worker counts increased. The reusable lesson is to budget for the real load and isolate shared resources. Four is not a universal answer for every product and machine. Sharding and parallel optimizations should also preserve the complete selected set.

Every citable run should record at least its revision, command, interpreter and key dependencies, prerequisites and controls, selected/passed/failed/setup-error/skipped counts, warnings, skip reasons, and raw-result location. A targeted rerun is supplementary evidence; retain the first complete-run counts. Track identity mappings when tests are renamed, split, or added. Do not combine total passes from different periods into a new acceptance result.

## 4. Windows Cases: Which Fixes Are Worth Retaining?

### 4.1 UTF-8 Entry Points and Original Bytes Are Separate Contracts

Initially, default encoding affected Chinese and emoji CLI results as well as MCP schema startup. The fix made UTF-8 explicit at the real entry points and relevant I/O. Tests launched actual entry points under non-UTF-8 default conditions and checked both success and failure results. The product no longer needed users to run `chcp` or set an environment switch for those interfaces.

A separate defect concerned file copying. In [#1176](https://github.com/aigengame/godot-agent/issues/1176), the installer read bundled files as text and wrote them using default text behavior. Windows LF-to-CRLF conversion changed the artifact bytes. Later text reads normalized newlines again, causing content comparison to report “already current” incorrectly.

The fix stayed at the existing materialization boundary: read, compare, and write bytes; encode the version header separately as UTF-8 before concatenation. The bundled GDScript, hash pins, and version rules were unchanged. Tests covered first installation, drift repair, missing-module reconstruction, and no rewrite or mtime change for already-correct files.

Three separate requirements follow: protocol text uses UTF-8; byte contracts use byte I/O; existing user files follow their preservation and rollback contract. Global newline conversion or weakened hash pins would hide a real error. Git's LF policy for critical bundled source files also cannot replace the installer's byte-copy contract.

### 4.2 Adapt URIs, argv, and Host Paths at Their Own Boundaries

The root-directory defect in [#1111](https://github.com/aigengame/godot-agent/issues/1111) was more than a separator display issue. Drive file URIs were interpreted as incorrect local paths, and UNC authority had been lost. Failed parsing triggered working-directory fallback, so an otherwise successful operation wrote to an unselected project.

After the fix, real MCP tests created a scene from an advertised root, checked the actual write, confirmed explicit project-pin priority, and verified that other projects were unchanged. UNC parsing and routing evidence proves those boundaries only. Without engine execution on a real mounted share, it does not establish complete network-share support.

[#1112](https://github.com/aigengame/godot-agent/issues/1112) exposed a command-line representation problem. POSIX tokenization consumed backslashes in Windows paths. The final implementation preserved Windows override command text at the existing MCP launch boundary, quoted appended arguments through standard subprocess facilities, and launched with `shell=False`. Default invocation retained structured argv. No custom parser or DLL binding was introduced.

The lesson is to identify the layer the input already occupies: a JSON string, raw command line, argv list, or parsed options. An argument parser cannot recover boundaries lost before the input reaches it. New designs should reduce string concatenation. Existing override configurations should be adapted within their promised boundary without adding a whole shell language.

### 4.3 Permissions and Cleanup Both Need Resource Ownership

[#1153](https://github.com/aigengame/godot-agent/issues/1153) repaired eight access-denial fixtures while preserving product refusal behavior and original assertions. Its focus was real restrictions and their restoration lifecycle.

[#1152](https://github.com/aigengame/godot-agent/issues/1152) was a product defect. Restoration copied a read-only attribute onto an owned staging file. After refusal, unlink could not remove that temporary resource. The fix applied only to an exclusively created temporary file with established ownership, relaxing its write permission when needed for deletion. It preserved the target, a pre-existing same-name candidate, and unrelated sibling files.

This experience belongs in the initial side-effect contract: what resources are created, who cleans them up after failure, and what must never be modified. A Windows permission failure should not lead to changing ACLs across a directory tree or user files.

WinError 1314 during real symlink creation represented a permission prerequisite. The ordinary-permission complete run retained three explicit skips. An earlier one-off administrator validation was separate evidence. A local elevated check does not fill the execution gaps in an ordinary-permission full run, nor does it imply that the product should require administrator execution by default.

### 4.4 Transport Can Change; Lifecycle Must Be Proven

Windows Live reused the existing protocol and operation handlers, adapted communication through local TCP, and used dedicated locking and private discovery records for ownership. Public results used typed endpoints rather than disguising TCP addresses as socket paths. Fragmented receives, asynchronous readiness, large results, and disconnect behavior still needed real tests after the transport changed.

Process management must establish and retain ownership of the whole controlled tree. A Windows Job must take control of the execution chain before the engine can create descendants. The actual GUI/console-wrapper and Python-launcher topology also needs measurement. Killing the leader PID, scanning process names, or setting a process-group flag does not prove this contract.

Termination status has native differences too. A Windows exception status can appear as a positive integer: `3221225477`, for example, corresponds to `0xC0000005`. A rule that recognizes crashes only from negative exit codes misses that evidence. A successful stdout result cannot override abnormal termination either. Error classification should reflect the actual process state and preserve the limit that forced termination on Windows may prevent complete shutdown-log flushing.

### 4.5 External Engine Defects: Remove a Known Trigger and Preserve Attribution Limits

The investigation in [#1139](https://github.com/aigengame/godot-agent/issues/1139) found an upstream script-cleanup defect and a related trigger shape in gda's own payload. External root-cause analysis identified shutdown-time script-list release order: releasing the current script could also release its script base, while that base happened to be the saved next node in the traversal. The next access then used a freed object. gda's file-write module combined script-path inheritance with static state, which could keep the relevant references alive until shutdown.

The external analysis ran a small intervention experiment on macOS under memory-perturbation conditions. The original payload crashed in four of ten runs; removing that module's static state produced no observed crash in ten runs. This supports removing the trigger and shows why the fault cannot simply be called a Windows defect. It does not prove zero crash probability or replace independent Windows validation.

The bounded prevention moved file-write static staleness state onto the existing per-run instance, accessed through the existing `_frame` reference. Tests continued to prove that multiple instances within one run shared a token, external edits were refused, and a fresh run started uncaptured. A local structural check prevents the same trigger shape from re-entering the known bundled payload modules.

The change had causal evidence and fit runtime state ownership. It did not add retries, ignore termination status, copy engine cleanup logic, or change the engine version floor. Precise Windows stack identity still had attribution limits. Similar scripts in user projects were not covered by a claim that gda had fixed them.

To decide whether prevention will become a symptom-patch loop, ask: Is the causal chain explainable? Do control experiments support the intervention? Does the change have a clear owner? Do regressions preserve the original business semantics? Is the residual scope explicit? When that evidence is missing, retain the observation and fault rather than repeatedly adding waits, retries, or environment switches.

## 5. Deliver Incrementally, from Easier Work to Harder Work

Based on this work, a reusable delivery sequence is:

1. **Repair public entry points first.** Make encoding, project routing, and explicit launch configuration work correctly so later real validation has a trusted entry point.
2. **Correct basic test conditions.** Adapt native temporary directories, permissions, bytes, home resolution, and subprocess fixtures to prevent false failures from obscuring subsequent work. Keep unresolved product defects visible.
3. **Complete bounded resource operations.** Exercise existing public paths such as inert harness installation/removal, rollback, native export, and smoke tests.
4. **Complete the minimal runtime loop.** Verify daemon discovery, authentication, mutual exclusion, startup, readiness, one real operation, and full stop, together with owned-resource handling on failure paths.
5. **Extend operations and verify effects.** Reuse handlers to expose game, input, perf, diag, and logger operations, then validate windowed capture and UI effects.
6. **Close the integration work.** Reconcile actual evidence across platforms, run the complete selection, handle residual failures, align documentation and configuration, and check whether temporary gates can be removed.

Each slice has an independently verifiable outcome and regression checks for existing platforms. The overall plan owns scope and dependencies; tickets own small acceptance units; ADRs retain mechanism choices and later outcomes. The overall goal does not need to turn every new finding into another full-platform gate.

## 6. What Else Should Be Considered?

Future products can select the following topics according to their actual commitments. These are not claims already validated by this case, and they do not require a complete matrix to be built at once.

| Topic | When early consideration is useful | Minimal addition |
| --- | --- | --- |
| Supported versions and architectures | When promising an OS version, CPU architecture, or dependency floor | Record supported combinations and corresponding real-system evidence. Run a small experiment first at high-risk boundaries. |
| Packaging and installation | When distributing wheels, native binaries, or other packaged forms | Test installation, first startup, and resource materialization from the actual artifact, not only an editable checkout. Define symlink and critical-file newline policies. |
| Filesystem differences | When users explicitly require network shares, case-sensitive directories, long paths, or special Unicode names | Define input representations separately from actual I/O requirements. Select representative real-system cases. Do not expand one URI parsing test into complete storage support. |
| Upgrades and old state | When reading old installations, metadata, or long-running sessions | Verify old-state migration, version checks, one-time resynchronization, failure rollback, and repeated calls. |
| Concurrency and performance | When current critical paths have readiness, timeout, frame, or throughput goals | Measure budgets and resource contention under target load. Distinguish environment contention from functional failure. Do not promise identical performance numbers across platforms. |
| Executable documentation and configuration | When users configure the product through different shells or GUI clients | Check quoting, environment inheritance, binary selection, help/schema consistency, and translations. Keep user decisions in README; put mechanism details in development or configuration documentation. |

Windows CI was explicitly outside milestone #20. The case shows that fixed-revision, real local validation can establish credible, bounded evidence before platform CI exists. The cost is that the team must define evidence freshness and responsibility for revalidation. Whether to build CI depends on support commitments, change frequency, and verification cost. It should not become a retroactive completion condition for this work.

Evidence management also needs cost control. A repository usually needs decision rationale, essential compact evidence, and an index. Raw logs, dumps, and repeated experiments should normally remain in the local environment that produced them. Only evidence with significant preservation value should enter version control, after redaction, organization, and compression. APIs, tickets, ADRs, user documentation, and validation receipts each own their respective facts; avoid maintaining duplicate publication snapshots indefinitely.

## 7. Transferable Lessons

A technical product can improve multi-platform adaptability from the start by specifying representations, errors, state, side effects, and runtime prerequisites. Public interfaces and tests protect the common contract. A few adaptations with clear responsibilities implement the mechanisms that genuinely differ. Real user paths on actual platforms verify that the two are connected correctly.

Milestone #20 also shows that capability implementation, fixture validity, environment readiness, and final acceptance are different conclusions. Keeping their evidence boundaries clear lets a product continue delivering while it closes platform gaps, and keeps each new failure focused on the investigation and repair it actually needs.

## Case Sources and Review Scope

- [Milestone #20](https://github.com/aigengame/godot-agent/milestone/20), [#1109 overall design](https://github.com/aigengame/godot-agent/issues/1109), and [#1124 integration acceptance](https://github.com/aigengame/godot-agent/issues/1124). Current ticket state belongs to the tracker. This article uses fixed evidence and does not change those states.
- [Initial Windows audit](https://github.com/aigengame/godot-agent/blob/08de860aef9bf9c3512a614a6d0470e57aa684aa/docs/research/windows-platform-audit-2026-10-06.md) and [fast-tier classification retrospective](https://github.com/aigengame/godot-agent/blob/08de860aef9bf9c3512a614a6d0470e57aa684aa/docs/research/windows-fast-assessment-2026-10-10/README.md). They include historical decisions and old paths; this article does not treat them as current implementation specifications.
- [ADR-0045: core layering](https://github.com/aigengame/godot-agent/blob/08de860aef9bf9c3512a614a6d0470e57aa684aa/docs/adr/0045-python-core-splits-into-functional-packages-in-import-order.md), [ADR-0047: Windows Live adaptation](https://github.com/aigengame/godot-agent/blob/08de860aef9bf9c3512a614a6d0470e57aa684aa/docs/adr/0047-windows-live-uses-local-tcp-and-owned-session-adapters.md), and the [Windows development guide](https://github.com/aigengame/godot-agent/blob/08de860aef9bf9c3512a614a6d0470e57aa684aa/docs/windows-platform-development.md). Historical progress wording in the guide is not the basis for this article's current-state assessment.
- Specific cases: [#1110 UTF-8](https://github.com/aigengame/godot-agent/issues/1110), [#1111 roots](https://github.com/aigengame/godot-agent/issues/1111), [#1112 launch configuration](https://github.com/aigengame/godot-agent/issues/1112), [#1152 cleanup](https://github.com/aigengame/godot-agent/issues/1152), [#1153 permission fixtures](https://github.com/aigengame/godot-agent/issues/1153), [#1157 filesystem witnesses](https://github.com/aigengame/godot-agent/issues/1157), [#1176 byte copying](https://github.com/aigengame/godot-agent/issues/1176), and [#1139 bounded prevention](https://github.com/aigengame/godot-agent/issues/1139).
- The redacted local complete Windows e2e receipt at `08de860a` is summarized below. This article reviews existing records. It does not claim a fresh test run or an independent reproduction of the engine's internal fault.

### Complete Windows Run: Public Evidence Summary

The original draft linked to an ignored local receipt. To keep this Wiki page usable without publishing raw artifacts or private paths, its essential reproducibility and accounting details are included here.

Revision: `08de860aef9bf9c3512a614a6d0470e57aa684aa`, integration branch `codex/windows-platform-dev`.

Environment: native Windows; Python 3.13.7; pytest 9.0.3; pytest-xdist 3.8.0; Godot `4.6.3.stable.official.7d41c59c4`, explicitly configured through `GDA_GODOT` to the Windows console executable. The run used four workers with `loadgroup`, retained normal host profile and application-data roots, and used no observation probe, suite-wide home/data/encoding override, automatic retry, or source change.

Command, run at the repository root:

```text
uv run --frozen pytest -m e2e -n 4 --dist loadgroup -rs -p no:cacheprovider --basetemp=.audit-cache/1124-win-full-20261012-08de860a-tmp --junitxml=.audit-cache/1124-win-full-20261012-08de860a.xml
```

The complete selection ran once, starting at `2026-10-12T02:09:21Z` and finishing at `2026-10-12T02:24:57Z`. It selected 954 cases: 905 passed, one failed, zero setup or other errors, 48 skipped, and zero warnings. Duration was 936.03 seconds; process exit code was 1.

The retained failure was `tests/live/test_e2e_rendered_ui.py::test_action_state_changes_pixels_without_activation_but_action_events_activate`. The public action call returned `injection_route=action_state`, but the subsequent `game get` snapshot returned `polled=false`. The test failed before its later pixel and action-event assertions. The other three cases in that module passed. The evidence does not establish whether the cause was product behavior or test/desktop timing.

| Skip reason | Count |
| --- | ---: |
| Existing cases that explicitly use AF_UNIX | 42 |
| Real symlink-creation privilege unavailable, WinError 1314 | 3 |
| macOS bundle layout | 1 |
| Host-template export test has no Windows target | 1 |
| Flat XDG user-data shape | 1 |
| Total | 48 |

Of the original 80 failure/error IDs, 76 match current passes, three match native-symlink skips, and one is the alias case that was split into directory and file variants. The directory variant passed; the file variant retained the disclosed real-symlink prerequisite skip. The other renamed test, `test_two_windowed_clicks_leave_diag_errors_empty`, became `test_two_windowed_clicks_add_no_diagnostics` and passed. These mappings prevent a claim that all 80 original failures/errors were repaired executions.

This single run does not establish zero future intermittent faults, macOS/Unix regression at this revision, or complete #1124 acceptance. The supported rendered failure remains visible. Raw logs, JUnit, fixture directories, and detailed local results remain in ignored local storage and are not part of this Wiki publication.

Suggested review questions are whether the shared-contract table is sufficient to guide new APIs, whether tests and actual support scope remain distinct, whether the Windows cases transfer to other technical products, and which recommendations need further narrowing for a particular product.
