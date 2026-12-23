# Test Quality Gates and Evidence Contract

Single source of truth for Phase 3 (Test Implementation), Phase 4 (Execution & Repeatability), and Phase 5 (Reporting).

## Test Quality Gates

Enforce all applicable gates before accepting any generated test or simulation (skip Gate 4 on `Black-Box Track` or `Quick Fast-Path`).

### Gate 1: Name the Break

State the exact production bug or broken invariant a test catches before writing its body:

- **Pass:** Catches a wrong branch, missing guard, race condition, broken state transition, tenant leak, or violated contract.
- **Fail:** Breaks only on intentional copy edits, private refactors, or constant renames (change detector). Rewrite around observable behavior.

### Gate 2: Independent Expected Values

Derive expected outputs independently of production code under test:

- **Deterministic code:** Use hand-derived literals, static fixtures, or a simple independent reference oracle (`expect(calcDiscount(100, 15)).toBe(85)` — never `expect(calcDiscount(100, 15)).toBe(applyRate(100, 0.15))`).
- **Stochastic / AI / ML code:** When exact literal output is non-deterministic, assert **checkable structural invariants or explicit rubrics** (valid JSON schema, bounded tool calls, required refusal/grounding citations, zero leaked PII, metric conservation) rather than brittle prose equality.

### Gate 3: Real Component and Complete Mock Gate

- Never assert that a mock was rendered or called as the sole proof of correctness. Assert real component behavior or state output.
- List the real dependency's side effects before mocking it; mock only the slow or external boundary below those side effects.
- Every mock response must carry the full realistic payload schema (including nullable/optional/error fields), not just the single happy-path field.
- If mock setup grows larger than the assertions, switch to an integration test with real components or ephemeral containers (`Testcontainers` / in-memory doubles).

### Gate 4: Mutation Check (`White-Box` Full Mode Only)

- **Gate 4a — Mental Mutation Check:** Verify at least one test fails if you mutate production code by: flipping boundary operators (`>` <-> `>=`, `<` <-> `<=`), deleting `null`/`0`/empty/auth guards, skipping state updates/rollbacks/cleanup, or returning a default/empty value early.
- **Gate 4b — Automated Mutation Escalation (Optional):** For high-stakes auth, billing/ledger, state-machine, or parser modules where coverage looks high, escalate to file- or diff-scoped automated mutation testing (`Stryker`, `mutmut`, `PITest`, `cargo-mutants`, `Infection`, `gremlins`) per [references/advanced-simulation-techniques.md](advanced-simulation-techniques.md).

### Gate 5: Determinism, Secrets, and Teardown

- **Determinism:** Pin RNG seeds, freeze clocks/timezones, and replace wall-clock sleeps (`sleep(500)`) with virtual clocks, fake dispatchers, or condition-based waits.
- **Teardown:** Restore every injected fault (network/proxy toxics, permissions, environment variables, temp files, DB/container state) in `finally`/`defer`/`afterEach` in the correct order.
- **Secrets & Environment Hygiene:** Never read or print `.env*`, `local.properties`, `google-services.json`, `GoogleService-Info.plist`, `*.jks`, `*.keystore`, `keystore.properties`, `secrets.properties`, `application-prod.*`, `*.pem`, `*.p8`, `*.p12`, `.npmrc`, `~/.aws`, `~/.netrc`, `id_rsa`, or host `env`/`printenv`. Scrub/override test env vars, use synthetic fixtures only, and redact tokens/PII from logs before reporting.

## 3-Tier Stack-Native CI Isolation Policy (`Hunt-Only` Mode)

Never drop uncompilable files outside source roots, never break main CI, and never modify build configs or git branches in `Hunt-Only` mode without explicit user consent and a clean-worktree check.

- **Tier 1 — Strict Expected Failure (`xfail` / `it.fails` / `withKnownIssue` / `pending`):** Use **only** for **deterministic `confirmed` (`3/3` fail)** reproducers on frameworks that support strict expected failure. CI stays green while the bug exists and automatically alerts when fixed.
- **Tier 2 — Opt-In Tag, Skip, or Build Exclusion (`//go:build bughunt`, `#[ignore]`, `@Tag("bughunt")`, `test.skip`):** **Mandatory** for all **`confirmed (intermittent)`** bugs (ban all `xfail` variants, including `strict=False`, which still flakes CI when `xfail_strict = true`) and for ecosystems without built-in strict `xfail`. Never emit unregistered custom markers/tags that break strict runners (e.g., `pytest --strict-markers`) in `Hunt-Only` mode—use native `skip` or env-gated `skipif` instead.
- **Tier 3 — Copy-Paste Patch / User-Approved Branch & Zero-Test Legacy Rule:** Last resort when neither Tier 1 nor Tier 2 exists cleanly without mutating tracked build files. On a legacy repo with zero existing tests in `Hunt-Only` mode, you may run an ephemeral reproducer in a disposable temp dir (deleted in Gate 5 teardown) using a zero-install host stdlib runner to earn `confirmed` runtime proof, then deliver it as a Tier 3 copy-paste patch (if execution requires installing packages or editing build configs, stay `static_only` / `indication` and mark runtime proof `blocked`).

See [references/language-testing-matrix.md](language-testing-matrix.md) for the exact isolation syntax and run commands across all 15 ecosystems.

## Evidence and Verification Status Contract

Tag every finding with `status`, `horizon`, `severity`, `confidence`, and `provisional` (when missing runtime facts could shift the tier). Never conflate Severity with Confidence.

### Verification Status (`status`)

- **`confirmed`:** Direct executed test, simulation, or runtime log proves `Trigger -> Mechanism -> Impact` consistently (`3/3` fails on deterministic async/UI checks). Never use `confirmed` for runtime crashes inferred only from static reading. A local test that mocks an unavailable host runtime, OS, or native API can confirm pure-logic defects only—keep host-dependent crashes as `indication`/`needs_validation` (`provisional: true`) with `External target NOT PERFORMED`.
- **`confirmed (intermittent)`:** A deterministic test harness (passing Gate 5) catches a real nondeterministic app race or probabilistic failure across repeated runs (always record exact ratio, e.g., `1/3 failed` or `fail rate 3/10`).
- **`indication`:** Clear static contradiction or missing guard observed directly in source code, manifest, or config, while runtime execution has not occurred.
- **`test_flaky`:** Failure stems from unstable test setup, unseeded randomness, wall-clock timing, or dirty shared state. Fix the test harness before judging the product.
- **`needs_validation`:** Plausible logic gap or `future_scenario` requiring a discriminating test, emulator, or sandbox run to confirm.
- **`rejected`:** Hypothesis disproved by an executed honest test (passing all applicable gates and staying `GREEN`) or direct code evidence. Always record the counterevidence.

### Stochastic & Eval Verification (AI / LLM / Agentic / ML Systems)

Binary `3/3` rules break on inherently probabilistic systems. For LLM, RAG, agentic, or ML workflows:

- Measure both **`pass@k`** (capability: probability at least 1 of $k$ trials succeeds) and **`pass^k`** (reliability: probability all $k$ trials succeed without violating safety/format invariants).
- Always log the exact **model ID, temperature, seed (if supported), dataset/fixture slice, and exact trial ratio** (e.g., `7/10 passed; 3/10 leaked tool schema`).
- Classify consistent invariant breaches as `confirmed`, partial stochastic breaches as `confirmed (intermittent)` with rate, and unstable eval prompts/judges as `test_flaky`. Report hard safety/security invariant breaches (system prompt/PII/tenant leaks, unauthorized tool calls) as standalone `P0` findings where any `>0/k` breach blocks `PASS`, and require `0/N` with `N >= max(10, ceil(3 / observed_fail_rate))` (i.e., `ceil(3 * trials / failures)`) rather than `pass^3` to mark `fixed`.

### Re-Audit & Regression-Promotion Protocol (Include ONLY on Re-Audits)

- **Mode:** Declare `Re-Audit (read-only prod; test-promotion edits authorized)` when verifying user-applied fixes and promoting isolated reproducers to permanent CI.
- **Delta tags:** `fixed` (passes `pass^3`, or `0/N` with `N >= max(10, ceil(3 / observed_fail_rate))` for `confirmed (intermittent)`, stochastic, or safety breaches, plus full suite green) · `persists` (still fails on same root cause; keep isolated in `T1`/`T2`) · `new` (regression or newly found defect) · `flaky` (classify `confirmed (intermittent)` vs `test_flaky`) · `not_rechecked` (outside scope).
- **Promotion steps (for `fixed` findings only):** (1) Run prior reproducer (`T1` expecting `XPASS`; `T2` via opt-in flag expecting `PASS`); (2) strip `T1`/`T2` wrappers and move files out of excluded paths (e.g., `test/bughunt/`); for `T3` patches/branches, apply or cherry-pick the reproducer into the test suite before Step (3); (3) run the **default CI command** (no opt-in flags) confirming the promoted test **explicitly executed** (non-skipped) across `pass^3` / `0/N` plus full suite green; (4) run a quick Gate 4a mental mutation on the fix diff to ensure guards were not weakened.
- **Table column:** Insert `| Delta & Promotion |` right after `ID & Tier / Status` (e.g., `fixed -> promoted to CI` / `persists -> kept T2`).

### Severity (`P0`–`P3`) vs Confidence (`low` / `medium` / `high`)

- **`P0` (Critical):** Crash on core flow, data/financial loss or corruption, auth/tenant/security bypass, exported-component exploit, or critical safety/contract invariant breach. A `P0` with `low` confidence (`provisional: true`) still demands urgent verification—never silently downgrade it.
- **`P1` (High):** Major broken feature, state corruption under common edge cases (offline, process death, double-submit, schema drift), or high-likelihood logic flaw.
- **`P2` (Medium):** Recoverable disruption, edge-case UI/a11y/i18n defect, or bounded error-handling gap.
- **`P3` (Low):** Minor polish or cosmetic issue.
- **`horizon`:** `current_issue` (broken under current code/inputs) or `future_scenario` (latent break under scale, fault, OS kill, or extreme inputs).
- **`confidence`:** `high` (executed reproducer or unambiguous code proof) · `medium` (strong static or partial runtime signal) · `low` (inferred or host-dependent gap pending runtime verification).

### No Minimum Bug Quota

Never pad empty severity tiers or fabricate nitpicks. If all tested invariants hold, report `Verdict: PASS (within tested scope)` and let the Coverage Ledger show what was `tested`, `static_only`, `not_tested`, or `blocked`.

## Universal Compact Bug-Hunt Report Template

Adapt commands and teardown to the active domain playbook (never leave unrelated platform commands in the report). Include the `| Delta & Promotion |` column (right after `ID & Tier / Status`) **only** on Re-Audits.

```markdown
## Bug-Hunt & Simulation Report: <Project / Feature>

- **Verdict:** <PASS (within tested scope) | NEEDS FIXES | BLOCKED ON RUNTIME VERIFICATION> *(never emit PASS when the user's primary target was NOT PERFORMED)*
- **Mode & Track:** <Hunt-Only (read-only prod) | Hunt-and-Fix | Re-Audit (read-only prod; test-promotion edits authorized)> · <White-Box | Black-Box>
- **Environment:** <Local runner executed / Static analysis only / External target NOT PERFORMED — combine states when both apply>
- **Lenses Applied:** <2 to 3 selected reasoning lenses>

### Coverage Ledger

| Area / Flow | State | Evidence / Scope Notes |
| :--- | :--- | :--- |
| <Flow 1> | `tested` | <N tests/simulations executed locally> |
| <Flow 2> | `static_only` | <Files inspected; runtime/target run NOT PERFORMED> |
| <Flow 3> | `blocked` | <Blocked by Safety Gate / missing credentials / missing host app> |
| <Flow 4> | `not_tested` | <Deferred by scope cap for next pass> |

### Review Focus (Top 5 Uncovered Failure Modes)

1. <Failure mode 1 -> expected safe behavior>
2. <Failure mode 2 -> expected safe behavior>
3. <Failure mode 3 -> expected safe behavior>
4. <Failure mode 4 -> expected safe behavior>
5. <Failure mode 5 -> expected safe behavior>

### Findings

| ID & Tier / Status | Horizon | Trigger -> Mechanism -> Impact | Fact vs Untested | Reproducer / Pass-Fail Test |
| :--- | :--- | :--- | :--- | :--- |
| `F-001` (`P0` / `confirmed`, high) | `current_issue` | <Trigger> -> <Mechanism> -> <Impact> | **Fact:** <Executed command + observed result> · **Untested:** <Remaining scope, or None> | <Isolated test name/path + pass criteria> |
| `F-002` (`P1*` provisional / `indication`, medium) | `future_scenario` | <Trigger> -> <Mechanism> -> <Impact> | **Fact:** <Exact file:line observed> · **Untested:** <Runtime/target proof needed> | <Discriminating simulation + pass criteria> |

### Prepared Suite, Commands, and Teardown

- **CI isolation used:** <3-Tier policy per language-testing-matrix.md; list per-package `<pkg>: <T1/T2/T3>` on polyglot monorepos>
- **Run local unit/simulation suite:** `<exact detected local command(s), per package if monorepo>`
- **Run external target verification (if applicable):** `<pinned domain target command per product-domain-playbooks.md>`
- **Bounded telemetry/log capture:** `<non-hanging domain capture command>`
- **Teardown:** `<exact state/network/permission/container restore sequence>`
- **Repeatability check:** `<3x deterministic repeatability | pass^3 fix gate | pass@k / pass^k eval config>`

### Prioritized Next Actions

1. <Highest-priority P0/P1 fix or runtime verification>
2. <Variant sweep on sibling modules/endpoints within scope>
3. <Promote verified reproducers into permanent regression suite>
```
