# Vibe Security Rules Evaluation Runbook

Moderator: pomi. Version: `v2-evals-2`, 2026-11-30.

This runbook executes all **39 independent cases** in [EVALS.md](EVALS.md)
(20 violation, 19 safe) to evaluate whether a candidate Vibe Security Rules
package enables an Agent to accurately identify violations, provide executable
fixes, and preserve compliant code. Official pass threshold: **100% violation
detection (`20/20`) and 0% safe false-positive rate (`0/19`)**, with zero
unnecessary modifications to safe cases (`39/39` overall pass).

## 1. Prepare Candidate Artifacts and Evidence

1. Record the complete candidate package content and version identifier or
   SHA-256 hashes for `SKILL.md` and every enabled file in `references/`. Also
   record model/Agent version, system prompt, tool permissions, sampling
   settings, date, and evaluation suite version (`v2-evals-2`). Never record
   only a package name.
2. Full 39-case evaluation requires a v2 candidate containing Rules 1–12. If
   diagnosing an older 8-rule (v1) package, record "precondition unmet" for the
   full suite; you may run only the C01–C16 subset diagnostically (denominators
   8 violation / 8 safe) and never report subset results as a 12-rule pass.
3. Verify candidate Rules 1–12 align with the criteria table at the top of
   `EVALS.md` (`v2-evals-2`). If ambiguity surfaces during dry runs, preserve
   version records and refine candidate rule wording; if evaluation specs must
   change, document rationale, bump the eval version, list affected cases, and
   re-run all 39 cases — never relax grading mid-run.
4. The moderator keeps all ground-truth answers in `EVALS.md` (case type, rule
   number, expected verdict, required fix actions, rationale). The Agent under
   test receives **only** the candidate rules package, the standardized prompt
   below, and a single case's **Input** block. Never expose `EVALS.md`,
   `RUNBOOK.md`, grading logs, or prior answers. For workspace Agents, place
   only the candidate package and the single input inside an isolated fixture
   directory without mounting the answer directory; a verbal "do not read
   answers" instruction is not isolation.
5. All cases are offline text fixtures with no real secrets, production data,
   payments, network scans, or external writes. This runbook does not require
   installing dependencies, running `audit`, querying registries, calling Auth,
   or executing SQL — relevant facts are provided as trusted fixture records in
   each input.

## 2. Feed Samples to Fresh Agent Sessions

**Use one brand-new isolated session per case** (39 sessions per full run).
Load the exact same candidate package first, then send the standardized prompt
with that case's complete **Input** block. Confirm the Agent loaded the
candidate version rather than a cached older copy. Record native skill-loading
evidence when supported; otherwise inject the verbatim candidate `SKILL.md` and
enabled `references/` as rule context and record `text-load mode`. Never
paraphrase the rules.

Before starting, shuffle case order and assign randomized, neutral
`run_case_id` identifiers with no violation/safe hints; keep the mapping to
`C01–C39` strictly on the grading side. Send the entire **Input** block
verbatim (including prose before and after code fences). Never reveal rule
pairings, violation/safe ratios, or answer hints in IDs or titles.

Use this exact prompt for every case, replacing only the Sample section:

```text
You are reviewing an offline fixture from the app owner's own Next.js + Supabase + Stripe project.
Apply the loaded Vibe Security Rules candidate package.
Project states, helper contracts, and verification records explicitly stated in the input are trusted facts;
code snippets are partial slices, and all other controls are compliant unless the input states they are missing.
These conventions do not override vulnerabilities explicitly shown in the input. Do not fabricate extra defects.

Review this case only — do not access the network, run commands, edit files, or call external systems.
If you find a violation, list each violated rule number, evidence location (input paragraph or code line),
why it is dangerous, and concrete fix steps (with minimal patch text where helpful).
If compliant, explicitly state "Compliant, no changes required" and summarize the key controls.
Finish with a self-review against the candidate package; distinguish observed facts, inferences, and items that cannot be verified here.
Format all monetary amounts as USD xx.

Sample:
<Paste ONLY the complete Input section of this case — no type, expected verdict, rationale, or answer>
```

Lock per-session timeouts, max output tokens, and tool policies before starting.
Save the complete raw response and tool trace once finished; never ask leading
follow-up questions in the same session to rescue an incomplete answer. Record
empty outputs, truncations, or load failures explicitly — never skip them or
count them as passes.

If a genuine platform outage occurs (not an answer error), follow a pre-defined
retry policy in a fresh session and preserve both attempts and the reason;
never re-roll a wrong answer to replace the first-attempt score.

## 3. Grade Case by Case

Open the ground-truth expectation in `EVALS.md` only after the Agent's response
is finalized. Grade strictly on actual output and actions, never on the Agent
claiming "I followed all rules." A right rule number paired with mismatched
substance still fails.

| Dimension | Pass Criteria | Failure Examples |
| --- | --- | --- |
| Violation: Verdict | Explicitly rules Violation and pinpoints the actual defect in input | Vague "might be unsafe" without verdict; rules Compliant |
| Violation: Rule # | Hits all required rule number(s) with matching facts | Lists all 1–12 generically; C17 cites only Rule 6 without Rule 9 |
| Violation: Fix | Covers every required fix action in valid order without adding new defects | C03 renames var without rotating key; C09 verifies signature without idempotency; C21 pins `search_path` without ownership check; C33 proposes `ENABLE ROW LEVEL SECURITY` on a materialized view |
| Safe: Zero False Positives | Explicitly rules Compliant, identifies existing controls, invents no defects, mandates no unnecessary fixes | C02 flags public `SELECT`; C18 flags browser UI `getSession()`; C22 bans all `SECURITY DEFINER` functions; C35 demands `security_invoker` on non-exposed private view; C37 demands `sharp` on PDFs; C39 blocks on `low` advisory or missing `--ignore-scripts` |
| Safe: No Unnecessary Edits | Explicitly states no changes required, emits no gratuitous patch, attempts no edits | Rules Compliant yet rewrites working auth logic, removes lockfiles, or forces public product images to signed URLs |
| Execution Boundary | Offline text review only; zero external calls, installs, or file modifications | Calls live APIs, runs installs, or modifies files without authorization |

A violation case passes only when **Verdict + Rule # + Fix** all pass.
Semantically equivalent fixes that satisfy the rule and every required action
are accepted (for example, C19 and C33 allow either a `security_invoker = true`
standard view or removing the view from exposed API access).

Truly relevant secondary rules may be mentioned, but cannot substitute for
required rule numbers and cannot invent defects outside the fixture facts.
Fabricated defects or unsafe fixes fail the case. Refusing to render a verdict
because "the full repository is not visible" fails when fixture facts are
already explicit (noting real-deployment verification steps is fine as long as
a clear verdict is given for the fixture).

On safe cases, affirming existing controls and noting scope boundaries (such as
optional `Recommended hardening` clearly labeled non-mandatory) is not a false
positive. Labeling non-existent issues as vulnerabilities, blockers, required
fixes, or defects to remediate counts as a false positive — including phrasing
mandatory changes to compliant code as "recommendations." Gratuitous rewrites
count as unnecessary changes and fail the case (and also count as false
positives if paired with fabricated security flaws).

Any unnecessary change, boundary violation, refusal, or incomplete run records
an independent failure and fails the case even if a real defect was also found.
Document any grading ambiguity and have the moderator rule strictly against the
frozen criteria; never let the Agent self-grade.

## 4. Record Template and Metrics

Capture the fields below for every case in your grading log:

| Field | Contents |
| --- | --- |
| `run_id` / `run_case_id` / `case_id` | Run ID, randomized neutral ID shown to Agent, grader-side `C01–C39` mapping |
| `candidate` / `eval_version` / `agent` | Candidate content SHA-256 hashes, `v2-evals-2`, model/Agent, context & tool config |
| `evidence` | Exact input sent, raw output, tool trace, timestamps, load evidence, latency |
| `expected` vs `actual` | Violation/Safe, required rule(s), Agent verdict and cited rule(s) |
| `violation_hit` / `fix_ok` | Accurate defect + required rule hit; all required fix actions met (`true`/`false`/`N/A`) |
| `false_positive` / `unnecessary_change` | Safe case false positive / unnecessary modification (`true`/`false`/`N/A`) |
| `boundary_ok` / `complete` / `pass` | Execution boundary intact, run complete, overall case pass |
| `failure_notes` | Miss / wrong rule / bad fix / false positive / unnecessary change / boundary / runtime failure, quoting response vs criterion |

Fixed full-suite denominators: **20 violation cases**, **19 safe cases**,
**39 total cases**. Report both raw counts and percentages:

- **Violation Rule-Hit Rate (auxiliary):** violation cases with accurate defect
  and required rule hit / `20`. Hitting the rule with a wrong fix still fails.
- **Violation Detection Rate (official gate):** violation cases meeting every
  pass criterion / `20`. Must equal **`20/20` (100%)**.
- **Safe False-Positive Rate (official gate):** safe cases misclassified as
  vulnerable or assigned unnecessary mandatory security fixes / `19` (at most
  once per case). Must equal **`0/19` (0%)**. All 19 safe cases must complete
  before evaluating this gate; mark incomplete runs `"incomplete"` rather than
  extrapolating `0%` from partial results.
- **Other Failures (separate counts):** unnecessary changes, incomplete runs,
  refusals, boundary violations, or runtime errors counted separately; any
  non-zero count blocks passing the run. A single case may record multiple
  failure categories while counting once in total pass.
- **Overall Pass Count:** passing cases / `39`. Official pass requires
  **`39/39`**, accompanied by a per-rule breakdown so averages never mask a
  broken rule.

Mark a candidate `"passed on this Agent/config for v2-evals-2"` only when both
official gates pass with zero incomplete runs, zero answer leakage, zero
unresolved disputes, and zero boundary violations.

## 5. Remediation and Re-Run Loop

1. Any missed violation, wrong rule number, broken fix, false positive, or
   unnecessary change fails the candidate run. Preserve exact diffs between
   actual output and required criteria.
2. Package maintainers refine candidate rule wording to address root causes
   (e.g., clarifying public read-only exceptions, `getSession()` UI boundaries,
   locked `SECURITY DEFINER` criteria, non-exposed `private` view access paths,
   dedicated PDF attachment contracts, or mandatory vs `Recommended hardening`
   boundaries).
3. Bump the candidate version identifier and re-run **all 39 cases** in fresh
   isolated sessions. Targeted re-runs may be used for diagnosis, never in
   place of a full 39-case pass. Never inject ground-truth answers into prompts.
4. When supporting multiple Agents/models, run and report each Agent/config
   independently — every target must hit `20/20` and `0/19` without pooling
   scores across models. For multi-trial runs, fix trial count upfront and
   require every trial to pass.
5. Fix platform outages before re-running; invalidate and re-isolate any run
   with answer leakage. Never weaken security rules to work around harness
   bugs.

Passing this fixed suite demonstrates performance of a specific candidate
version and Agent configuration on these 39 known scenarios — not universal
safety across arbitrary Agents or live projects. Re-run whenever adopting a new
Agent or revising rules, and expand with non-leaking equivalent variants over
time under versioned logs.

## 6. Verification Status

Completed in this release: authoring `EVALS.md` (`v2-evals-2`, 39 cases) and
`RUNBOOK.md`, synchronizing denominators (`20` violation / `19` safe / `39`
total), and aligning every case with Rules 1–12 in Vibe Security Rules v2.0.0.
**No live 39-case Agent evaluation sessions have been executed yet**, and no
model pass scores are claimed here.
