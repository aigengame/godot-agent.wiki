# Case Study: Tests That Could Not Fail or Added Nothing (gda Test Architecture Refactor)

**Case study · 15 October 2026**

This article records the cases behind the gda
[test standards](https://github.com/aigengame/godot-agent/blob/main/docs/test-standards.md).
The standards state the rules in general terms. This page keeps the evidence: which tests
had each defect, how the defect was found, and what changed. It reviews
[milestone #22](https://github.com/aigengame/godot-agent/milestone/22) ("gda test
architecture"): the records
[#1212](https://github.com/aigengame/godot-agent/issues/1212) and
[#1213](https://github.com/aigengame/godot-agent/issues/1213), and their eight pull
requests. Each statement is limited to the cited revisions. Test names are as they were at
the integration head
[`6f812bb17`](https://github.com/aigengame/godot-agent/commit/6f812bb17); later work can
rename or delete them.

## 1. Background

A review of `tests/` on 2026-10-15, at main `da76af0b4`, measured three problems:

- **No shared Live invocation module.** The Headless tests ran a command through
  `invoke_cli`. The Live tests had no equivalent: 200 direct calls of the low-level
  `inject_live_runner` each staged a reply, ran the CLI and parsed the result, and eight
  private helpers wrapped the same steps.
- **Shared rules restated per command.** The 19 Live leaf commands share five rules: no
  daemon, no project, an unsupported platform, a relayed Live error, and a Live error code
  that is not registered. Each command had its own copies of these tests, and not every
  command had every copy.
- **e2e tests whose result did not depend on the engine.** The e2e tier ran against a
  stand-in executable that records the calling test and exits 1. 51 cases passed. 46 of
  them never called the stand-in: 29 whole functions (42 cases) and 4 cases of 2
  parametrized functions. The other 5 called the stand-in and passed anyway.

Two records addressed this. #1212 added the Live invocation module, one table per shared
rule, and migrated the remaining Live tests
([#1215](https://github.com/aigengame/godot-agent/pull/1215),
[#1216](https://github.com/aigengame/godot-agent/pull/1216),
[#1217](https://github.com/aigengame/godot-agent/pull/1217),
[#1218](https://github.com/aigengame/godot-agent/pull/1218),
[#1219](https://github.com/aigengame/godot-agent/pull/1219)). #1213 removed or corrected
weak, redundant and misplaced tests
([#1220](https://github.com/aigengame/godot-agent/pull/1220),
[#1221](https://github.com/aigengame/godot-agent/pull/1221),
[#1222](https://github.com/aigengame/godot-agent/pull/1222)).

Results:

- Direct calls of `inject_live_runner`: 200 → 17. Each remaining call has a comment that
  says why it cannot use `invoke_live`. The eight private helpers are gone.
- 42 per-command tests were replaced by 115 rule-table rows and 8 log-operation rows.
- Of the 29 engine-free e2e functions, 6 were deleted and 23 (36 cases) moved to the fast
  tier. The e2e tier went from 975 to 933 cases.
- One product defect was found and fixed: `logger tail` reported a contract violation as
  an empty log.
- `src/` changed in one field (`LoggerTailResult.records`) and one comment.

## 2. How the defects were found

### 2.1 A rule table with a coverage guard

Each shared Live rule became one test, parametrized over a table of the smallest argv for
each Live leaf (`LIVE_LEAVES` in `tests/live/test_live_rules.py`). A guard reads the
command tree and fails when a Live leaf has no row, or a row names a command that is not a
Live leaf. Its messages were checked with two mutants: `Live leaves with no row: ['game
rect']` and `rows that are not Live leaves: ['scene get']`.

The first run of rule 5 failed on the `logger tail` row. No per-command test had covered
that combination.

### 2.2 The stand-in engine run

`GDA_GODOT` pointed to a script that appends `$PYTEST_CURRENT_TEST` to a log and exits 1.
A passed case whose id is not in the log started no engine. A passed case whose id is in
the log passed although the engine did nothing. The first measurement defined the scope
of #1213 part A; later runs confirmed each fix. After #1222, a full run of 933 cases had 5
passes: the 4 mixed parametrized cases, and one control test that asserts that the engine
does not complete.

### 2.3 Mutant checks

Each PR made the code under test wrong on purpose and recorded which tests failed and on
which assertion. Two practical points came out of this:

- CPython reuses a cached `.pyc` when the source keeps its size and its modification time
  in whole seconds. A same-length mutant made in the same second does not run. Each mutant
  run cleared `__pycache__` first.
- A failure on the wrong assertion is not evidence. Section 3.5 has a mutant that failed
  for another reason until the test was corrected.

### 2.4 Assertion-by-assertion comparison

Before a test was deleted, each of its assertions was compared with the test that was to
hold it. The reviews of several PRs also compared test definitions and assertion nodes
before and after with an AST inventory. For example, in the `input` tests the assertion count went from 376 to
392, because three deleted helpers had held assertions that now stand at each call site.

## 3. Defects and cases

### 3.1 The expected value came from the code under test

`test_build_result_wraps_payload_in_the_sentinel_with_trailing_newline` built its expected
text from the sentinel constants. With the mutant `RESULT_END = "<<<GDA:FIN>>>"`, it and
the round-trip test both passed: the writer, the reader and the expectation changed
together. It now compares with a literal text, and fails under the same mutant (#1221).

### 3.2 The assertion was weaker than the claim

- `"_input" in flat` was true when the help named only `_gui_input`. A mutant that changed
  each whole-word `_input` to `_gui_input` passed. The test now matches
  `(?<!\w)_input(?!\w)` (#1221).
- `test_bare_version_stays_the_human_one_liner` asserted a prefix of the version line.
  `test_root_version_option_prints_package_version` asserts the exact line, so the prefix
  test was deleted (#1221).
- Nine argv tests of `script set` and `shader set` asserted only exit 2 and no engine
  call. An unknown option gives the same result, so the tests could not find a changed or
  removed refusal. One `--params-json` table now asserts `invalid_params`, the literal
  message and no engine call: 12 rows, 6 inputs on 2 commands. A parity test holds that
  the argv channel reports the same sentence. Mutants: a reworded message 3 or 5, `has_search = search is not None`, and a removed `end_line` refusal, which failed on
  `fake.calls == []` (#1220).
- Three Live tests of a missing project asserted only a non-zero exit. The rule table
  asserts exit 4 and `project_not_found` (#1216).

### 3.3 The input did not have the shape that the test named

`test_script_validate_does_not_refuse_a_colon_bearing_path_as_virtual` and
`test_a_colon_bearing_filesystem_path_is_not_treated_as_virtual` said that a filesystem
path that contains `://` is not engine-virtual. Their input, `outside:/deck.gd`, did not
contain `://`. Both passed a mutant in which `is_engine_virtual_path` accepts any path that
contains `://`. The inputs are now `outside://deck.gd` and `weird://deck.gd`, and both
tests fail that mutant (#1222).

### 3.4 The test passed when its subject did not run

- The 29 engine-free e2e functions of section 2.2. Six had a fast test that held the same
  claim and were deleted. The other 23 moved to the fast tier with no change to their
  assertions (#1222).
- `test_script_run_reports_the_engine_data_path_of_a_default_run` did not check that the
  script ran. It now asserts that `exit_status` is 0 (#1221).
- `test_script_run_strict_fails_on_an_explicit_non_zero_quit` and
  `test_script_run_strict_failure_under_a_root_reports_the_placement_it_ran_with` expected
  a failure. The stand-in exits 1, as the script's `quit(1)` does, so the tests could not
  tell a script that ran from an engine that ran nothing. They now assert the line that
  the script prints in `diagnostics` (#1221).
- `test_malformed_param_fails_promptly_not_as_timeout` passed with the `operation_failed`
  that the stand-in gives. Godot 4.6.3 gives `invalid_path`, which the test now asserts
  (#1221).

Under the stand-in, the four corrected tests fail on their new assertions:
`'operation_failed' == 'invalid_path'`, `1 == 0` on `exit_status`, and twice the missing
line in `diagnostics`.

### 3.5 A fault injection could not trip

The diag test of the no-launch behaviour patched the module's launch function after it
built the daemon server. The server keeps the launch function that it receives at
construction, so the patch had no effect and the test could not fail.

The log-operation table (`LOG_OPS` in `tests/daemon/test_daemon_log_ops.py`) gives the
server a failing launch function through its `launch` parameter. The first version of the
mutant check still failed for another reason: without a harness listener, the server
asserts `self._harness_listener is not None` before it calls the launch function. The row
now also gives the server a listener, and the launching mutant fails with `Failed:
logger-tail launched an Engine session` (#1216).

### 3.6 A test restated a claim that another test at the same layer held

#1221 deleted these tests after an assertion-by-assertion comparison:

| Deleted | Held by |
| --- | --- |
| `test_params_json_validation_error_is_also_rendered_clean` | `test_params_json_does_not_leak_the_callers_other_field_value`: the same call with one more field, the same message, no pydantic dump |
| `test_render_engine_version_renders_the_one_line_version_string` | The `info` row of the human-output table, which asserts the exact text |
| Two export tree mutation tests (directory link, unreadable inode) | The Project tree inventory tests of the same two scenarios |
| `test_info_tracer_real_chain`, with its module | `test_info_over_stdio_reports_engine_version`, once for each protocol era |

Two loops that compared three identical `res://` containment envelopes were replaced by
`test_the_three_gates_now_emit_ONE_envelope`, which asserts the fields once.

In #1216, a deleted `logger tail` dead-session test also asserted `level == "error"`. The
comparison found that `test_logger_tail_reads_structured_records_from_the_log` holds that
assertion before the test was deleted.

### 3.7 A shared rule was restated per command

The five Live rules had per-command copies, and the copies did not cover each command. The
`logger tail` result model gave `records` a default value, so a reply with no `records`
validated as an empty result. A Live error whose code is not registered, relayed with exit
0, therefore reported success with `{"records": []}`. The rule-5 row found it. #1216 made
`records` required, which changed the published output schema in one place, and deleted
42 per-command tests: 13 no-daemon, 3 no-project, 2 unsupported-platform, 16
registered-error relay and 8 log-operation tests.

The same defect had already shown in #1215: under a mutant that staged an empty payload,
`test_logger_tail_passes_level_and_limit_through` passed, because an empty `logger tail`
payload validated as an empty result.

Each rule table was checked with one mutant per rule. Each mutant broke one leaf, and only
that leaf's row failed.

### 3.8 Tests copied the invocation steps

The eight private helpers were `_find` (game), `_reject`, `_input_json` and `_input_text`
(input), `_window` and `_recorded_window` (perf), `_await_capture` (screen) and
`_live_failure` (human failure output). #1212 deleted them or folded them into
`invoke_live`.

- `_input_json` and `_input_text` staged a reply, ran the CLI and asserted exit 0. That
  assertion now stands at each call site. The two assertions of `_reject` moved to
  `_invalid_params_message`, a pure helper that stages nothing and runs nothing (#1218).
- Pure argv builders and pure assertion helpers stayed, because they stage nothing and run
  nothing.
- The 17 direct calls that remain serve several CLI invocations from one fake, or drive a
  recipe directly. Each one has a comment that says which.

The mutant check of the module showed which tests depend on the staged payload. When `invoke_live` staged `{}`
instead of the given payload, 16 of 51 tests failed. The 35 that passed did not read the
payload. The four contradictory-pair tests passed because an empty payload is also a
contract violation: the expected outcome coincided with the mutant's outcome (#1215).

### 3.9 Docstrings and comments stated what the tests did not do

- After #1216 moved the no-daemon tests into the rule table, six module docstrings (game,
  input, screen, logger, diag, `daemon wait-ready`) still said that the module ran the
  real `DaemonRunner` with no daemon. The `tests/live` package docstring counted 149
  direct calls (#1217, #1218, #1219).
- The export tree mutations docstring said "These ten stay HERE". The module had 14 tests,
  then 12 (#1221).
- After #1222 moved tests to the fast tier, module docstrings and comments still said that
  those tests need a real engine.

## 4. Checked and kept

Not every candidate was a defect. These were checked and kept:

- **One claim at two layers.** The Live number scan tests beside the model tests that
  refuse the same values; the MCP project resolution tests at the server and at the tool
  (#1213).
- **A twin with another input.** Three `script validate` e2e tests had proposed fast twins.
  The twins used a path that no project owns, did not assert that the message names the
  resolved project, or had no `://` input. The e2e tests moved to the fast tier instead of
  being deleted (#1222).
- **A path that the row does not take.** The `perf monitors` rule row has no `--frames`,
  so it covers only the snapshot path. The no-daemon test of the window path stayed,
  because that path makes its own exchange with the daemon (#1219).
- **Mixed parametrized functions.** Two `res://` containment functions have 4 cases that
  start no engine and other cases that do. They stayed in the e2e tier.
- **A control.** `test_control_unprotected_launch_really_does_die_on_the_restriction`
  calls the stand-in and passes, because it asserts that the engine does not complete.
- **A moved test that skips in pull request CI.** The pull request job runs the fast tier
  on Linux only. `test_a_root_whose_derived_data_path_is_blocked_is_refused` skips there,
  because the flat XDG layout makes the derived path the root. The job reported 35 of the
  36 moved cases as passed. It also skips on Windows: there gda sets `%APPDATA%` to the
  root, and the derived path is `%APPDATA%`. So it runs only on macOS, and its e2e version
  skipped on the same platforms. The maintainer decided to keep it in the fast tier.
  Because the pull request job runs only on Linux, the absent-artifact smoke test was
  deleted instead of moved: its module runs only on macOS and Windows (#1222).

## 5. Transferable lessons

- **A green test is evidence only after it has failed against a wrong subject.** Every
  test in section 3 had passed review and CI. That showed only that the code and the test
  agreed. The mutant checks and the stand-in runs showed whether a test could disagree.
- **Read why the test failed, not only that it failed.** A mutant that fails on another
  assertion, or whose outcome coincides with the expected outcome, proves nothing about
  the claim.
- **A shared rule needs one table and a guard.** Per-command copies cannot show a command
  that has no copy. The table found a product defect on its first run.
- **Measure the tier.** A marker says what the author intended. The stand-in run shows what
  the test does.
- **When a test moves, check where it runs.** A test that skips on the CI platform gives no
  evidence there.
- **A docstring is part of the test.** When tests move or go away, the text that describes
  them must change in the same PR.

## Case Sources and Review Scope

- Records: [#1212](https://github.com/aigengame/godot-agent/issues/1212),
  [#1213](https://github.com/aigengame/godot-agent/issues/1213) and
  [#1214](https://github.com/aigengame/godot-agent/issues/1214) (the test standards).
- Pull requests: #1215–#1222, linked in section 1. Their descriptions hold the mutant
  tables, the stand-in results and the per-test deletion lists that this page summarizes.
- Code: the integration head
  [`6f812bb17`](https://github.com/aigengame/godot-agent/commit/6f812bb17), for example
  [`tests/live/test_live_rules.py`](https://github.com/aigengame/godot-agent/blob/6f812bb17/tests/live/test_live_rules.py)
  and
  [`tests/daemon/test_daemon_log_ops.py`](https://github.com/aigengame/godot-agent/blob/6f812bb17/tests/daemon/test_daemon_log_ops.py).
- Evidence limits: the stand-in runs and mutant checks ran on macOS with Godot 4.6.3. The
  Linux evidence is the pull request CI fast-tier job and one CI run of the e2e tier. The
  native Windows run of the e2e tier and of the 36 moved cases, at the integration head
  `f046786c6`, is reported on
  [PR #1224](https://github.com/aigengame/godot-agent/pull/1224).
