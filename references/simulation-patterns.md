# Adaptive Reasoning Lenses, Scope Strategy & Black-Box Entrypoints

Use this reference during Phase 1 (Attack Surface Mapping) and Phase 2 (Simulation Blueprint). Pair with [references/product-domain-playbooks.md](product-domain-playbooks.md) for domain-specific matrices and [references/language-testing-matrix.md](language-testing-matrix.md) for stack runners.

## 7 Adaptive Reasoning Lenses

Select **2 to 3 lenses** that fit the project and risk profile instead of running checklists mechanically:

1. **Systems Thinking:** Trace how individually valid components fail when composed (cache vs. DB, optimistic UI vs. retry queue, service worker vs. page tab, agent tool output vs. system prompt).
2. **Counterfactual Reasoning:** Break one core assumption at a time (*"What if the network drops right after commit?"*, *"What if permission is revoked mid-upload?"*, *"What if an LLM returns malformed JSON?"*).
3. **Boundary & Stress Analysis:** Probe min/max limits, zero, negative numbers, empty/null, huge bounded payloads, unicode/RTL/emoji, clock skew, DST transitions, and full queues/buffers.
4. **Inversion / Premortem:** Assume the product crashes, loses data, or leaks tenant secrets on launch day; work backward to the 3 most plausible failure chains.
5. **Causal / Root-Cause Analysis:** Trace surface symptoms down to the exact violated invariant or state transition so tests trap the root cause instead of a brittle symptom.
6. **Variant Analysis:** Once one flaw appears (e.g., missing tenant filter on Endpoint A, missing abort-cleanup in Command A, exported Activity A), sweep every analogous sibling within scope for the same defect class.
7. **Falsification:** Actively try to disprove the claim *"this flow is safe"* with the cheapest discriminating test possible; if an honest test stays green, record `rejected` cleanly.

## Scope-Cap & Attack-Surface Prioritization

On medium or large codebases, resist testing every screen or file shallowly:

1. **Pick Top 1–3 High-Blast-Radius Flows First:**
   - Authentication, authorization, multi-tenant isolation, or exported entrypoints.
   - Money, billing, inventory, ledger, precision math, or geometry kernels.
   - Irreversible/destructive state mutations, migrations, backfills, or external side effects.
   - Untrusted input parsers, deserializers, webhooks, or prompt/tool boundaries.
   - Cross-service / cross-language serialization, schema, and migration seams (polyglot monorepos: e.g., JS `Number` vs Go `int64`, Python `NaN` JSON, DB migration vs service models).
2. **Log Deferred Scope Honestly:** Every out-of-budget flow or sibling module goes into the Coverage Ledger as `not_tested` so nothing is silently forgotten.
3. **Variant Sweep Budget:** When a real bug is confirmed inside scope, test at least 1–2 closest siblings immediately and list remaining siblings in Next Actions.

## High-Yield Empirical Hunting Patterns (Priority Order)

When running deep or multi-wave hunts, prioritize techniques with the highest P0/P1 bug density per round before adding shallow breadth:

1. **Live Execution + Silent-Corruption Invariant Oracles:** Never treat `exit_code == 0` or `errors: []` as proof of correctness. Assert independent domain, physical, geometric, or conservation invariants on actual outputs (e.g., island/hole preservation, clearance bounds, ledger balance, operation ordering) to trap silent data or physical corruption.
2. **Real-Catalog & Parameter Matrix Sweeps:** Sweep realistic domain catalogs (all presets, tool/SKU libraries, materials, or roles rather than 2 toy fixtures) to expose hardcoded literal IDs, missing guard branches, and invalid cross-parameter combinations.
3. **Cross-Boundary Polyglot Parity Diffing:** Feed identical inputs through every layer that shares or mirrors logic (e.g., native backend vs. JS frontend simulator vs. host-bridge adapter) and diff outputs, warnings, and edge-case behavior to catch silent semantic drift.
4. **Silent Runtime Error-Channel Instrumentation:** Explicitly hook non-throwing error channels (`gl.getError()` after WebGL draws, browser `pageerror`/console traps, unhandled promise rejections, host API mock assertions) instead of relying on static code reading.
5. **Wave Diminishing-Returns Stop-Rule:** Favor distinct specialist lenses over adding overlapping generalist tracks. On multi-wave audits, when P0/P1 yield per 100 rounds drops sharply and >50% of new findings shift to P2/P3 polish, stop stacking blind discovery waves and pivot to **Fix + Re-Audit**.

## Universal Black-Box Track Entrypoints

When source code is unavailable (or testing a built artifact/running authorized target without code), skip unit tests and Gate 4 mutation checks and probe external contracts:

| Black-Box Target | Authorized Probing & Simulation Strategy |
| :--- | :--- |
| **Android APK Binary** | `apkanalyzer manifest print` / `aapt2 dump xmltree <apk> --file AndroidManifest.xml` (explicit + implicit `targetSdk < 31` exports), deep-link/Intent fuzzing, Maestro/UI Automator, seeded Monkey + bounded `logcat -d`. |
| **iOS App / Simulator Build** | `xcrun simctl` (openurl deep links, `privacy` revoke/reset, background/terminate lifecycle, push payloads) + bounded `xcrun simctl spawn <simulator_udid> log show --last 2m`. |
| **Running Web / REST / GraphQL API** | OpenAPI/Swagger schema fuzzing (`Schemathesis` against authorized local/staging target), synthetic 2-user IDOR checks, idempotency/double-POST bursts, malformed JSON/headers, HTTP 429/timeout observation. |
| **Compiled CLI Binary** | Exit-code matrix (`0`/`1`/`2`/`130`), TTY vs. piped stdin/stdout, flag precedence/conflicts, spaces/unicode/leading-dash (`-rf`) paths, `SIGINT`/`SIGTERM` mid-run cleanup, huge bounded stdin. |
| **Browser Extension (Unpacked)** | Inspect `manifest.json` (MV3 permissions, `web_accessible_resources`, CSP), simulate service-worker termination mid-task, test content-script message spoofing. |
| **Deployed Smart Contract (Local Fork)** | Fork pinned block locally (`anvil --fork-url ... --fork-block-number ...`), run ABI/invariant fuzzing (`forge test`), simulate flash-loan/reentrancy/rounding edge cases with zero mainnet impact. |
