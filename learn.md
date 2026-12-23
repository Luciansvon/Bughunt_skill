# Bug Hunt Learning Log (`learn.md`)

Living empirical playbook of bug-hunting techniques that actually caught high-impact (`P0`/`P1`) or silent-corruption defects in real runs. Consult this file during **Phase 1-2** to reuse proven probes, and **auto-append** during **Phase 4-5** whenever you discover a new effective way to find bugs.

## Auto-Capture Protocol (Mandatory)

1. **Trigger (When to Auto-Log):** Immediately record a new entry when a probe, oracle, harness, or instrumentation trick uncovers:
   - A `confirmed` `P0` or `P1` bug that static reading or standard happy-path tests missed.
   - A **silent-corruption defect** (app returned `exit 0`, HTTP `200`, or `errors: []` while corrupting data, geometry, state, or UI).
   - A reusable **negative lesson** (e.g., diminishing-returns threshold or low-ROI trap proven by telemetry).
2. **Do NOT Log:** Routine `P2`/`P3` cosmetic nitpicks, unverified static `indication` guesses, or project-specific business trivia that cannot transfer to future hunts.
3. **Deduplicate & Keep Compact:** Before appending, check existing entries. If the same pattern class already exists, tighten or add a 1-line stack variant instead of duplicating. Keep every entry to **5 lines max**.
4. **Persist Automatically:** After updating `learn.md`, persist the skill directory (`skills:update_skill` with `skill_dir` on multi-file skills so all files are preserved). If the active environment cannot persist skill updates, emit the exact ready-to-append entry in the final report.

## Entry Format

```markdown
### L-XXX: <Short Pattern Name> (<YYYY-MM-DD> | <Stack / Domain>)
- **Probe:** <Exact adversarial input, oracle, hook, or matrix used>
- **Blind Spot Pierced:** <Why standard tests or static reading missed it>
- **Proof Yield:** <Confirmed severity/count observed>
- **Reusable Rule:** <1-sentence rule to apply on future hunts>
```

## Proven Techniques Log

### L-001: Live Binary + Silent-Corruption Invariant Oracles (2026-12-12 | Rust / Geometry / CAM)
- **Probe:** Execute the real compiled binary with adversarial geometry (multi-contour letters with inner islands `'O'`/`'A'`, 45-degree rotated panels, `NaN`/`Inf`, 200-part batches) and assert independent physical/geometric invariants on the actual output.
- **Blind Spot Pierced:** The backend exited `0` with `safety_errors: []` while silently carving through inner islands, leaving uncut center pillars, or plunging Forstner bits 3.3x over rated depth.
- **Proof Yield:** 10/10 `P0` and 54/56 `P1` confirmed via live execution; 9/10 `P0` caught by independent invariant oracles.
- **Reusable Rule:** Never accept `exit 0` or `errors: []` as passing; always write an independent domain/physics oracle that checks the actual output artifact.

### L-002: Real-Catalog Combinatorial Matrix Sweep (2026-12-12 | Rust / Ruby / Domain Configs)
- **Probe:** Run the full realistic domain catalog (all 55 industrial router bits x 5 materials = 275 live runs) instead of 2-3 toy fixtures.
- **Blind Spot Pierced:** Exposed safety guards and physics formulas hardcoded to literal legacy IDs (`comp_6`/`comp_8`, 4-ID RPM caps), shank-vs-tip stepover errors, and ignored `flute_length_mm`.
- **Proof Yield:** 5 `P1` defects uncovered in a single track (`T21`), 3 `P0` + 16 `P1` across catalog/parameter sweeps.
- **Reusable Rule:** Whenever a system has presets, SKUs, tiers, roles, or materials, sweep the full realistic catalog matrix to expose hardcoded literal IDs and unguarded combinations.

### L-003: Cross-Boundary Polyglot Parity Diffing (2026-12-12 | Rust + JS + Ruby)
- **Probe:** Feed identical payloads through every layer that duplicates or mirrors logic (native backend simulator vs. JS frontend kernel vs. Ruby host scanner) and diff warnings, collision flags, and bounds (including cross-boundary tempfile suffix cleanup contracts).
- **Blind Spot Pierced:** Caught silent semantic drift: JS missed outer-radius/tab rapid crashes, `jumpToNextCollision` used pass-local index as global, `tapered_ball` omitted `v_angle_deg` diverged 10x, and Ruby world-AABB inflated tilted panels by +125%.
- **Proof Yield:** 10 confirmed bugs in one parity track (5 `P1`, 4 `P2`, 1 `P3`).
- **Reusable Rule:** On polyglot stacks where two layers compute overlapping logic, always run a differential parity harness on shared payloads.

### L-004: Silent GPU/WebGL `gl.getError()` Instrumentation (2026-12-12 | WebGL / Headless Chromium)
- **Probe:** Inject a `gl.getError()` assertion hook and `gl.getVertexAttrib(..., VERTEX_ATTRIB_ARRAY_ENABLED)` state check after every draw call in headless Playwright/Chromium during scene transitions and simulation playback.
- **Blind Spot Pierced:** WebGL does not throw JS exceptions on invalid state; stale enabled vertex attribute indices `2, 3` trigger silent `GL_INVALID_OPERATION (1282)` on strict WebGL1 drivers and drop 100% of toolpath lines and collision markers.
- **Proof Yield:** 2 `P1` rendering/state defects invisible to static JS review and standard console-error checks.
- **Reusable Rule:** Always hook non-throwing runtime error channels (`gl.getError()`, `VERTEX_ATTRIB_ARRAY_ENABLED`, `pageerror`) when auditing graphics or browser runtimes.

### L-005: Thin Host-Bridge Mocks + Archive Traversal Canaries (2026-12-12 | Ruby / CAD Plugin / Packaging)
- **Probe:** Build a thin mock of the unavailable host API (SketchUp entities/transforms/file dialogs) to test multi-file rollback, nested geometry containers, and null/overflow configs, plus a synthetic `../` zip-slip canary against the installer.
- **Blind Spot Pierced:** Exposed non-atomic multi-file G-code export split-brain, dropped child components next to loose faces, unhandled `ArgumentError` on legacy files, and `../` path traversal outside `Plugins/`.
- **Proof Yield:** 12 confirmed bugs in the host-bridge track (4 `P1`, 4 `P2`, 4 `P3`) plus 1 `P1` packaging security flaw.
- **Reusable Rule:** When the host desktop app is unavailable, mock the thin host boundary to test real state/filesystem/rollback contracts rather than skipping the layer.

### L-006: Wave Diminishing-Returns Stop-Rule (2026-12-12 | Multi-Round Swarm Audits)
- **Probe:** Track `P0` and `P0+P1` yield per 100 rounds across audit waves (Wave 1: 3.00 `P0`/100r -> Wave 2: 1.00 `P0`/100r -> Wave 3: 0.20 `P0`/100r while `P2+P3` jumped to 7.6/100r).
- **Blind Spot Pierced:** Stacking 500-1,000 blind discovery rounds before fixing initial blockers wastes budget on low-severity noise, while 99/121 bugs came from distinct specialist lenses rather than overlapping generalists.
- **Proof Yield:** 60% of all `P0`s found in the first 200 focused rounds; 15x `P0` yield drop by Wave 3.
- **Reusable Rule:** Run focused 200-300 round specialist waves, then pivot to Fix + Re-Audit as soon as `P0`/`P1` yield drops sharply and >50% of new findings are `P2`/`P3`.

### L-007: WebGL `bufferData` Geometry Capture + Pre/Post-LOD Pixel Oracles (2026-12-13 | WebGL / SDF / CAD)
- **Probe:** Wrap `gl.bufferData` to inspect emitted Marching Squares wall/quad topology directly on synthetic multi-field saddle cells, and assert pre- vs. post-LOD `gl.readPixels` wood/cut pixel counts across transform modes (double-sided flip, focus-origin offset, multi-seek).
- **Blind Spot Pierced:** `gl.getError()` returned `0` while zoom-adaptive LOD erased 100% of the board on flipped bottom views (`214,570 -> 0` px) and 100% of cuts in focus mode (`7,980 -> 0` px), non-unit-cell saddles silently dropped 50% of walls, and `pSdf`-split boundary cells emitted 2x duplicate outer walls.
- **Proof Yield:** 4 `P1` and 3 `P2` silent visual/geometric corruption defects confirmed in one track (`T5`).
- **Reusable Rule:** For WebGL LOD/SDF renderers, pair `gl.getError()` with `gl.bufferData` topology assertions and pre/post-LOD pixel conservation checks across every coordinate-transform mode.

### L-008: Cross-Operation Z-Envelope & Tool-Reach Coupling Oracles (2026-12-13 | Rust / CAM / Geometry)
- **Probe:** Combine multi-op jobs that interact physically in Z (deep 3D relief with short-flute finishing bit after long-flute roughing; deep chamfer or full-depth edge rabbet on tabbed stock; 3D relief lowering stock below V-carve/chamfer) and assert independent physical invariants (flute reach, residual tab thickness, V-bit cusp height).
- **Blind Spot Pierced:** Single-operation tests and stock-collision simulators passed with `safety_checks: []` while roughing cleared walls around a short-flute finishing plunge, chamfer/rabbets severed holding tabs to `0.0mm` stock, and conical rasters left 50% sawtooth ridges.
- **Proof Yield:** 4 `P1` and 1 `P2` confirmed (`3/3` deterministic) on a hardened codebase where all prior P0 regressions were fixed.
- **Reusable Rule:** Always test cross-operation physical couplings (Z-envelope overlap, residual tab thickness, per-tool reach limits, and tool-profile scallop height) rather than validating each operation in isolation.

### L-009: WebGL-to-2D Overlay Hit-Test (`elementFromPoint`) & Reduced-Motion Control Probe (2026-12-13 | WebGL / Frontend UI)
- **Probe:** Toggle a WebGL `<canvas>` preview into its 2D fallback/technical mode and query `document.elementFromPoint()` at the center of sibling captions/controls inside the same container, plus click animation toggles under `prefers-reduced-motion: reduce`.
- **Blind Spot Pierced:** Fallback code injects an `inset: 0; z-index: 6` sibling overlay canvas that silently covers sibling captions and stretches aspect ratio without throwing any JS, CSS, or WebGL errors; motion buttons silently no-op under reduced motion.
- **Proof Yield:** Caught 1 `P1` visual occlusion bug and 1 `P2` reduced-motion dead control with `3/3` deterministic proof.
- **Reusable Rule:** Whenever a UI swaps between WebGL and Canvas2D overlays, assert `elementFromPoint()` on sibling elements inside the container and test motion controls under `prefers-reduced-motion: reduce`.

### L-010: Nested Schema Typo / Silent-Default Fallback & Crash-Artifact Journal Injection (2026-12-13 | Rust IPC / Ruby Host IO)
- **Probe:** Inject plausible typo keys (`safe_z` instead of `safe_z_mm`, `width` instead of `width_mm`) inside nested JSON IPC structs, inject leftover atomic-write crash artifacts (`recovery.json.tmp`) into export directories, and test negative-determinant mirrored transforms (`scale(-1,1,1)`).
- **Blind Spot Pierced:** Top-level `#[serde(deny_unknown_fields)]` hid missing annotations on nested structs (silently emitting `G0 Z5.0` clamp-crash risk instead of `25.0`), leftover `.tmp` journals caused permanent export DoS, and `det < 0` mirrors produced wrong-hand parts with `diagnostics: []`.
- **Proof Yield:** 3 `P1` silent-safety and reliability defects confirmed `3/3` across IPC and host-bridge boundaries.
- **Reusable Rule:** Fuzz nested schema objects with plausible typo keys for silent default fallbacks, inject mid-crash `.tmp` artifacts into atomic-commit directories, and test negative-determinant reflections in CAD scanners.

### L-011: Inverse-Shape Collapse & Kerf-Overlap (`2*r` vs `r`) Geometry Oracles (2026-12-13 | Rust / Computational Geometry)
- **Probe:** Feed near-circular D-shapes (30-60 deg flat chord), concave C-pockets with one arm narrower than `tool_diameter`, 0.25mm swept-volume grids on helical drills (`stepover_pct >= 55%`), and narrow concave slots of width `W in (1.5D, 2D)` with holding tabs.
- **Blind Spot Pierced:** Circle fitters silently replaced flat chords with full `CIRCLE` entities, partial-width pocket arms were 100% skipped with `safety_checks: []`, helical drills left uncut floor nubs, and `D/2` tab guards failed when opposite-wall kerfs overlapped by `D`.
- **Proof Yield:** 5 `P1` silent-geometry defects confirmed `3/3` where standard square/circle unit tests passed.
- **Reusable Rule:** Probe geometric fitters with near-primitive shapes (D-chords, partial-width arms), verify swept-volume floor coverage on a fine grid, and test `1.5D-2D` narrow channels where opposite tool passes overlap.
