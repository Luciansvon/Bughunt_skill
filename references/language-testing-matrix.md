# Cross-Language Testing & Simulation Matrix (15 Ecosystems)

Single source of truth for Phase 0 (Stack & Runner Detection), Phase 3 (CI-Safe Isolation), and authorized local testing/simulation tooling across all major programming languages.

## 3-Tier CI Isolation Legend (`Hunt-Only` Mode)

- **`T1` (Strict `xfail` — Preferred for Deterministic `3/3` Failures Only):** Runs in CI, stays green while the bug persists, and fails (`XPASS`) once fixed. **Never** use `T1` for `confirmed (intermittent)` bugs—it will flake main CI!
- **`T2` (Opt-In Tag / Skip / Build Exclusion — Mandatory for Intermittent Bugs & Non-`xfail` Stacks):** Excluded from default CI; executed via targeted flag.
- **`T3` (Copy-Paste Patch / User-Approved Branch):** Last resort when neither `T1` nor `T2` works cleanly without mutating tracked build files.

## A. Runner Detection & Stack-Native CI Isolation

Always prefer already-installed local binaries (`npx --no --` / `npm exec --no --`) and match the active OS shell (`.\gradlew.bat` on Windows vs `./gradlew` on Unix; separate lines instead of `&&` on Windows PowerShell 5.1).

| Ecosystem | Detect Via | Primary Local Runner | CI-Safe Isolation (`T1` Deterministic / `T2` Opt-In) |
| :--- | :--- | :--- | :--- |
| **JavaScript / TypeScript** | `package.json` + lockfile (`pnpm`/`yarn`/`bun`/`npm`) | `vitest`, `jest`, `bun test` vs `bun run test`, `node --test`, local `playwright` (`npm exec --no -- playwright test`) | **T1:** `it.fails` (Vitest), `test.failing` (Jest >= 28.1), `test.fail` (Playwright) · **T2:** Zero-config `it.skip` / `test.skip`; Playwright `--grep-invert "@bughunt"` / `--grep "@bughunt"` (quoted for PowerShell) only if CI already excludes it; Vitest & Jest `-t` / `--testNamePattern` |
| **Python** | `pyproject.toml`, `pytest.ini`, `tox.ini` | `pytest`, `python -m unittest` | **T1:** `@pytest.mark.xfail(strict=True, reason="F-XXX")` (`pytest -rx`) · **T2:** `@pytest.mark.skip(reason="F-XXX")` / `skipif` *(use `-m "not bughunt"` only if the marker is registered AND CI/addopts already excludes it)* |
| **Go** | `go.mod` | `go test -race ./...` | **T2:** `//go:build bughunt` at top of file (`go test -race -tags=bughunt ./...`) |
| **Rust** | `Cargo.toml` | `cargo test` / `cargo nextest run` | **T2:** `#[ignore = "bug-hunt: F-XXX"]` (`cargo test -- --ignored`) |
| **Java / Kotlin (JVM & Android)** | `build.gradle*`, `pom.xml`, `AndroidManifest.xml` | `./gradlew test` / `testDebugUnitTest`, `mvn test` | **T2:** Zero-config `@Disabled("F-XXX")` (JUnit 5) / `@Ignore("F-XXX")` (JUnit 4); `@Tag("bughunt")` only if CI already excludes it or in `T3`/user-approved config |
| **Swift / Obj-C (iOS / macOS)** | `Package.swift`, `*.xcodeproj`, `*.xcworkspace` | `swift test`, `xcodebuild test` | **T1:** Swift Testing `withKnownIssue("F-XXX") { ... }`; XCTest `XCTExpectFailure("F-XXX")` · **T2:** `XCTSkip` / `.disabled("F-XXX")` |
| **Dart / Flutter** | `pubspec.yaml` | `dart test`, `flutter test`, `flutter test integration_test/` | **T2:** Zero-config `skip: 'F-XXX'`; `@Tags(['bughunt'])` (`--exclude-tags bughunt`) only if CI or `dart_test.yaml` already excludes it |
| **C# / .NET** | `*.csproj`, `*.sln` | `dotnet test` | **T2:** Zero-config xUnit `[Fact(Skip="F-XXX")]` / NUnit `[Ignore("F-XXX")]`; `[Trait]`/`[Category]` + `--filter "Category!=BugHunt"` only if CI already filters it |
| **C / C++** | `CMakeLists.txt`, `Makefile`, `meson.build` | `ctest --output-on-failure`, `gtest`, `catch2` | **T2:** GTest `DISABLED_FXXX` (`--gtest_also_run_disabled_tests`); Catch2 `[.bughunt]`; CTest `set_tests_properties(... PROPERTIES DISABLED TRUE)` (zero-config) or `LABELS` (`-LE bughunt`) if CI excludes it |
| **PHP** | `composer.json`, `phpunit.xml*` | `vendor/bin/phpunit`, `vendor/bin/pest` | **T2:** Zero-config `$this->markTestSkipped('F-XXX')` / Pest `->skip('F-XXX')`; `#[Group('bughunt')]` (`--exclude-group bughunt`) only if CI already excludes it |
| **Ruby** | `Gemfile`, `spec/`, `test/` | `bundle exec rspec`, `bundle exec rake test`, `ruby -Itest` | **T1:** RSpec `pending "F-XXX"` (strict xfail) · **T2:** Zero-config RSpec `skip "F-XXX"` / Minitest `skip "F-XXX"`; `:bughunt` (`--tag "~bughunt"`, quoted for zsh) only if CI excludes it |
| **SQL / Databases / dbt** | `migrations/`, `*.sql`, `dbt_project.yml`, `prisma/`, `alembic/` | `pg_prove`, `dbt test`, app runner + real DB | **T2:** Zero-config `{{ config(enabled=false) }}` in dbt test SQL; `tag:bughunt` (`--exclude tag:bughunt`) or `tests/bughunt/` only if CI/`dbt_project.yml` already excludes them *(note: pgTAP `SELECT todo('F-XXX', 1)` is non-strict `TODO` and does not fail CI on `XPASS`)* |
| **Shell / CLI** | `*.sh`, `bin/`, `tests/*.bats` | `bats`, `shunit2`, `trycmd` / `snapbox` | **T2:** Zero-config `skip "F-XXX"`; `# bats test_tags=bughunt` (`bats --filter-tags '!bughunt'`) only if CI already excludes it |
| **Elixir / BEAM** | `mix.exs` | `mix test` | **T2:** Zero-config `@tag :skip` (`mix test --include skip`); `@tag :bughunt` only if `test_helper.exs` already excludes `:bughunt` |
| **Solidity / Smart Contracts** | `foundry.toml`, `hardhat.config.*` | `forge test -vvv`, `npx --no -- hardhat test` | **T2:** Zero-config `vm.skip(true)` inside test (or `test/bughunt/*.t.sol` with `--no-match-path "test/bughunt/*"` when CI excludes it; avoid deprecated `testFail*`) |

## B. Adversarial Tooling Matrix (PBT, Fuzzing, Sanitizers, Mutation & Fault Injection)

Keep all fuzzing runs strictly time/iteration-bounded (`<= 30s–60s`) and mutation runs strictly file/diff-scoped.

| Ecosystem | PBT / Stateful Model | Coverage-Guided Fuzzing | Sanitizers / Race / Concurrency / Mutation | Virtual Clock & Fault Injection |
| :--- | :--- | :--- | :--- | :--- |
| **JS / TS** | `fast-check` (`fc.commands`) | `Jazzer.js` | `StrykerJS` | `vi.useFakeTimers` / `jest.useFakeTimers`, `MSW`, `nock`, `page.route`, `Testcontainers` |
| **Python** | `Hypothesis` (`RuleBasedStateMachine`) | `Atheris` | `mutmut`, `cosmic-ray` | `freezegun` / `time-machine`, `respx` / `responses`, `Testcontainers` |
| **Go** | `rapid` | Native `go test -fuzz=FuzzX -fuzztime=30s` | `-race`, `-asan`, `-msan`, `gremlins` | `testing/synctest` (Go 1.25+ GA; Go 1.24 requires `GOEXPERIMENT=synctest`), `clockwork`, `httptest`, `Testcontainers` |
| **Rust** | `proptest`, `quickcheck` | `cargo-fuzz`, `bolero` | `Miri`, `Loom` / `Shuttle`, nightly `-Zsanitizer=address` or `-Zsanitizer=thread` (mutually exclusive), `cargo-mutants` | `tokio::time::pause()`, `wiremock-rs`, `Testcontainers` |
| **Java / Kotlin** | `jqwik`, `Kotest` property | `Jazzer` | `PITest`, `Lincheck` (JVM concurrency) | `java.time.Clock.fixed`, Kotlin `TestDispatcher`, `WireMock`, `MockWebServer`, `Testcontainers` |
| **Swift / Obj-C** | `SwiftCheck` | `libFuzzer` (`-sanitize=fuzzer`) | `swift test --sanitize=address` or `--sanitize=thread` (mutually exclusive); UBSan (`-fsanitize=undefined` / `-enableUndefinedBehaviorSanitizer YES`) for Obj-C/C only; Main Thread Checker | `swift-clocks` (`TestClock`), `URLProtocol` stub, `xcrun simctl` |
| **Dart / Flutter** | `glados` | — | Mental Gate 4 + coverage diff | `fake_async`, `clock`, `http_mock_adapter` / `MockClient` |
| **C# / .NET** | `FsCheck`, `CsCheck` | `SharpFuzz` | `Stryker.NET`, `Coyote` (concurrency) | `FakeTimeProvider` (.NET 8+), `WireMock.Net`, `Testcontainers` |
| **C / C++** | `RapidCheck` | `libFuzzer`, `AFL++`, `FuzzTest` | Separate builds: `-fsanitize=address,undefined` (+`leak` Linux) OR `-fsanitize=thread` OR `-fsanitize=memory` (Clang/Linux); `mull` | Injected clock/syscall interfaces, `LD_PRELOAD`/`libfiu` (Linux only) |
| **PHP** | `Eris` | — | `Infection` | `Carbon::setTestNow()`, `ClockMock`, `Guzzle MockHandler`, `Testcontainers` |
| **Ruby** | `Rantly` | — | `Mutant` | `travel_to` (`ActiveSupport::Testing::TimeHelpers`), `Timecop`, `WebMock`, `VCR` |
| **SQL / DB** | Schema/query property generators | Bounded `SQLsmith` | Migration rollback + constraint/trigger tests | `Testcontainers` (Postgres/MySQL), 2-connection `SERIALIZABLE`/deadlock harnesses |
| **Shell / CLI** | Boundary arg/stdin/env generators | Bounded arg/stdin fuzzing | `shellcheck`, `set -euo pipefail` audit | Fake `PATH` shims, `faketime`, `timeout` (GNU/Linux; `gtimeout` macOS), PTY/`SIGINT`/`SIGTERM`, `mktemp -d` (GNU/BSD) |
| **Elixir / BEAM** | `StreamData` (`ExUnitProperties`) | — | `Concuerror`, `Dialyzer` | `Mox`, `Process.exit(pid, :kill)` supervision-tree chaos, `Bypass` |
| **Solidity / Web3** | Foundry `invariant_*` stateful fuzz | Foundry `testFuzz_*`, `Echidna`, `Medusa` | `Slither`, `Halmos`, `Gambit` / `Vertigo` | Foundry cheatcodes (`vm.warp`, `vm.roll`, `vm.prank`, `vm.expectRevert`), local `anvil` forks |

## High-Trap Stack Gotchas

- **JS/TS:** Distinguish `bun test` (native runner) from `bun run test` (package.json script invoking Vitest/Jest). Never invoke bare `npx` without `--no --` (or `npm exec --no --`).
- **Go:** `-race`, `-asan`, and `-msan` all require CGO and are mutually exclusive. `testing/synctest` is GA in Go 1.25+ (Go 1.24 requires `GOEXPERIMENT=synctest`).
- **Rust:** `cargo-fuzz`, `Miri`, and `-Zsanitizer=*` require nightly; `Miri` catches UB/Stacked Borrows that `ASan` misses; `Loom` explores interleavings exponentially (keep threads `<= 3`).
- **JVM / Android:** Do not mix JUnit 4 and JUnit 5 engines (Robolectric defaults to JUnit 4 unless vintage engine is configured).
- **Swift:** `withKnownIssue` and `XCTExpectFailure` default to strict mode (ideal `T1` for deterministic failures; switch to `XCTSkip` / `.disabled` for intermittent bugs).
- **SQL:** Never validate concurrency, `SELECT FOR UPDATE`, isolation levels, triggers, or JSONB on SQLite if production runs Postgres or MySQL—use `Testcontainers`.
- **Shell:** Always isolate `PATH`, `HOME`, and `TMPDIR` in `setup()`/`teardown()`, quote variables, and test paths with spaces, newlines, unicode, and leading dashes (`-rf`).
- **Solidity:** Always use `vm.expectRevert(SpecificError.selector)` instead of bare `vm.expectRevert()` (bare checks pass on wrong-reason reverts and violate Gate 1). Always pin block numbers on local forks.
