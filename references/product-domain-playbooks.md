# Product-Type & Domain Simulation Playbooks

Load **only** the matching domain section(s) during Phase 0–4. Keep core methodology in `SKILL.md`, reasoning lenses in `references/simulation-patterns.md`, and gates in `references/evidence-and-gates.md`.

## Domain Router (Jump Directly to Matching Section)

| # | Product / Domain | Detect Signals | Jump To |
| :- | :--- | :--- | :--- |
| 1 | Mobile (Android APK, iOS, Flutter, React Native) | `AndroidManifest.xml`, `*.xcodeproj`, `Package.swift`, `pubspec.yaml`, `react-native` | `## 1. Mobile (Android APK, iOS/iPadOS, Flutter, React Native)` |
| 2 | Web Apps, Frontend UI/a11y/i18n & Distributed APIs | React/Vue/Next/Vite, OpenAPI/GraphQL, Kafka/SQS/gRPC | `## 2. Web Apps, Frontend UI/a11y/i18n & Distributed APIs` |
| 3 | SaaS / Multi-Tenant, FinTech, Payments & E-Commerce | Stripe/Adyen SDK, billing/ledger tables, `tenant_id`, webhooks, RBAC | `## 3. SaaS / Multi-Tenant, FinTech, Payments & E-Commerce` |
| 4 | AI / LLM / Agentic Apps & RAG Pipelines | OpenAI/Anthropic/Gemini SDK, LangGraph/MCP, vector DB, prompts | `## 4. AI / LLM / Agentic Apps & RAG Pipelines` |
| 5 | Data Pipelines, ETL, Analytics & ML Systems | `dbt_project.yml`, Airflow/Dagster, Spark/Polars/Pandas, PyTorch/sklearn | `## 5. Data Pipelines, ETL, Analytics & ML Systems` |
| 6 | Desktop, CLI, SDK/Lib, Browser Ext & CAD/IDE Plugins | `manifest.json` (MV3), `vscode` engine, SketchUp `.rbz`, `clap`/`cobra`, Electron/Tauri | `## 6. Desktop Apps, CLI Tools, SDKs/Libraries, Browser Extensions & CAD/IDE Plugins` |
| 7 | Games, 3D/WebGL & Real-Time Systems | Three.js/Babylon/WebGL, Unity/Godot/Unreal, tick/physics loop, WebRTC | `## 7. Games, 3D/WebGL & Real-Time Systems` |
| 8 | Embedded, IoT, Firmware & Smart Contracts | `platformio.ini`, Zephyr/ESP-IDF, `foundry.toml`, `hardhat.config.*`, `.sol` | `## 8. Embedded, IoT, Hardware/Firmware & Smart Contracts` |

---

## 1. Mobile (Android APK, iOS/iPadOS, Flutter, React Native)

- **Runners:** Android Gradle (`./gradlew testDebugUnitTest` / `.\gradlew.bat`, verify JUnit 4 vs 5); iOS (`swift test`, `xcodebuild test`); Flutter (`flutter test`, `flutter test integration_test/`); RN (`<pm> test` + local Maestro/Detox).
- **Domain Safety Guard:** Debug builds, local emulators/simulators, and synthetic accounts only. Pin **`adb -s <emulator_serial>`** (verified via `adb devices`) on Android and **`xcrun simctl ... <simulator_udid>`** (verified via `xcrun simctl list devices booted`) on iOS so physical phones are never touched.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Config Change vs. True Process Death** | Rotation/dark mode (`ViewModelStore` survives) vs. backgrounded OS kill (`ViewModelStore` wiped) + relaunch; iOS background task expiry (`BGTaskScheduler`) | Fresh `SavedStateHandle` VM test; Android `HOME` + `am kill` + `pidof` empty check (never `am force-stop`); iOS `simctl terminate` |
| **Permissions & Keychain/Storage** | Deny, "Ask every time", revoke mid-session, low storage; iOS Keychain persistence across uninstall/reinstall | `adb -s <serial> shell pm revoke`, `xcrun simctl privacy <udid> revoke`, UI Automator / XCUITest |
| **Deep Links, Universal Links & Exports** | Malformed URI, missing/wrong-type Intent extras, explicit `exported="true"` or implicit `<intent-filter>` on `targetSdk < 31` | `apkanalyzer manifest print`, `aapt2 dump xmltree <apk> --file AndroidManifest.xml` (`0xffffffff`=true, `0x0`=false), `am start ... -d "'<uri>'"`, `simctl openurl <udid>` |
| **Offline, Network & DB Migrations** | Airplane mode mid-request, 2G/timeout, HTTP 401/429/500, partial JSON, schema migration from N-1 | MockWebServer / WireMock / `URLProtocol` stub, Room `MigrationTestHelper` |
| **Rapid Input & Native-Bridge Races** | Double-tap submit, fast back-press mid-load, Flutter platform-channel / RN bridge serialization faults & cold-start state loss | Compose/Espresso/XCUITest, `TestDispatcher`, Flutter `fake_async`, Maestro |
| **Seeded UI Stress / Fuzz** | Reproducible UI event storm for uncaught exceptions or ANR | `adb -s <serial> shell monkey -p <debug_pkg> -s 1337 --pct-syskeys 0 --throttle 100 -v 500` |

**Safe Non-Hanging Android ADB Runbook** (separate lines for Windows PowerShell 5.1; quoted `"*:E"`/`"*:S"` for zsh/bash):
```text
adb devices
adb -s <emulator_serial> logcat -c
# True process death (confirm pidof is empty; do NOT use am force-stop)
adb -s <emulator_serial> shell input keyevent KEYCODE_HOME
adb -s <emulator_serial> shell am kill <debug_pkg>
adb -s <emulator_serial> shell pidof <debug_pkg>
# Deep link with query params (cross-shell safe quoting; avoid unescaped $)
adb -s <emulator_serial> shell am start -a android.intent.action.VIEW -d "'myapp://checkout?item=1&qty=0'"
# Bounded crash, ANR, and Flutter/RN error capture
adb -s <emulator_serial> logcat -d -b crash "*:E"
adb -s <emulator_serial> logcat -d -b events "am_anr:I" "*:S"
adb -s <emulator_serial> logcat -d -b main "AndroidRuntime:E" "ActivityManager:E" "flutter:E" "ReactNativeJS:E" "*:S"
# Teardown: restore network (API 30+; older APIs: settings put global airplane_mode_on 0 + am broadcast -a android.intent.action.AIRPLANE_MODE --ez state false on emulator), pm clear BEFORE pm grant (runtime perms only)
adb -s <emulator_serial> shell cmd connectivity airplane-mode disable
adb -s <emulator_serial> shell svc wifi enable
adb -s <emulator_serial> shell svc data enable
adb -s <emulator_serial> shell pm clear <debug_pkg>
adb -s <emulator_serial> shell pm grant <debug_pkg> <runtime_permission>
```

**Safe Non-Hanging iOS `simctl` Runbook:**
```text
xcrun simctl list devices booted
xcrun simctl openurl <simulator_udid> "myapp://checkout?item=1&qty=0"
xcrun simctl spawn <simulator_udid> log show --last 2m --style compact --predicate 'process == "<AppName>" AND (messageType == error OR messageType == fault)'
# Teardown
xcrun simctl privacy <simulator_udid> reset all <bundle_id>
xcrun simctl uninstall <simulator_udid> <bundle_id>
```

---

## 2. Web Apps, Frontend UI/a11y/i18n & Distributed APIs

- **Runners:** Lockfile-detected JS/TS (`vitest`/`jest`/`bun test`/`playwright`), `pytest`, `go test -race`, `cargo test`, `mvn`/`gradlew`.
- **Domain Safety Guard:** Localhost or explicitly authorized isolated staging only; cap parallel request bursts (e.g., `<= 20` concurrent requests).

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Frontend UI, a11y & i18n** | Keyboard-only Tab/Esc focus traps, missing ARIA roles, RTL/long-word/CJK overflow, SSR hydration mismatch, browser Back/Forward bfcache desync | Playwright + `@axe-core/playwright`, RTL/viewport matrix |
| **State & Optimistic UI Desync** | Stale tab submitting outdated ETag/version, optimistic update rollback on HTTP 500/timeout | Playwright `page.route`, MSW |
| **Input, Schema & Injection** | Empty/null, extra unexpected fields, SQL/XSS strings, oversized uploads, OpenAPI contract violations | Table-driven tests, `Schemathesis`, `fast-check`/`Hypothesis` |
| **Distributed Messaging & Retries** | At-least-once duplicate delivery, out-of-order events, poison pill -> DLQ, retry storm / missing circuit breaker | `Testcontainers` (Kafka/RabbitMQ/Redis), Toxiproxy |
| **Partial Failure & Saga Rollback** | Downstream timeout after local DB commit, DB connection-pool exhaustion, deadlocks (`40P01`) | Integration harness + `Testcontainers` + Toxiproxy |
| **Time, Timezone & DST** | DST spring-forward/fall-back, leap day, UTC vs. local midnight, clock skew | Virtual clocks (`vi.useFakeTimers`, `freezegun`, `testing/synctest`) |

- **Verification & Teardown:** Truncate/rollback test DB/queues, remove all active Toxiproxy toxics, and stop ephemeral Testcontainers per test; run `3x` repeatability on Playwright and async/concurrency flows.

---

## 3. SaaS / Multi-Tenant, FinTech, Payments & E-Commerce

- **Runners:** API/DB integration suites (`pytest`, `vitest`/`supertest`, `go test -race`, `mvn test`) + local webhook/PSP simulators (Stripe CLI test mode / WireMock).
- **Domain Safety Guard:** Use test-mode PSP keys (`sk_test_`) and synthetic tenant fixtures **only**. Never mutate live payment gateways, bank APIs, or production tenant data.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Multi-Tenant Isolation & RBAC/IDOR** | Synthetic Tenant A token accessing/mutating/exporting/searching Tenant B IDs; role downgrade mid-session; RLS policy bypass | 2-tenant API integration suite + DB RLS tests |
| **Idempotency & Double-Submit** | Bounded parallel POSTs with identical idempotency key (same vs. mismatched payload); rapid Pay double-click | `Promise.all` / goroutine burst + Playwright |
| **Double-Entry Ledger & Currency Math** | Minor-unit integer vs. float drift (`0.1 + 0.2`), split-cent rounding, negative/zero/max amounts, $\sum \text{debits} = \sum \text{credits}$ | Property-based conservation tests (`Hypothesis`/`fast-check`) |
| **Adversarial Webhook Delivery** | Duplicate webhook, out-of-order (`refunded` before `succeeded`), invalid HMAC signature, stale replay timestamp | Local webhook POST harness with synthetic secrets |
| **Inventory & Quota Concurrency** | Oversell race on last stock unit, seat-limit bypass under parallel team invites, concurrent coupon redemption | Real-DB (`Testcontainers`) concurrent transaction tests |
| **Refund, Void & Subscription States** | Partial refund exceeding captured total, double-cancel, downgrade mid-billing-cycle, chargeback after refund | Stateful command-sequence model tests |

- **Verification & Teardown:** Assert conservation invariants after every concurrency test; delete synthetic tenants/orders in teardown.

---

## 4. AI / LLM / Agentic Apps & RAG Pipelines

- **Runners:** `pytest` / `vitest` with deterministic mock providers or recorded LLM cassettes; eval runners (`Promptfoo`, `Inspect`, `DeepEval`, or custom eval scripts).
- **Domain Safety Guard:** Enforce hard caps on **max tokens, max tool-call iterations, and API spend**. Default to mocked/recorded fixtures for unit hunts; use small bounded synthetic datasets for live model evals; never include real PII or secrets in prompts/logs.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Direct & Indirect Prompt Injection** | Adversarial instructions in user input, retrieved RAG chunks, or external tool outputs attempting secret exfiltration or unauthorized tool calls | Red-team fixture suite asserting tool/data isolation invariants |
| **Tool-Call Loops & Schema Drift** | Malformed tool JSON, unknown tool name, non-terminating retry loop, missing `max_steps` / budget guard | Mock LLM returning broken/repeating tool calls |
| **Context Overflow & Truncation** | Oversized history or retrieved docs pushing out system instructions or safety rules | Boundary token-length simulation |
| **RAG Grounding & Retrieval Faults** | 0 retrieved chunks, stale/contradictory chunks, prompt asking for ungrounded facts (citation fabrication check) | Golden RAG dataset with rubric/grounding assertions |
| **Provider Faults & Fallbacks** | HTTP 429/500/timeout, mid-stream SSE disconnect, fallback model returning incompatible JSON schema | HTTP fault interceptor (`respx`/`MSW`/WireMock) |
| **Stochastic Variance & Regression** | Nondeterministic pass/fail across identical prompts | Multi-trial eval harness (`k` trials) |

- **Verification & Teardown:** Use **`pass@k` (capability) vs. `pass^k` (reliability)** and structural/rubric invariants (Gate 2 adaptation) instead of binary `3/3` exact-string matching. Always log model ID, temperature, seed, and exact `k/n` trial ratio. Purge synthetic vector-DB collections/docs and temporary red-team eval logs/cassettes in teardown.

---

## 5. Data Pipelines, ETL, Analytics & ML Systems

- **Runners:** `pytest` (+ `Hypothesis`, `pandera` / `great_expectations`), `dbt test --select tag:bughunt` (`--exclude tag:bughunt` for baseline runs only), local DuckDB / Polars / PySpark runners.
- **Domain Safety Guard:** Synthetic or anonymized sample slices only—never run destructive backfills or mutations against production data warehouses or read raw PII dumps.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Schema Drift** | Missing required column, extra unexpected column, reordered fields, `int -> string` coercion, nullable flip | Contract/schema tests (`pandera`, `dbt`, JSON Schema) |
| **Event Time & Ordering** | Late-arriving records past watermark, duplicate event IDs, out-of-order CDC updates/deletes | Deterministic event-stream fixtures |
| **Backfill & Rerun Idempotency** | Re-running the exact same partition/window twice must produce identical row counts and aggregates (zero double-counting) | Local DuckDB/Postgres/Spark idempotency test |
| **Numeric & Null Edge Cases** | `NaN`, `Inf`, `NULL` join-key Cartesian explosion, empty input partition, division by zero | Boundary & PBT dataframe fixtures |
| **Train / Serve Skew & Leakage** | Feature transformation mismatch between batch training and online serving; future-timestamp target leakage | Differential test comparing batch vs. online feature outputs |
| **Distribution & Partition Skew** | Hot-key skew, extreme outliers, unexpected category values | Synthetic skewed partition stress test |

- **Verification & Teardown:** Assert row-count and metric conservation invariants; drop temporary schemas/Parquet/DuckDB files in teardown.

---

## 6. Desktop Apps, CLI Tools, SDKs/Libraries, Browser Extensions & CAD/IDE Plugins

- **Runners:** `cargo test`, `go test -race`, `dotnet test`, `pytest`, `bundle exec rspec` / `ruby -Itest`, `@vscode/test-electron`, Playwright (extension context), `bats`, `ctest`.
- **Domain Safety Guard:** Run all filesystem/config tests inside disposable temp directories (language-native `tmp_path`/`t.TempDir()`/`Dir.mktmpdir` or POSIX `mktemp -d`); never mutate user home configs, host app global settings, or real user CAD/IDE workspaces.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **CLI Contracts & Signals** | Exit codes (`0`/`1`/`2`/`130`), TTY vs. piped stdin/stdout (ANSI leak breaking pipes), `SIGINT`/`SIGTERM` cleanup, spaces/unicode/`-rf` paths | `bats`, `trycmd`/`snapbox`, PTY + signal subprocess tests |
| **SDK / Library Boundaries** | Invalid caller args, re-entrancy/thread safety, file-descriptor/handle leaks, default-config footguns, semver/ABI breaks | Unit/PBT + sanitizer/race detector runs |
| **Browser Extensions (MV3)** | Service-worker termination mid-async task, content-script vs. page-world DOM/message spoofing, `chrome.storage` quota/race, missing host permission | Playwright extension harness + mocked `chrome.*` APIs |
| **CAD / IDE Plugins (SketchUp / VSCode)** | Host-API version boundaries, `start_operation`/`commit_operation` abort leaks on exception, Esc-cancel & undo/redo corruption, dangling observers | Thin host-adapter headless tests (`rspec`/`mocha`) + copy-paste host console smoke script |
| **Degenerate Geometry & Locale** | Zero/negative dimensions, collinear/overlapping points, `NaN`/`Inf`, mm vs. inch conversion, comma decimals (`12,5` vs `12.5`) | Parameterized unit + PBT geometry tests with locale overrides |
| **Desktop IPC & Filesystem** | Electron/Tauri IPC untrusted input validation, read-only directory, corrupted/truncated project file, non-atomic multi-file export rollback, archive/installer `../` path traversal canary | Temp-dir integration fixtures + synthetic archive canary |
| **Polyglot Parity & Catalog Sweeps** | Backend vs. frontend simulator output/warning divergence on identical payloads; full preset/tool/material matrix sweep exposing hardcoded literal IDs; multi-contour hole/island preservation & rotated-part AABB bounds | Cross-layer differential harness + domain invariant oracle |

- **Verification & Teardown:** When the host app (SketchUp/VSCode/Electron) is absent, test pure logic headlessly, deliver copy-paste host-console smoke scripts, and mark `Target: NOT PERFORMED`. Delete temp dirs and restore locale/env vars.

---

## 7. Games, 3D/WebGL & Real-Time Systems

- **Runners:** Headless fixed-tick simulation suites (`vitest`/`jest`, `cargo test`, `dotnet test`/Unity Test Framework, Godot GUT, Playwright WebGL software-renderer smoke).
- **Domain Safety Guard:** Cap simulated frame/tick counts (e.g., `<= 10,000` ticks) and pin RNG seeds so simulations never hang or exhaust RAM/GPU.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Delta-Time Spikes & Spiral of Death** | `dt = 0`, `dt = 5.0s` (tab background / GC pause), negative/unsorted timestamps | Headless fixed-timestep simulation unit tests |
| **WebGL / GPU Lifecycle & Leaks** | `webglcontextlost` -> `webglcontextrestored`, `gl.getError()` assertion after draw calls (catching silent `GL_INVALID_OPERATION` from stale `enableVertexAttribArray` state), shader compile failure fallback, GPU buffer/texture disposal leaks across scene reloads | Playwright / Three.js / Babylon headless harness with `gl.getError()` hook |
| **Physics & Transform Stability** | High-velocity tunneling through thin walls, zero-mass/degenerate collider, `NaN` transform/quaternion propagation | Property-based & deterministic tick replay tests |
| **State Sync & Netcode** | Packet loss/reorder/jitter, client prediction vs. server reconciliation snap, duplicate input frames | Deterministic simulated-network harness |
| **Input, Pause & Scene Transitions** | Stuck keys on window blur, rapid pause/unpause mid-animation, scene unload with active timers/listeners | Stateful UI/input sequence tests |
| **Asset Streaming & Spawn Stress** | Missing/corrupt texture or mesh fallback, bounded entity spawn/despawn stress | Mocked asset loader + bounded tick loop |

- **Verification & Teardown:** Pin RNG seeds and fixed timesteps; verify listener/GPU resource cleanup on scene teardown.

---

## 8. Embedded, IoT, Hardware/Firmware & Smart Contracts

- **Runners:** Host-side C/C++/Rust unit tests (`ctest`, `unity`/`cmocka`, `cargo test --target <host>`), emulators (`qemu`, `renode`), Solidity/Web3 (`forge test`, `npx --no -- hardhat test`, local `anvil` fork).
- **Domain Safety Guard:** **Never** flash physical hardware, power-cycle live devices, or broadcast transactions to mainnet/live RPCs or use real private keys. Run firmware tests on host/emulators and smart contracts on ephemeral local chains or block-pinned local forks only.

| Failure Class | What to Simulate | Tool / Test Layer |
| :--- | :--- | :--- |
| **Power-Loss & Watchdog Recovery** | Brownout mid-flash/EEPROM write, torn log record, watchdog timer reset recovery | Host-side simulated flash/NV-memory fault injection, `renode`/`qemu` |
| **Embedded Concurrency & Memory** | Ring-buffer wraparound/full/empty boundary, ISR-to-main `volatile`/atomic race, stack/heap exhaustion (`malloc` null check) | Host C/C++ with `ASan`/`UBSan`/`TSan`, `Miri` (Rust) |
| **Sensor & Bus Faults** | I2C/SPI NACK/timeout, stuck-at-zero/max readings, out-of-range noise spikes, reconnect storm | Mocked HAL/bus driver fault tests |
| **Smart Contract Reentrancy & Access** | Single/cross-function/read-only reentrancy, CEI violation, unauthorized caller, `delegatecall`/proxy storage collision | Foundry attacker contracts + `vm.prank` + `vm.expectRevert(SpecificError.selector)` |
| **Precision, Rounding & Economic Invariants** | Rounding direction/dust griefing, zero-amount/`type(uint256).max`, oracle/flash-loan price manipulation, slippage bypass | Foundry `testFuzz_*` & `invariant_*` stateful campaigns (`--fuzz-seed 1337`) |
| **Gas & Liveness DoS** | Unbounded array loop exceeding block gas limit, push-payout revert blocking queue | Foundry gas-snapshot & reverting-receiver tests |

- **Verification & Teardown:** Use `evm_snapshot`/`evm_revert` per smart-contract test, assert clean state recovery after simulated firmware reset, and terminate any ephemeral `anvil`, `qemu`, or `renode` processes on teardown.
