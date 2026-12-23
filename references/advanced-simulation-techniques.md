# Advanced Simulation & Adversarial Testing Best Practices

Load during Phase 2–3 when hand-written example tests are not enough to uncover deep logic, concurrency, protocol, memory, or resilience defects.

## Technique Selection Matrix

| Target Risk / Code Shape | Best Technique | Mandatory Bounded Budget |
| :--- | :--- | :--- |
| Parsers, serializers, pricing/math, geometry, state machines | **Property-Based & Stateful Model Testing (PBT)** | 100–500 examples, pinned seed |
| Critical business logic with high coverage that still ships bugs | **Automated Mutation Testing (Gate 4b)** | Target file or git diff ONLY (never full repo) |
| Async queues, retries, caches, locks, timers, schedulers | **Deterministic Simulation Testing (DST) & Interleaving Checkers** | Virtual clock + seeded PRNG + `<= 3` threads for Loom |
| Untrusted binary/text parsers, FFI, `unsafe` Rust, C/C++, smart contracts | **Coverage-Guided Fuzzing & Sanitizers** | `<= 30s–60s` (`-fuzztime=30s` / `-max_total_time=30`) |
| REST, GraphQL, gRPC, Protobuf, event-driven microservices | **Contract & Schema Fuzzing** | Local/staging schema bounds, synthetic auth |
| Network calls, DB connections, webhooks, file I/O | **Local/CI Fault Injection & Chaos** | Bounded faults with mandatory `finally`/`afterEach` teardown |
| Caches, long-lived workers, regex/parsers, FD/handles | **Resource-Leak, Bounded-Soak & Complexity-DoS** | Bounded $N$ iterations + hard `1–2s` timeout ceiling |
| SSRF, path traversal, zip-bombs, ReDoS, JWT/OAuth | **Safe Local Security Reproduction** | Ephemeral loopback/temp-dir canaries & synthetic keys only |

## 1. Property-Based Testing (PBT) & Stateful Model Checking

Instead of guessing 3 edge values by hand, declare invariants that must hold across hundreds of generated inputs and let the engine shrink counterexamples:

- **Round-Trip / Inverse:** `decode(encode(x)) == x`, `deserialize(serialize(s)) == s`, `mm_to_inch(inch_to_mm(v)) ≈ v`.
- **Idempotency:** `f(f(x)) == f(x)` (API retries, webhook deduplication, DB backfills, formatters).
- **Differential / Oracle:** Compare a fast/optimized implementation against a tiny brute-force reference model (independent of production code—satisfies Gate 2).
- **Conservation / Algebraic Invariants:** $\sum \text{debits} = \sum \text{credits}$; total inventory never negative; sorted output is a permutation of input.
- **Stateful Command-Sequence Model:** Generate random sequences of actions (`create`, `update`, `cancel`, `retry`, `delete`, `undo`) against both the System Under Test and a simple in-memory state machine, asserting invariants after every step (`Hypothesis RuleBasedStateMachine`, `fast-check fc.commands`, `Foundry invariant_*`, `PropCheck`/`PropEr` `proper_statem`).
- **Freeze Shrunk Counterexamples:** Whenever PBT finds a break, print the seed and commit the shrunk minimal counterexample as a deterministic unit regression (`@example(...)` / pinned seed).

## 2. Automated Mutation Testing (Gate 4b Escalation)

Escalate from mental Gate 4 to automated mutation on high-stakes auth/ACL guards, billing/discount math, state-transition validators, and security parsers:

- **Scope strictly to target files or git diffs:**
  - JS/TS: `npm exec --no -- stryker run --mutate src/checkout.ts`
  - Python (POSIX/WSL only): configure `paths_to_mutate = ["app/billing.py"]` under `[tool.mutmut]` in `pyproject.toml` (requires user consent + revert in `Hunt-Only`) and run `mutmut run "app.billing.*"` (`--paths-to-mutate` is `mutmut` v2 only)
  - Rust: `cargo mutants --file src/pricing.rs`
  - JVM: `mvn pitest:mutationCoverage "-DtargetClasses=com.app.Billing*"` (quoted for zsh & PowerShell 5.1)
  - PHP: `vendor/bin/infection src/Billing.php` (legacy `< 0.34.0`: `--filter=src/Billing.php`)
  - Go: `gremlins unleash ./internal/billing`
- **Triage Surviving Mutants Honestly:** Separate *(a) real uncovered logic gap* (write a Gate-1 test to kill it) from *(b) equivalent mutant* (behaviorally identical; document and skip—never write brittle change-detector tests just to hit 100% mutation score).

## 3. Deterministic Simulation Testing (DST) & Concurrency Interleaving

Eliminate wall-clock flakiness and expose rare timing bugs deterministically:

- **Virtual Clock:** Replace `now()` and `sleep()` with controllable clocks (`Clock.fixed`, `FakeTimeProvider`, `tokio::time::pause()`, Go `testing/synctest`, `vi.useFakeTimers`, `TestClock`). Test DST transitions, leap days, JWT/TTL expiry races, and exponential backoff in milliseconds.
- **Single Seeded PRNG:** Thread one explicit seed through all jitter, shuffling, synthetic IDs, and fault schedules; always log the seed on failure so any run replays identically.
- **Systematic Interleaving Checkers:** When `3x` repeatability misses rare thread races, use deterministic schedule explorers (`Loom`/`Shuttle` in Rust, `Lincheck` on JVM/Kotlin, `Concuerror` on Elixir, `Coyote` on .NET, or `go test -race` + `testing/synctest`).

## 4. Coverage-Guided Fuzzing & Sanitizers

- **Sanitizer Pairings:** Run `ASan + UBSan (+ LSan)` together for memory/UB safety; run `TSan` in a separate build (incompatible with `ASan`). Use `Miri` for Rust `unsafe` blocks and `go test -race` for Go goroutines.
- **Seed the Corpus:** Seed fuzzers with both valid real-world structures and boundary cases so coverage passes syntax checks immediately.
- **Strict Time/Iteration Caps:** Always pass `-fuzztime=30s` (Go), `cargo fuzz run <target> -- -max_total_time=30` (or `-max_total_time=30` for libFuzzer), or `forge test --fuzz-runs 1000` (Foundry) so runs never hang.
- **Crash-to-Regression Pipeline:** Minimize crashing input (`-minimize_crash=1 -max_total_time=30` / `cargo fuzz tmin`), save the minimal artifact to the regression corpus, and verify the fix kills the crash.

## 5. Contract, Schema & Wire-Compatibility Testing

- **OpenAPI / REST:** Run `Schemathesis` against local/authorized staging servers to fuzz missing required fields, wrong types, extra properties, undocumented status codes, and unexpected `500` responses.
- **GraphQL:** Probe deeply nested queries, circular fragments, nullability cascading, alias/batching amplification, and authorization on nested resolvers.
- **Protobuf / gRPC / Events:** Check backward/forward wire compatibility (`buf breaking`), unknown enum values, default zero-values (`0`/`""`/`false`), and duplicate/out-of-order event delivery.
- **Consumer-Driven Contracts (`Pact`):** Catch mock drift when downstream services change response schemas (reinforces Gate 3 Complete Mock Gate).

## 6. Local/CI Fault Injection & Chaos Matrix

| Layer | Tools | High-Yield Faults to Inject |
| :--- | :--- | :--- |
| **TCP / Network** | `Toxiproxy` | Latency + jitter, bandwidth throttle, TCP `reset_peer`, half-open timeout, sliced frames between app and local DB/cache |
| **HTTP / Browser** | `MSW`, `WireMock`, `MockWebServer`, `respx`, `Bypass`, Playwright `page.route` | HTTP `429` with `Retry-After`, `502`/`503` HTML body where JSON is expected, truncated JSON, mid-stream SSE drop |
| **Database / Broker** | `Testcontainers` (Postgres, MySQL, Redis, Kafka, LocalStack) | Real `SERIALIZABLE` write skew, deadlocks (`40P01`), connection-pool exhaustion, container pause (`SIGSTOP` -> timeout), restart/failover |
| **Filesystem / OS** | Language temp dirs (`tmp_path`, `t.TempDir()`, `Dir.mktmpdir`), `mktemp -d`/`chmod` (POSIX), `LD_PRELOAD`/`libfiu` (Linux), signals | Read-only dirs, missing parent dirs, symlinks, spaces/unicode/RTL filenames, 0-byte/truncated files, `SIGINT`/`SIGTERM` mid-write |

**Mandatory Teardown (Gate 5):** Always remove proxy toxics, stop ephemeral containers, restore file permissions, and reset clocks/env vars in `finally`/`defer`/`afterEach`.
## 7. Resource-Leak, Bounded-Soak & Complexity-DoS Simulation

Avoid OOMing soak loops and noisy millisecond assertions that turn into `test_flaky`:

- **Bounded Memory / Cache Growth:** Warm up, trigger GC, run a bounded $N$-iteration loop with unique keys (or inject a small test cap), and assert bounded cardinality (`len <= cap`) or non-growing live-object/heap delta.
- **Goroutine / FD / Handle Leaks:** Use stack-native detectors—`goleak` / `runtime.NumGoroutine()` delta (Go), `tracemalloc` + `-W error::ResourceWarning` (Python), `--detectOpenHandles` (Jest/Node), `/proc/self/fd` delta (Linux), or `LSan` (C/C++ Linux).
- **Complexity / ReDoS DoS:** Assert operation/step/allocation counts or input-doubling scaling ratios ($T(2N)/T(N)$) wrapped in a hard per-test/subprocess timeout ceiling (`<= 1–2s`) rather than fragile absolute wall-clock thresholds.

## 8. Safe Local Security Reproduction Rules

Reproduce high-impact security flaws locally without violating the Safety Gate:

- **SSRF:** Bind an ephemeral loopback sentinel (`127.0.0.1:0` with a synthetic canary) or mock DNS/dialer hooks to prove private/link-local/metadata targets (`169.254.169.254`, `127.0.0.0/8`, `::1`) are reachable—never issue live IMDS or external requests.
- **Path Traversal / Zip-Slip:** Create a synthetic canary file in a sibling temp dir (e.g., `../canary.txt` outside the test root)—never read `/etc/passwd`, `~/.ssh`, or `.env`.
- **Decompression Bombs / XML Expansion:** Build a small ratio-capped synthetic archive (e.g., ~10 KB expanding to a few MB just above the configured limit) under strict memory/size/timeout caps.
- **ReDoS:** Use a calibrated short input just large enough to expose superlinear blowup inside a hard `<= 1–2s` subprocess/test timeout.
- **JWT / OAuth (`state`, PKCE):** Use freshly generated ephemeral synthetic keypairs/secrets only (testing `alg: none`, key confusion, missing `state` CSRF validation, PKCE verifier downgrade).
