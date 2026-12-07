# Test baselines: what the suites looked like before and after

Run 2026-12-07 (+08:00) on `turing`, against the working tree carrying the change (now commit
`0ef5f31e7`) and against a clean worktree of `209be8e61` at `/tmp/headchk/terminal`.  Comparing against
HEAD is the whole point: this box has many
red tests that are not related to the change, and "the count went up" is not evidence of anything.

## How to run them here

`turing` has no `pytest` and no system matplotlib: the interpreter is the project's own venv, with
`PYTHONPATH` pointing at the terminal package.

    cd ~/Strata/terminal && PYTHONPATH=. .venv/bin/python tools/test_setup_qwen4.py

`tests/terminal/*.py` need `PYTHONPATH=/home/orange/Strata/terminal` too, and `tools/*.py` import
each other (`test_setup_qwen4` imports `setup` and `strata_mcp`).

## The q4 / qwen4 surface, HEAD vs the change

| file | HEAD | with the change |
|---|---|---|
| `tools/test_qwen4_offered_builds.py` | 5 / OK | 5 / OK |
| `tools/test_setup_qwen4.py` | 89 / **12 failures** | 89 / **12 failures** (identical failure names) |
| `tools/test_strata_mcp.py` | 65 / OK (1 skipped) | 65 / OK (1 skipped) |
| `tools/test_iq_pack.py` | 36 / OK | 36 / OK |
| `tools/test_setup_menu.py` | 26 / OK | 26 / OK |
| `tools/test_setup_choices.py` | 59 / OK | 59 / OK |
| `tests/terminal/test_q4_kv.py` | 36 / OK | 36 / OK |
| `tests/terminal/test_q4_mac_gguf_fit.py` | 6 / OK | 6 / OK |
| `tests/terminal/test_q4_programs.py` | 24 / OK | 24 / OK |
| `tests/terminal/test_drafting_selector_q4.py` | 15 / OK | 15 / OK |
| `tests/terminal/test_mac_qwen4_named_layer.py` | 8 / OK | 8 / OK |
| `tests/terminal/test_pictures_qwen4_fetch.py` | 4 / OK | 4 / OK |
| `tests/terminal/test_qwen4_auto_ultra_plain.py` | 13 / OK | 13 / OK |
| `tests/terminal/test_qwen4_blackwell.py` | 8 / OK | 8 / OK |
| `tests/terminal/test_qwen4_parallel_backend.py` | 10 / OK | 10 / OK |
| `tests/terminal/test_qwen4_vision_reserve.py` | 13 / OK | 13 / OK |
| `tests/terminal/test_q4_ram_reserve.py` | 6 / **2 failures** | 6 / **2 failures** |
| `tests/terminal/test_qwen4_fit.py` | 52 / **3 failures** | 52 / **3 failures** |
| `tests/terminal/test_qwen4_launch.py` | 56 / **4 failures** | 56 / **4 failures** |
| `tools/test_qwen4_download_label.py` | 5 / **24 failures** | 5 / **28 failures** |

Nothing that passed at HEAD fails now, and nothing changed its failure mode.  The `test_setup_qwen4.py`
12 are pre-existing engine-version and context-menu assertions (e.g. `[8192...1048576] !=
[8192...524288]` at line 842, which fails identically in the HEAD worktree).

## The one count that moved: `test_qwen4_download_label.py`

24 failures at HEAD, 28 with the change.  It is **not** a new defect:

* One assertion in one test (`test_the_label_and_the_plan_count_the_shards_the_reader_and_the_drafters_tensors`)
  compares the catalog's `download_gb` against the **full** file set, while the code correctly reports the
  download **minus what is already in the models folder**.  On this box those files are installed, so
  every quant fails it.  The test's own temp-dir isolation does not apply: `Strata.data_dir()` reads the
  installed settings file first and only falls back to `STRATA_DATA_DIR`, so pointing the env variable at
  an empty directory changes nothing.
* The arithmetic is right, verified per build: `label = (shard1 + shard2 + mmproj + drafter) - files on
  disk`.  UD-IQ3_S reports 1.7 GB, which is exactly the drafter (its shard 1, shard 2 and mmproj are all
  on disk); UD-Q4_K_XL reports 26.4 = 24.72 (its shard 1, not installed) + 1.72; UD-Q5/Q6/Q8 report
  shard1 + their larger PLE table + 1.72.
* The 4 extra cases are UD-IQ3_S joining a test that was already red for all six quants, on four
  hypothetical PCs.  On a machine with an empty models folder this test's first assertion passes for
  every build, including the new one.

## The app (TypeScript) side

`app/host` has no tooling on `turing` (no `node_modules` anywhere on the box).  The suite was run on the
workstation against a copy of the tree: `tar` over ssh syncs `app/host/{server,src,tests}`,
`app/host/package.json`, `terminal/strata_control/`, `terminal/setup.py`, `terminal/strata_cli/` and
`terminal/tools/` into `/tmp/opencode/apphost-verify` (which holds the `node_modules`), then

    cd /tmp/opencode/apphost-verify/app/host && node --test tests/*.mjs
    cd /tmp/opencode/apphost-verify/app/host && ./node_modules/.bin/tsc --noEmit

The qwen4 test reads the Python files through `../../terminal/strata_control/*.py`, so a stale Python
copy there makes it fail for the wrong reason -- that copy still carried `UD-Q2_K_XL` in
`GGUF_QUANT_NAMES` and produced one false failure before it was re-synced.

Result: **2695 tests, 2547 pass, 0 fail, 2 skipped, 146 todo**; `tsc --noEmit` exits 0.  One flake to know
about: `split-qa2-skills` failed in a first full run and passed standalone twice, so a single full-suite
failure there is noise, not a break.

## The re-pin run (2026-12-08, `63b9124e7`)

The same surface again against the HEAD worktree, after moving `UD-IQ3_S`'s revision pin:

| file | `0ef5f31e7` | with the re-pin |
|---|---|---|
| `tools/test_setup_qwen4.py` | 89 / **12 failures** | 89 / **12 failures** (identical names) |
| `tools/test_qwen4_offered_builds.py` | 5 / OK | 5 / OK |
| `tools/test_download_source.py` | OK | OK |
| `tools/test_mtp_fetch_slow.py` | OK | OK |
| `tools/test_strata_mcp.py` | 65 / OK (1 skipped) | 65 / OK (1 skipped) |
| `tools/test_iq_pack.py`, `test_setup_menu.py`, `test_setup_choices.py` | OK | OK |
| `tests/terminal/test_q4_ram_reserve.py` | 6 / **2 failures** | 6 / **2 failures** |
| `tests/terminal/test_qwen4_fit.py` | 52 / **3 failures** | 52 / **3 failures** |
| `tests/terminal/test_qwen4_launch.py` | 56 / **4 failures** | 56 / **4 failures** |
| `app/host`: `node --test tests/`, `tsc --noEmit` | 2695 / 2547 pass / 0 fail | `qwen4-family.test.mjs` 23 / 23 pass, `tsc` exit 0 |

`tools/test_download_source.py` and `tools/test_mtp_fetch_slow.py` matter here specifically: they build
download URLs per build, so they are the check that routing the address through `gguf_revision(build)`
did not break the fallback path for builds that have no override.

The full JS run on the workstation's stripped copy reports 36 failures, all of them the copy's own gaps
(`app/desktop/src-tauri/...` and similar files that were never synced) -- the earlier clean run had the
full tree.  The qwen4 mirror test itself is green, which is what this change touches.

## What was verified about the change itself

* `GGUF_BUILDS` == `qwen4_fit.GGUF_QUANT_NAMES` == `server/qwen4.mjs` == `src/lib/qwen4.ts`, in the same
  order; title maps equal in both JS mirrors; a `GGUF_QUANTS` row and a `BUILD_ABOUT` line for all seven.
* Every row pins shard 1 as `(name, bytes, 64-hex oid)` and the name follows its own quant.
* The mirror test's expectations (`pyBuilds`, `QWEN4_ALL_BUILDS`, PLE-kind table, the 7-way
  distinct-trunk-view count, the `[-7:]` slice) agree with the Python lists.
* No Qwen4 `UD-Q2_K_XL` reference anywhere in the committed tree; the 9 remaining `UD-Q2_K_XL` hits in the
  repo are the Qwen3.8-Flash-Next and Inkling-2-Mini tables and the gpu/mac fit data, untouched.
