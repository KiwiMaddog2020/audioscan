# Polish: audioscan, round 1 (re-rate)

*Generated 2026-12-12 by Claude via the Polish protocol (Endenza `plugins/endenza/skills/polish/`). Baseline: `POLISH_2026-12-12_audioscan.md`.*

```
Polish round 1 complete: OVERALL 80.7/100 → 83.3/100 (Δ +2.6)
  craft 80.4 → 82.7/100 · fit 81.0 → 83.8/100

Top 3 closed gaps:
1. docs.validation-docs Validation and reproduction: 7.3 → 8.5
2. tests.local-verify Verification on a fresh machine: 7.0 → 8.0
3. docs.readme-first README first screen: 7.8 → 8.5

Top 3 still open:
1. ops.release: at 7.0 (craft 6.5); the v0.1.0 release has no macOS x86_64 asset and no checksums, and the fix is a workflow change, which is the owner's.
2. docs.claims: at 7.5; the published note still says the whole table reproduces in three commands, and that note is the owner's published text.
3. core.silence and tests.golden: at 8.3 each; the golden test passes silently without ffmpeg and does not cross-check silence windows. Code work for round 2.

Reports:
- .github/polish/POLISH_2026-12-12_audioscan.md (audit + plan)
- .github/polish/POLISH_2026-12-12_audioscan_postround.md (re-rate)
```

Every category was re-scored from the files at the new head, not carried over. Round 1 changed only text: the README, one module doc comment in `src/main.rs`, and a new `.github/polish/INDEX.md`. No code paths changed, so the measurement, interface and test rows kept their round 0 scores. The round 0 doc guessed round 1 alone would land at 84-85; it landed at 83.3.

Bars after round 1: OVERALL ≥ 85 not met (83.3). Floor of 7 not met: ops.release craft stays 6.5. Every weight-5 category at 8 or more: met (readme-first 8.5, validation-docs 8.5, loudness 8.8, test-suite 8.5, showcase 8.5).

What I could run: `cargo fmt --check` passes before and after. `cargo test --offline` cannot resolve dependencies on this machine (no crates cached, installs out of scope), so the test rows rest on the repo's CI, which will run on the PR.

## 2. Per-theme tables

### Documentation and claims

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| DOCS1 | README first screen | 8.5 | 8.5 | 5 | 8.5 | 1.5 | What and why in the opening lines, then one line pointing to the crate, the validation table, CI and the write-up (README.md:6-10), and a Test section with the CI commands and the ffmpeg prerequisite (README.md:45-62). The flag reference still sits above the validation table, so the numbers are two screens down. Fit: A cold reader now reaches the proof in one click from the top. Weight: The portfolio links here and the README is the first thing a reviewer reads. Evidence: `README.md:6`, `README.md:45`, `README.md:12` |
| DOCS2 | Usage and output reference | 8.8 | 8.7 | 4 | 8.8 | 1.3 | Flags, batch semantics, stderr format and exit codes 0/1/2 documented (README.md:64-129), output fields and null rules (README.md:131-167). The main.rs module doc now lists the same flags as USAGE (src/main.rs:3-6). Fit: Matches what a catalog integrator needs to call it as a subprocess. Weight: A CLI is only usable if flags, output and exit codes are written down. Evidence: `README.md:64`, `README.md:125`, `src/main.rs:3` |
| DOCS3 | Validation and reproduction | 8.5 | 8.5 | 5 | 8.5 | 1.5 | Validation table (README.md:169-179). Row 1 reproduces from the README commands; row 2 now names tests/golden_loudness.rs and the exact cargo test command (README.md:189-195), and the README records the ffmpeg recheck I ran with ffmpeg 6.1 (-6.3 LUFS; -9.5 LUFS and 11.0 LU) (README.md:197-198). The audioscan column was not rerun here (no crates cached), and tools/make_signal.py still builds only the first signal. Fit: The headline claim is now checkable for both rows from the README. Weight: The pitch is 'same numbers as ffmpeg'; the reviewer must be able to check that. Evidence: `README.md:169`, `README.md:189`, `README.md:197`, `tests/golden_loudness.rs:66`, `tools/make_signal.py` |
| DOCS4 | Claims match the repo | 7.5 | 7.5 | 4 | 7.5 | 2.5 | The README release sentence now names the two assets v0.1.0 actually has, Linux x86_64 and macOS Apple silicon (README.md:35-37). The published note's sentence that the whole table reproduces in three commands (docs/index.md:80) is still wider than the commands; left for the owner because it is published text. crates.io install claim and the 27-test count both hold. Fit: The README is accurate; one published sentence still overclaims. Weight: An overclaim found by a reviewer costs more trust than a modest claim. Evidence: `README.md:35`, `docs/index.md:80` |
| DOCS5 | Published note and polish history | 8.5 | 8.5 | 2 | 8.5 | 1.5 | docs/index.md is the published note; docs/_config.yml:10-14 keeps the June reports off the site; .github/polish/INDEX.md now lists every Polish round with its bar and result. The June reports still live in the Pages folder. Fit: Gives the reviewer context; the polish trail is hard to follow. Weight: A supporting story for the portfolio, not the tool itself. Evidence: `docs/index.md`, `.github/polish/INDEX.md`, `docs/_config.yml:10` |

### Measurement correctness

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| CORE1 | EBU R128 loudness | 8.5 | 9.0 | 5 | 8.8 | 1.5 | Uses the ebur128 crate with I, LRA and true-peak modes (src/lib.rs:340); integrated and LRA go null together (src/lib.rs:428-441); true peak is the max over channels, null on digital silence (src/lib.rs:505-524). Golden test against ffmpeg with 0.3 LU, 1.5 LU and 0.6 dB bands (tests/golden_loudness.rs:217-240). The 0.6 dB true-peak band is wide. Fit: Directly serves the core objective and is cross-checked against the reference tool. Weight: Loudness is the main number the catalog stores. Evidence: `src/lib.rs:340`, `src/lib.rs:428`, `tests/golden_loudness.rs:217` |
| CORE2 | Silence detection | 8.0 | 8.5 | 4 | 8.3 | 2.0 | Streaming 30 ms RMS window with O(1) state (src/lib.rs:192-272); per-frame power over all channels so anti-phase stereo is not silence (tests/cli_golden.rs:215). No unit tests inside src for the window edge cases (0 #[test] in src/). Fit: Serves the split use case; boundaries are quantized to about 30 ms, which the README states. Weight: Silence windows split long sessions into songs. Evidence: `src/lib.rs:198`, `tests/cli_golden.rs:191`, `tests/cli_golden.rs:215` |
| CORE3 | Partial decode and error handling | 8.5 | 8.5 | 4 | 8.5 | 1.5 | Corrupt packets are skipped and counted, early end and mid-file layout change flagged, truncation below 99% of declared frames warned (src/lib.rs:376-468); --strict turns these into errors (src/lib.rs:475-480). Covered by tests/contract.rs:238 and tests/cli_golden.rs:273. Fit: A bad file becomes a partial row, not a crash, which is what the batch import needs. Weight: A catalog of real recordings has damaged files. Evidence: `src/lib.rs:376`, `src/lib.rs:459`, `tests/contract.rs:238` |
| CORE4 | Format coverage | 8.0 | 8.0 | 3 | 8.0 | 2.0 | wav, flac, mp3, aac/m4a, ogg/vorbis, adpcm, mkv enabled (Cargo.toml:31). The README now says batch turns .aif, .aiff and .opus files into error rows until those decoders are on (README.md:210-212), which matches src/main.rs:51-53. Fixtures exist only for flac and mp3. Fit: Enough for the catalog, and the batch behaviour is now written down. Weight: Covers what the catalog holds; more formats are a feature line. Evidence: `Cargo.toml:31`, `src/main.rs:51`, `README.md:210`, `tests/fixtures/tone_1khz_1s.flac` |

### Interfaces and contract

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| IFACE1 | CLI ergonomics | 8.3 | 8.5 | 4 | 8.4 | 1.7 | Small hand-written parser with consistent usage errors and exit codes (src/main.rs:64-127); module doc usage now matches USAGE (src/main.rs:3-6). Batch mode still treats -V as an unknown flag (src/main.rs:227). Fit: Fits subprocess use well. Weight: The catalog's main path is 'run a binary, read JSON'. Evidence: `src/main.rs:64`, `src/main.rs:3`, `src/main.rs:227` |
| IFACE2 | Batch mode | 8.5 | 9.0 | 4 | 8.8 | 1.5 | rayon fan-out, per-file catch_unwind, results sorted so stdout is byte-identical across --jobs, live progress and slowest report on stderr (src/main.rs:252-347). Tested in tests/batch.rs:142 and tests/batch.rs:203. All rows are held in memory until the end (src/main.rs:283-293). Fit: Built for the 2000-file import the README describes. Weight: The bulk import path runs through batch. Evidence: `src/main.rs:252`, `tests/batch.rs:203` |
| IFACE3 | Rust library API | 8.5 | 8.0 | 3 | 8.3 | 2.0 | deny(missing_docs), non_exhaustive ScanError, impl AsRef<Path>, a doctest (src/lib.rs:1-19, src/lib.rs:107-138). SCHEMA_VERSION says new fields are additive (src/lib.rs:38-39), but Analysis is deny_unknown_fields (src/lib.rs:152), so an older reader rejects JSON with a new field. Fit: Clean for Rust callers; the additive-field promise and the strict deserializer disagree. Weight: Secondary interface; the catalog uses the binary. Evidence: `src/lib.rs:19`, `src/lib.rs:38`, `src/lib.rs:152` |
| IFACE4 | C ABI | 7.5 | 7.5 | 3 | 7.5 | 2.5 | Every entry point wrapped in catch_unwind (src/ffi.rs:29-60), SAFETY comments, CI compiles and runs examples/c_api.c. No timeout parameter (src/ffi.rs:79), every failure collapses to NULL with no reason, and the header exports an unprefixed SCHEMA_VERSION macro (include/audioscan.h:24). Fit: Works for the planned Swift use; errors are opaque to the caller. Weight: Planned path into a Swift app. Evidence: `src/ffi.rs:29`, `src/ffi.rs:79`, `include/audioscan.h:24`, `examples/c_api.c` |
| IFACE5 | JSON contract stability | 8.5 | 8.5 | 4 | 8.5 | 1.5 | schema_version on every row, a full-contract golden test (tests/contract.rs:163), round-trip through the public type (tests/contract.rs:195), batch rows add bytes via flatten (src/main.rs:180-185). Fit: Exactly what a stored-data consumer needs. Weight: A catalog stores these rows; the contract must not drift. Evidence: `tests/contract.rs:163`, `tests/contract.rs:195`, `src/main.rs:180` |

### Tests and verification

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| TESTS1 | Test breadth | 8.5 | 8.5 | 5 | 8.5 | 1.5 | 27 integration tests across 8 files (tests/*.rs): contract, codecs, batch, timeout, robustness, ffi, cli golden, ffmpeg golden. No unit tests inside src/. I could not run them here: the crates are not cached and installs are out of scope, so this rests on CI (last master CI run green on 2026-07-17). Fit: Covers each behaviour the README promises. Weight: Without tests the 'same numbers' claim is just a claim. Evidence: `tests/contract.rs`, `tests/batch.rs`, `tests/timeout.rs`, `tests/robustness.rs` |
| TESTS2 | Cross-check against ffmpeg | 8.0 | 8.5 | 4 | 8.3 | 2.0 | tests/golden_loudness.rs builds a varied signal with ffmpeg and compares I, LRA and true peak. It returns early, and so passes, when ffmpeg is missing (tests/golden_loudness.rs:188-191); CI installs ffmpeg on Linux only (.github/workflows/ci.yml:23-27), so the macOS leg never runs it. Fit: Checks the main claim, but a skipped test reads as a pass. Weight: The tool claims ffmpeg parity. Evidence: `tests/golden_loudness.rs:187`, `.github/workflows/ci.yml:23` |
| TESTS3 | Verification on a fresh machine | 8.0 | 8.0 | 3 | 8.0 | 2.0 | README Test section lists the CI commands, says the golden test needs ffmpeg on PATH and skips without it, and gives the C smoke commands (README.md:45-62). On this machine `cargo test --offline` still stops at dependency resolution, so I could not run the suite myself. Fit: A stranger now knows what to run and what to install. Weight: A reviewer may want to run it themselves. Evidence: `README.md:45`, `README.md:54` |

### Build, CI and release

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| OPS1 | CI pipeline | 9.0 | 8.5 | 4 | 8.8 | 1.5 | .github/workflows/ci.yml runs fmt, clippy with -D warnings, debug and release tests, doctests, a C ABI smoke on Linux, on ubuntu and macos, plus an MSRV 1.88 check. Recent master runs were green. Actions are pinned to tags, not commits. Fit: Strong signal for a hiring reviewer. Weight: CI is the only place the tests ran for this review. Evidence: `.github/workflows/ci.yml` |
| OPS2 | Release and distribution | 6.5 | 7.5 | 3 | 7.0 | 3.5 | release.yml builds on v* tags only. v0.1.0 has two assets; the macos-x86_64 leg (macos-13 runner) left none. No checksums, no changelog. The README now describes the assets that exist (README.md:35-37). The workflow itself is unchanged. Fit: Users now know Intel Macs build from source; the gap in the release itself remains. Weight: Prebuilt binaries widen the audience past Rust users. Evidence: `.github/workflows/release.yml`, `README.md:35` |
| OPS3 | Dependency hygiene | 7.5 | 8.0 | 3 | 7.8 | 2.5 | Cargo.lock committed; symphonia 0.5 with the 0.6 bump listed as open (README.md:227-228); thiserror 1.0 (Cargo.toml:25) while 2.x exists. No dependabot or advisory check. Fit: Fine for a small tool; the decoder bump matters most. Weight: Old audio decoders are an attack and bug surface. Evidence: `Cargo.toml:25`, `Cargo.lock`, `README.md:227` |
| OPS4 | Repo layout and hygiene | 8.0 | 8.0 | 2 | 8.0 | 2.0 | .gitignore covers /target and generated /samples; no stray or generated files in the tree; two license files; polish reports live next to the published note in docs/. Fit: Clean enough for a reviewer. Weight: A tidy tree reads as care, but is not the product. Evidence: `.gitignore`, `docs/_config.yml` |

### Safety, privacy and showcase fit

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| TRUST1 | Unsafe code and panic isolation | 8.5 | 8.5 | 4 | 8.5 | 1.5 | unsafe only in src/ffi.rs with SAFETY comments (src/ffi.rs:46, src/ffi.rs:72); catch_unwind per batch file (src/main.rs:262) and at every FFI entry; directory walk does not follow symlinked dirs (src/main.rs:395-398). Single-file mode has no catch_unwind, and there is no fuzzing of decoder input. Fit: Suits a local tool over the owner's own files. Weight: It decodes untrusted media files in-process. Evidence: `src/ffi.rs:46`, `src/main.rs:262`, `src/main.rs:395` |
| TRUST2 | Privacy and public-repo hygiene | 8.5 | 8.5 | 4 | 8.5 | 1.5 | No secrets or employer references found by grep. The published note carries the owner's contact email on purpose (docs/index.md:20, marked with an allowlist pragma). A Cargo.toml comment names the private catalog project (Cargo.toml:29-30), which also ships in the crate. Fit: Nothing harmful; one internal project name is exposed. Weight: Public repo; nothing private should leak. Evidence: `docs/index.md:20`, `Cargo.toml:29` |
| TRUST3 | Licensing clarity | 8.8 | 8.8 | 2 | 8.8 | 1.2 | Cargo.toml:7 says MIT OR Apache-2.0, both license files exist, and the README now has a License section linking both (README.md:230-233). GitHub's sidebar still detects Apache-2.0 only. Fit: Clear in the manifest; not stated where people read. Weight: Needed for reuse; not the point of the project. Evidence: `Cargo.toml:7`, `README.md:230`, `LICENSE-MIT` |
| TRUST4 | Showcase fit | 8.5 | 8.5 | 5 | 8.5 | 1.5 | Real problem and bug as motivation (README.md:12-25), and now a line near the top links the crate, the validation table, CI and the write-up (README.md:6-10). The proof itself (the table) is still below the flag reference. Fit: A reviewer can get from the first screen to the evidence in one click. Weight: This repo is on the portfolio's 'more builds' strip. Evidence: `README.md:6`, `README.md:169`, `.github/workflows/ci.yml` |

## 3. Composite score (importance-weighted /100)

```
theme                              CRAFT/10  FIT/10    WEIGHT(Σraw)   contrib
─────────────────────────────────────────────────────────────────────────────
Documentation and claims (5 cats)      8.36    8.34      20 (21.5%)     17.98
Measurement correctness (4 cats)       8.28    8.56      16 (17.2%)     14.54
Interfaces and contract (5 cats)       8.29    8.36      18 (19.4%)     16.15
Tests and verification (3 cats)        8.21    8.38      12 (12.9%)     10.72
Build, CI and release (4 cats)         7.83    8.04      12 (12.9%)     10.28
Safety, privacy and showcase fit (4 cats)     8.54    8.54      15 (16.1%)     13.77
─────────────────────────────────────────────────────────────────────────────
Σraw weight = 93
Overall Craft /100 = 10 × Σ(wᵢ·craftᵢ) = 82.7
Overall Fit   /100 = 10 × Σ(wᵢ·fitᵢ)   = 83.8
OVERALL       /100 = (Craft + Fit) / 2 = 83.3
```

**OVERALL 83.3 / 100** (craft 82.7, fit 83.8).

Bars: OVERALL ≥ 85: not met. No craft or fit below 7: not met (ops.release). Every weight-5 category at 8 or more: met.

## 4. Top 10 highest-leverage gaps

| # | Gap | Category | Gap × weight | Estimated cost | Round target |
|---|---|---|---|---|---|
| 1 | Owner change to release.yml (all-assets, checksums). | ops.release Release and distribution | 10.5 | M | R2 |
| 2 | Owner decision on the note's reproduction sentence (repro-claim). | docs.claims Claims match the repo | 10.0 | S | R2 |
| 3 | Add a silencedetect cross-check to the golden test (vs-ffmpeg). | core.silence Silence detection | 8.0 | M | R2 |
| 4 | Mark the test #[ignore] when ffmpeg is absent or require it in CI (no-silent-pass). | tests.golden Cross-check against ffmpeg | 8.0 | S | R2 |
| 5 | Consider moving Validation above Use so the numbers sit on the first screen. | docs.readme-first README first screen | 7.5 | S | R2 |
| 6 | Add the varied signal to tools/make_signal.py so both rows rebuild without the test harness. | docs.validation-docs Validation and reproduction | 7.5 | S | R2 |
| 7 | Add a second golden signal and document the true-peak band (tp-tight). | core.loudness EBU R128 loudness | 7.5 | M | R2 |
| 8 | Add an error-out parameter and prefix the macro in a versioned ABI change (errors, prefix). | iface.capi C ABI | 7.5 | M | R2 |
| 9 | Add unit tests for SilenceTracker edges (unit). | tests.test-suite Test breadth | 7.5 | M | R2 |
| 10 | Bump symphonia to 0.6 in its own PR with CI (current). | ops.deps Dependency hygiene | 7.5 | M | R2 |

## Deltas against round 0

OVERALL 80.7 → 83.3 (Δ +2.6); craft 80.4 → 82.7; fit 81.0 → 83.8.

| Category | Before | After | Δ |
|---|---|---|---|
| docs.readme-first README first screen | 7.8 | 8.5 | +0.7 |
| docs.usage-ref Usage and output reference | 8.5 | 8.8 | +0.3 |
| docs.validation-docs Validation and reproduction | 7.3 | 8.5 | +1.2 |
| docs.claims Claims match the repo | 7.0 | 7.5 | +0.5 |
| docs.write-up Published note and polish history | 8.0 | 8.5 | +0.5 |
| core.formats Format coverage | 7.5 | 8.0 | +0.5 |
| iface.cli CLI ergonomics | 8.3 | 8.4 | +0.1 |
| tests.local-verify Verification on a fresh machine | 7.0 | 8.0 | +1.0 |
| ops.release Release and distribution | 6.8 | 7.0 | +0.2 |
| trust.license Licensing clarity | 8.0 | 8.8 | +0.8 |
| trust.showcase Showcase fit | 8.0 | 8.5 | +0.5 |

## Stall guard

One round done. Remaining gap to 85 at round 0 was 4.3 points; round 1 closed 2.6, about 60%, so it is not a weak round. Round 2 would be code and owner work, not more README text:

- tests: make the ffmpeg golden test visible when skipped, add a silencedetect cross-check, unit-test `SilenceTracker` edges;
- contract: settle `deny_unknown_fields` against the additive-field promise;
- CLI: accept `-V` in batch, with a test;
- README: move Validation above Use; add the varied signal to `tools/make_signal.py`;
- owner gates: release workflow fix for the missing macOS x86_64 asset and checksums, the note's reproduction sentence, the symphonia 0.6 bump.

With those, OVERALL should pass 85 and the release floor can clear. Without the owner's release change the floor bar stays unmet however much else is polished.

## Open questions for human judgment

1. Published note (`docs/index.md:80`): reword "the whole table reproduces from the repo in three commands", or extend `tools/make_signal.py` so it becomes true?
2. Release workflow: drop, move or keep the macOS x86_64 leg that produced no v0.1.0 asset? Add checksums?
3. `Cargo.toml` comment names the private catalog project and ships in the crate. Keep or reword?
4. Keep `deny_unknown_fields` on `Analysis`, or drop it so new JSON fields are truly additive for Rust readers?
5. Leave the June Polish reports in `docs/` (excluded from the site), or move them under `.github/polish/`?
6. The README now links the write-up at the Pages address from the repo settings. I could not open that address or docs.rs from this machine; worth a click to confirm both are live.
