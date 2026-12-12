# Polish: audioscan, round 0 (audit and plan)

*Generated 2026-12-12 by Claude via the Polish protocol (Endenza `plugins/endenza/skills/polish/`).*

## 1. Subject + bar

- **Subject:** the whole audioscan repository (Rust CLI, batch mode, library, C ABI, docs, CI).
- **Project:** audioscan.
- **Objectives (from README.md):** decode an audio file once and report its format, EBU R128 loudness and silence windows as JSON, with the same numbers ffmpeg gives, for a private music catalog that calls it as a binary, in batch, or through a C ABI. As a portfolio piece, show careful and verified systems work to a reviewer who opens the repo cold.
- **Bar:** showcase-ready. OVERALL ≥ 85, no craft or fit below 7, every weight-5 category at 8 or more.
- **Methodology:** three numbers per category (craft 0-10 with file:line evidence, fit 0-10 against the objectives, weight 1-5 for importance). Score = (craft + fit) / 2, gap = 10 - min(craft, fit), OVERALL = 10 × weighted mean of scores. 25 categories across 6 themes; the arithmetic comes from `polish_gen.py`.
- **Earlier rounds:** a June 2026 Polish loop (`docs/POLISH_2026-06-03_audioscan*.md`) used a different bar (craft and fit ≥ 9.0) and ended at craft 9.04, fit 9.18. This round uses the showcase bar and a wider set of categories (docs, claims, release, privacy), so the numbers are not comparable.
- **What I could and could not run:** `cargo fmt --check` passes on the base commit. `cargo test --offline` stops at dependency resolution because no crates are cached here and installs are out of scope, so test results rest on the repo's CI (recent master runs green). I re-ran the ffmpeg side of both validation rows with ffmpeg 6 on this machine and got the numbers in the README table.

## 2. Per-theme tables

### Documentation and claims

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| DOCS1 | README first screen | 8.0 | 7.5 | 5 | 7.8 | 2.5 | What and why are clear in the first 19 lines (README.md:1-19), with the real ffmpeg-scrape bug as motivation. No link to the published write-up, crate page or docs.rs, no test command, no license line. Fit: Explains the tool well but does not put the proof (validation, tests, release) within reach of the first screen. Weight: The portfolio links here and the README is the first thing a reviewer reads. Evidence: `README.md:1`, `README.md:21` |
| DOCS2 | Usage and output reference | 8.5 | 8.5 | 4 | 8.5 | 1.5 | Every flag, batch semantics, stderr breadcrumb format and exit codes 0/1/2 are documented (README.md:38-103); output fields and null rules at README.md:105-141. Fit: Matches what a catalog integrator needs to call it as a subprocess. Weight: A CLI is only usable if flags, output and exit codes are written down. Evidence: `README.md:38`, `README.md:99`, `README.md:105` |
| DOCS3 | Validation and reproduction | 7.5 | 7.0 | 5 | 7.3 | 3.0 | Validation table at README.md:143-153. The reproduce block (README.md:155-161) only builds the first signal; tools/make_signal.py makes only that one. The varied-level row is generated inside tests/golden_loudness.rs:66 and the README does not say so. I reran the ffmpeg side of both rows locally: -6.3 LUFS, -3.0 peak, silence 6 to 12 s; and -9.5 LUFS, LRA 11.0 LU, all matching the table. Fit: The headline claim is checkable for one row only from the README; the second row needs a reader to find the test. Weight: The pitch is 'same numbers as ffmpeg'; the reviewer must be able to check that. Evidence: `README.md:143`, `README.md:155`, `tools/make_signal.py`, `tests/golden_loudness.rs:66` |
| DOCS4 | Claims match the repo | 7.0 | 7.0 | 4 | 7.0 | 3.0 | README.md:29 says prebuilt macOS and Linux binaries are on each release; the only release, v0.1.0, carries linux-x86_64 and macos-arm64, and the macos-x86_64 leg of .github/workflows/release.yml produced no asset. The published note says the whole table reproduces in three commands (docs/index.md:80), which holds for row 1 only. crates.io shows audioscan 0.1.0 published, so README.md:24 holds. The note's 27 tests across eight files matches tests/. Fit: Most claims hold; two are wider than the evidence. Weight: An overclaim found by a reviewer costs more trust than a modest claim. Evidence: `README.md:29`, `docs/index.md:80`, `.github/workflows/release.yml` |
| DOCS5 | Published note and polish history | 8.0 | 8.0 | 2 | 8.0 | 2.0 | docs/index.md is a readable long-form note; docs/_config.yml:10-14 keeps the June polish reports off the site. The three June polish docs sit in docs/ with no index tying them to later rounds. Fit: Gives the reviewer context; the polish trail is hard to follow. Weight: A supporting story for the portfolio, not the tool itself. Evidence: `docs/index.md`, `docs/_config.yml:10`, `docs/POLISH_2026-06-03_audioscan_R4-R7.md` |

### Measurement correctness

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| CORE1 | EBU R128 loudness | 8.5 | 9.0 | 5 | 8.8 | 1.5 | Uses the ebur128 crate with I, LRA and true-peak modes (src/lib.rs:340); integrated and LRA go null together (src/lib.rs:428-441); true peak is the max over channels, null on digital silence (src/lib.rs:505-524). Golden test against ffmpeg with 0.3 LU, 1.5 LU and 0.6 dB bands (tests/golden_loudness.rs:217-240). The 0.6 dB true-peak band is wide. Fit: Directly serves the core objective and is cross-checked against the reference tool. Weight: Loudness is the main number the catalog stores. Evidence: `src/lib.rs:340`, `src/lib.rs:428`, `tests/golden_loudness.rs:217` |
| CORE2 | Silence detection | 8.0 | 8.5 | 4 | 8.3 | 2.0 | Streaming 30 ms RMS window with O(1) state (src/lib.rs:192-272); per-frame power over all channels so anti-phase stereo is not silence (tests/cli_golden.rs:215). No unit tests inside src for the window edge cases (0 #[test] in src/). Fit: Serves the split use case; boundaries are quantized to about 30 ms, which the README states. Weight: Silence windows split long sessions into songs. Evidence: `src/lib.rs:198`, `tests/cli_golden.rs:191`, `tests/cli_golden.rs:215` |
| CORE3 | Partial decode and error handling | 8.5 | 8.5 | 4 | 8.5 | 1.5 | Corrupt packets are skipped and counted, early end and mid-file layout change flagged, truncation below 99% of declared frames warned (src/lib.rs:376-468); --strict turns these into errors (src/lib.rs:475-480). Covered by tests/contract.rs:238 and tests/cli_golden.rs:273. Fit: A bad file becomes a partial row, not a crash, which is what the batch import needs. Weight: A catalog of real recordings has damaged files. Evidence: `src/lib.rs:376`, `src/lib.rs:459`, `tests/contract.rs:238` |
| CORE4 | Format coverage | 7.5 | 7.5 | 3 | 7.5 | 2.5 | wav, flac, mp3, aac/m4a, ogg/vorbis, adpcm, mkv enabled (Cargo.toml:31, README.md:167-171). Batch collects .aif, .aiff and .opus (src/main.rs:49-51) though those decoders are off, so they become error rows; the README does not say so. Fixtures exist only for flac and mp3 (tests/fixtures/). Fit: Enough for the catalog; the batch/format mismatch can surprise a user. Weight: Covers what the catalog holds; more formats are a feature line. Evidence: `Cargo.toml:31`, `src/main.rs:49`, `README.md:167` |

### Interfaces and contract

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| IFACE1 | CLI ergonomics | 8.0 | 8.5 | 4 | 8.3 | 2.0 | Small hand-written parser with consistent usage errors and exit codes (src/main.rs:62-125); clean JSON on stdout and timing on stderr (src/main.rs:136-141). The module doc usage at src/main.rs:3-4 is missing --pretty and --timeout. Batch mode treats -V as an unknown flag (src/main.rs:225). Fit: Fits subprocess use well. Weight: The catalog's main path is 'run a binary, read JSON'. Evidence: `src/main.rs:62`, `src/main.rs:3`, `src/main.rs:225` |
| IFACE2 | Batch mode | 8.5 | 9.0 | 4 | 8.8 | 1.5 | rayon fan-out, per-file catch_unwind, results sorted so stdout is byte-identical across --jobs, live progress and slowest report on stderr (src/main.rs:250-345). Tested in tests/batch.rs:142 and tests/batch.rs:203. All rows are held in memory until the end (src/main.rs:281-291). Fit: Built for the 2000-file import the README describes. Weight: The bulk import path runs through batch. Evidence: `src/main.rs:250`, `tests/batch.rs:203` |
| IFACE3 | Rust library API | 8.5 | 8.0 | 3 | 8.3 | 2.0 | deny(missing_docs), non_exhaustive ScanError, impl AsRef<Path>, a doctest (src/lib.rs:1-19, src/lib.rs:107-138). SCHEMA_VERSION says new fields are additive (src/lib.rs:38-39), but Analysis is deny_unknown_fields (src/lib.rs:152), so an older reader rejects JSON with a new field. Fit: Clean for Rust callers; the additive-field promise and the strict deserializer disagree. Weight: Secondary interface; the catalog uses the binary. Evidence: `src/lib.rs:19`, `src/lib.rs:38`, `src/lib.rs:152` |
| IFACE4 | C ABI | 7.5 | 7.5 | 3 | 7.5 | 2.5 | Every entry point wrapped in catch_unwind (src/ffi.rs:29-60), SAFETY comments, CI compiles and runs examples/c_api.c. No timeout parameter (src/ffi.rs:79), every failure collapses to NULL with no reason, and the header exports an unprefixed SCHEMA_VERSION macro (include/audioscan.h:24). Fit: Works for the planned Swift use; errors are opaque to the caller. Weight: Planned path into a Swift app. Evidence: `src/ffi.rs:29`, `src/ffi.rs:79`, `include/audioscan.h:24`, `examples/c_api.c` |
| IFACE5 | JSON contract stability | 8.5 | 8.5 | 4 | 8.5 | 1.5 | schema_version on every row, a full-contract golden test (tests/contract.rs:163), round-trip through the public type (tests/contract.rs:195), batch rows add bytes via flatten (src/main.rs:178-183). Fit: Exactly what a stored-data consumer needs. Weight: A catalog stores these rows; the contract must not drift. Evidence: `tests/contract.rs:163`, `tests/contract.rs:195`, `src/main.rs:178` |

### Tests and verification

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| TESTS1 | Test breadth | 8.5 | 8.5 | 5 | 8.5 | 1.5 | 27 integration tests across 8 files (tests/*.rs): contract, codecs, batch, timeout, robustness, ffi, cli golden, ffmpeg golden. No unit tests inside src/. I could not run them here: the crates are not cached and installs are out of scope, so this rests on CI (last master CI run green on 2026-07-17). Fit: Covers each behaviour the README promises. Weight: Without tests the 'same numbers' claim is just a claim. Evidence: `tests/contract.rs`, `tests/batch.rs`, `tests/timeout.rs`, `tests/robustness.rs` |
| TESTS2 | Cross-check against ffmpeg | 8.0 | 8.5 | 4 | 8.3 | 2.0 | tests/golden_loudness.rs builds a varied signal with ffmpeg and compares I, LRA and true peak. It returns early, and so passes, when ffmpeg is missing (tests/golden_loudness.rs:188-191); CI installs ffmpeg on Linux only (.github/workflows/ci.yml:23-27), so the macOS leg never runs it. Fit: Checks the main claim, but a skipped test reads as a pass. Weight: The tool claims ffmpeg parity. Evidence: `tests/golden_loudness.rs:187`, `.github/workflows/ci.yml:23` |
| TESTS3 | Verification on a fresh machine | 7.0 | 7.0 | 3 | 7.0 | 3.0 | The README has a build line (README.md:32-36) but no test command, and the golden test needs ffmpeg on PATH, which is not stated. On this machine `cargo test --offline` stops at dependency resolution, so nothing could be run without a crate download. Fit: A stranger can build it; running the checks takes guesswork. Weight: A reviewer may want to run it themselves. Evidence: `README.md:32`, `tests/golden_loudness.rs:188` |

### Build, CI and release

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| OPS1 | CI pipeline | 9.0 | 8.5 | 4 | 8.8 | 1.5 | .github/workflows/ci.yml runs fmt, clippy with -D warnings, debug and release tests, doctests, a C ABI smoke on Linux, on ubuntu and macos, plus an MSRV 1.88 check. Recent master runs were green. Actions are pinned to tags, not commits. Fit: Strong signal for a hiring reviewer. Weight: CI is the only place the tests ran for this review. Evidence: `.github/workflows/ci.yml` |
| OPS2 | Release and distribution | 6.5 | 7.0 | 3 | 6.8 | 3.5 | release.yml builds on v* tags only. v0.1.0 has two assets; the macos-x86_64 leg (macos-13 runner) left none. No checksums, no changelog. crates.io has 0.1.0. Fit: Covers Linux and Apple silicon; Intel Mac users must build. Weight: Prebuilt binaries widen the audience past Rust users. Evidence: `.github/workflows/release.yml`, `Cargo.toml:3` |
| OPS3 | Dependency hygiene | 7.5 | 8.0 | 3 | 7.8 | 2.5 | Cargo.lock committed; symphonia 0.5 with the 0.6 bump listed as open (README.md:186-187); thiserror 1.0 (Cargo.toml:25) while 2.x exists. No dependabot or advisory check. Fit: Fine for a small tool; the decoder bump matters most. Weight: Old audio decoders are an attack and bug surface. Evidence: `Cargo.toml:25`, `Cargo.lock`, `README.md:186` |
| OPS4 | Repo layout and hygiene | 8.0 | 8.0 | 2 | 8.0 | 2.0 | .gitignore covers /target and generated /samples; no stray or generated files in the tree; two license files; polish reports live next to the published note in docs/. Fit: Clean enough for a reviewer. Weight: A tidy tree reads as care, but is not the product. Evidence: `.gitignore`, `docs/_config.yml` |

### Safety, privacy and showcase fit

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| TRUST1 | Unsafe code and panic isolation | 8.5 | 8.5 | 4 | 8.5 | 1.5 | unsafe only in src/ffi.rs with SAFETY comments (src/ffi.rs:46, src/ffi.rs:72); catch_unwind per batch file (src/main.rs:260) and at every FFI entry; directory walk does not follow symlinked dirs (src/main.rs:393-396). Single-file mode has no catch_unwind, and there is no fuzzing of decoder input. Fit: Suits a local tool over the owner's own files. Weight: It decodes untrusted media files in-process. Evidence: `src/ffi.rs:46`, `src/main.rs:260`, `src/main.rs:393` |
| TRUST2 | Privacy and public-repo hygiene | 8.5 | 8.5 | 4 | 8.5 | 1.5 | No secrets or employer references found by grep. The published note carries the owner's contact email on purpose (docs/index.md:20, marked with an allowlist pragma). A Cargo.toml comment names the private catalog project (Cargo.toml:29-30), which also ships in the crate. Fit: Nothing harmful; one internal project name is exposed. Weight: Public repo; nothing private should leak. Evidence: `docs/index.md:20`, `Cargo.toml:29` |
| TRUST3 | Licensing clarity | 8.0 | 8.0 | 2 | 8.0 | 2.0 | Cargo.toml:7 says MIT OR Apache-2.0 and both LICENSE-APACHE and LICENSE-MIT exist; GitHub's sidebar reports Apache-2.0 only; README has no License section. Fit: Clear in the manifest; not stated where people read. Weight: Needed for reuse; not the point of the project. Evidence: `Cargo.toml:7`, `LICENSE-APACHE`, `LICENSE-MIT` |
| TRUST4 | Showcase fit | 8.0 | 8.0 | 5 | 8.0 | 2.0 | Real problem, real bug as motivation (README.md:6-19), verified numbers, CI matrix, C ABI, published crate. The README does not point to the write-up and puts proof behind several screens of flag reference. Fit: Shows careful systems work; the path to that evidence could be shorter. Weight: This repo is on the portfolio's 'more builds' strip. Evidence: `README.md:6`, `README.md:143`, `.github/workflows/ci.yml` |

## 3. Composite score (importance-weighted /100)

```
theme                              CRAFT/10  FIT/10    WEIGHT(Σraw)   contrib
─────────────────────────────────────────────────────────────────────────────
Documentation and claims (5 cats)      7.78    7.53      20 (21.5%)     16.51
Measurement correctness (4 cats)       8.19    8.47      16 (17.2%)     14.38
Interfaces and contract (5 cats)       8.22    8.36      18 (19.4%)     16.11
Tests and verification (3 cats)        7.96    8.12      12 (12.9%)     10.40
Build, CI and release (4 cats)         7.83    7.92      12 (12.9%)     10.22
Safety, privacy and showcase fit (4 cats)     8.27    8.27      15 (16.1%)     13.33
─────────────────────────────────────────────────────────────────────────────
Σraw weight = 93
Overall Craft /100 = 10 × Σ(wᵢ·craftᵢ) = 80.4
Overall Fit   /100 = 10 × Σ(wᵢ·fitᵢ)   = 81.0
OVERALL       /100 = (Craft + Fit) / 2 = 80.7
```

**OVERALL 80.7 / 100** (craft 80.4, fit 81.0).

Bars: OVERALL ≥ 85: not met. No craft or fit below 7: not met (ops.release). Every weight-5 category at 8 or more: not met (docs.readme-first, docs.validation-docs).

## 4. Top 10 highest-leverage gaps

| # | Gap | Category | Gap × weight | Estimated cost | Round target |
|---|---|---|---|---|---|
| 1 | Point the README at the golden test for the varied-signal row (row2-repro). | docs.validation-docs Validation and reproduction | 15.0 | S | R1 |
| 2 | Add a links line under the intro and a Test section (links, test-cmd). | docs.readme-first README first screen | 12.5 | S | R1 |
| 3 | Fix the README release sentence (release-claim); the note's sentence is the owner's published text, so it goes to open questions (repro-claim). | docs.claims Claims match the repo | 12.0 | S | R1 |
| 4 | Fix the README claim now (claim); the workflow change is the owner's (all-assets, checksums). | ops.release Release and distribution | 10.5 | M | R2 |
| 5 | README links line and test section (proof-near-top). | trust.showcase Showcase fit | 10.0 | S | R1 |
| 6 | Add a Test section (test-section). | tests.local-verify Verification on a fresh machine | 9.0 | S | R1 |
| 7 | Add a silencedetect cross-check to the golden test (vs-ffmpeg). | core.silence Silence detection | 8.0 | M | R2 |
| 8 | Sync the module doc now (doc-sync); accept -V in batch with a test in round 2 (version-both). | iface.cli CLI ergonomics | 8.0 | S | R1 |
| 9 | Mark the test #[ignore] when ffmpeg is absent or require it in CI (no-silent-pass). | tests.golden Cross-check against ffmpeg | 8.0 | S | R2 |
| 10 | Add a second golden signal and document the true-peak band (tp-tight). | core.loudness EBU R128 loudness | 7.5 | M | R2 |

## 5. Sequenced plan to 10/10

- **Round 1 (this pass, docs and text only, one slot):**
  - Slot α. README: a links line under the intro (crate, API docs, write-up, CI); a Test section with the exact commands and the ffmpeg prerequisite; the release sentence matched to the v0.1.0 assets; the reproduce block says the varied-signal row comes from `tests/golden_loudness.rs`; the Formats section says what batch does with .aif, .aiff and .opus files; a License section. Closes readme-first (links, test-cmd), validation-docs (row2-repro), claims (release-claim), release (claim), local-verify (test-section), formats (doc-mismatch), license (readme), showcase (proof-near-top).
  - Slot α, same commit series. `src/main.rs` module doc usage lines brought in line with `USAGE` (comment only). Closes usage-ref (no-drift) and cli (doc-sync).
  - Slot α. `.github/polish/INDEX.md` listing every Polish round, June and December. Closes write-up (index).
- **Round 2 (code, needs CI, after round 1 merges):**
  - Slot α. Tests: make the ffmpeg golden test visible when skipped (`#[ignore]` with a reason, or require ffmpeg on both CI legs); add a silencedetect cross-check; unit tests for `SilenceTracker` edges (golden.no-silent-pass, silence.vs-ffmpeg, test-suite.unit).
  - Slot β. Contract: decide between dropping `deny_unknown_fields` and rewording the additive-field promise; regenerate `include/audioscan.h` if a doc comment changes (lib-api.compat, schema.rule).
  - Slot γ. CLI: accept `-V` in batch mode with a test (cli.version-both).
  - Owner gate: release workflow change for the missing macOS x86_64 asset and checksums (release.all-assets, release.checksums); symphonia 0.6 bump (deps.current).
- **Deferred / out of scope:**
  - batch.streaming: holding results in memory is fine at the catalog's 2000-file scale; ordered streaming adds complexity for no current user.
  - safety.fuzz: a cargo-fuzz target is worth having, but it needs nightly tooling and long runs; not cost-effective for a portfolio pass.
  - hygiene.reports-out: moving the June reports out of `docs/` changes the published folder layout; owner's call.
  - capi.errors and capi.prefix: an ABI change; do it once, together with a version bump, when the Swift app needs it.

## 6. Cost estimate

| Round | Slots | Tokens | Wall time | Human time |
|---|---|---|---|---|
| Round 1 (docs) | 1 | ~40k | ~30 min | ~10 min review |
| Round 2 (tests, contract, CLI) | 3 | ~120k | ~90 min | ~20 min review, plus the two owner gates |
| Deferred items | - | - | days (fuzzing, ABI v2) | owner decisions |

Round 1 alone should reach about 84-85. Round 2 is needed for the weight-5 floor on validation and for the release floor, which also needs the owner's workflow change. 9.0+ in every category needs the deferred items and is not cost-effective for this tool.

## 7. Open questions for human judgment

1. The published note says the whole validation table reproduces in three commands (`docs/index.md:80`). That holds for the first row only; the second row comes from the golden test. Reword the note, or add a second signal to `tools/make_signal.py`? I left the note alone because it is published text under your byline.
2. The release workflow's macOS x86_64 leg produced no asset for v0.1.0. Drop that leg, move it to a supported runner, or keep it? Workflow files are yours to change.
3. `Cargo.toml` has a comment naming the private catalog project, and it ships in the published crate. Keep or reword?
4. JSON compatibility: keep `deny_unknown_fields` on `Analysis` (strict readers) or drop it so the "new fields are additive" promise holds for Rust readers?
5. GitHub reports the license as Apache-2.0 only, while the crate is dual MIT OR Apache-2.0. This is how GitHub detects it; no change made, flagged for awareness.
6. The June Polish reports live in `docs/`, the Pages folder, excluded by `_config.yml`. Leave them, or move them next to this round under `.github/polish/`?

## 8. Honesty checklist

- [x] Every CRAFT grade cites at least one specific piece of evidence (file:line, test, release asset, CI run).
- [x] Every FIT grade names the objective it serves or misses.
- [x] Every WEIGHT has a one-line reason; weights run 2 to 5.
- [x] OVERALL is shown with its arithmetic and is not a round ten (80.7).
- [x] Forbidden phrases grepped; none present.
- [x] At least one weakness per theme below 10.
- [x] Calibrated against the showcase bar and the README's own goal, not generic best practice.
- [x] No score rests on tests I ran myself; the test-suite row says it rests on CI and is marked medium confidence.
- [x] Plan has low-cost wins (round 1) and hard categories (deferred, with reasons).
