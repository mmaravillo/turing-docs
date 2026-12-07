# UD-IQ3_S: the quant added to the Qwen4-35B-A3B GGUF menu

Added 2026-12-07 (+08:00).  Offered to the setup menu, the app screens and `strata launch` as
`UD-IQ3_S`; the run config it produces is `qwen4-35b-a3b-ud-iq3_s`.  **Staged, never committed**: the
branch `qwen4-ud-quants` still points at `209be8e61` ("Merge Control 0.1.75.2 and the 0.1.75.1 engine
update into main"), with 11 files staged, 37 insertions and 32 deletions.

## Where the numbers came from

Nothing was assumed from the quant's name.  Two sources, both re-run on 2026-12-07:

* **Download sizes and SHA-256s**: the Hugging Face file API at the revision the code already pins --
  `GET https://huggingface.co/api/models/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/<folder>`,
  reading `size` and `lfs.oid` for each `.gguf`.
* **Tensor types and bits-per-weight**: `~/Strata/terminal/tools/quantscope.py` over the GGUF headers
  (local file for the installed shard, and header-only HTTP range reads of `UD-IQ3_XXS`'s shard 1 at
  the same revision for the comparison).  `quantscope`'s own line: file names are recipe labels, the
  header is the ground truth.

| file | bytes | LFS oid (sha256) |
|---|---|---|
| `UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf` | 18,288,935,008 | `63ad2e3c3a7c34cc35d68f94e57a9de3b809831f869510fc2a31663874f21f74` |
| shard 2 (the IQ4_NL PLE table, same in `UD-Q4_K_XL`, `UD-IQ3_XXS`, `UD-IQ3_S`) | 11,520,258,240 | `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4` |

The identical shard 2 oid is what lets `GGUF_PLE_SHARDS` stay untouched: the row takes the existing
`IQ4_NL` kind, and a box that already has UD-Q4_K_XL downloads only shard 1.

Measured tensor numbers (`quantscope`, shard 1):

| | overall bits/weight | routed experts | expert bits/weight | token embedding |
|---|---|---|---|---|
| UD-IQ3_S | 4.07 | 15.97 GB | 3.87 (IQ4_XS 43%, IQ3_S 29%, Q4_K 18%, IQ3_XXS 10%) | Q5_K |
| UD-IQ3_S trunk view (what the engine loads) | 4.06 | 15.52 GB | 3.85 | Q5_K |
| UD-IQ3_XXS | 3.83 | 14.63 GB | 3.54 | IQ4_NL |

The first version of the `BUILD_ABOUT` line said "expert tensors 15.2 GB against 13.9 GB"; those
figures were wrong by ~0.75 GB each and were corrected to 15.97 GB against 14.63 GB after
`quantscope` was run.  The hint's 4.07 and 3.83 bits were already right.

## What the catalog row says

    "UD-IQ3_S": {"title": "UD-IQ3_S (Unsloth GGUF)",
                 "hint": "the middle of the small quants: 4.07 bits a weight (UD-IQ3_XXS: 3.83)",
                 "top1": None, "kl": None, "vram_min_gib": 17.0, "extra_gb": 20.6,
                 "trunk_view": 17_802_148_992, "pack": 819_743_042,
                 "shard1": ("Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf", 18_288_935_008, "63ad2e3c...")}

* `top1` and `kl` are **`null`**: the golden probe has not been run for this quant, and no text in the
  tree may claim one quant is better than another.  They stay `null` until the probe runs.
* `trunk_view` and `pack` are the byte sizes the 2026-12-07 install on this box actually wrote --
  verified byte-for-byte against `~/Strata-data` (`trunk40-UD-IQ3_S.gguf` is 17,802,148,992 and the pack
  folder sums to 819,743,042).
* `extra_gb` = trunk view + pack + about 2 GB of slack (18.62 + ~2.0 = 20.6), the same convention the
  UD-Q5_K_XL / UD-Q6_K_XL / UD-Q8_K_XL rows use.
* `vram_min_gib: 17.0` is the "everything on the card" floor, a hint and never a block (this is an MoE:
  what does not fit streams from RAM/SSD).

## The 11 staged files

Every place the quant had to be known, and what changed there:

| file | change |
|---|---|
| `terminal/strata_control/qwen4_family.py` | `GGUF_BUILDS` gains `UD-IQ3_S` after `UD-IQ3_XXS` (ordered by download size); a `GGUF_QUANTS` row; a `BUILD_ABOUT` line; `UD-IQ3_XXS`'s "the smallest" wording softened to "a small pick" since it is no longer the smallest above it; `GGUF_PLE_SHARDS`' comment says "the IQ3 and Q4 quants" instead of naming the old set |
| `terminal/strata_control/qwen4_fit.py` | `GGUF_QUANT_NAMES` gains `UD-IQ3_S` (a test pins it equal to `GGUF_BUILDS`) |
| `app/host/server/qwen4.mjs` | `QWEN4_GGUF_BUILDS` and `QWEN4_GGUF_TITLES`; the trunk-view regex `trunk40-(UD-IQ4_XS|UD-IQ3_XXS|UD-IQ3_S|...)` so a run config naming the IQ3_S trunk resolves to the right build; the comment listing run-config names now lists all seven |
| `app/host/src/lib/qwen4.ts` | the screens' copy of the build list and the title map; the `orderQwen4Sizes` doc comment |
| `app/host/src/lib/native.ts` | `'UD-IQ3_S'` in the `qwen4?.build` union |
| `app/host/tests/qwen4-family.test.mjs` | the mirror test: `pyBuilds` and `QWEN4_ALL_BUILDS` expectations, the PLE-kind table, and its name, now "the seven Unsloth GGUF quants" |
| `terminal/tools/test_setup_qwen4.py` | the five list expectations, the PLE-kind table, the distinct-trunk-view count 6 -> 7, the `sizes_of(...)[-6:]` slice -> `[-7:]` |
| `terminal/setup.py` | two prose comments over the Qwen4 GGUF lists now name `UD-IQ3_S` |
| `terminal/strata_cli/launch/settings.py` | `_check_qwen4_gguf` docstring: "the same engine, one rule for every quant" |
| `terminal/strata_cli/launch/adopt.py` | comment for the GGUF install path |
| `terminal/strata_cli/launch/modelstate.py` | comment for the GGUF state assessment |

The list is duplicated in four places on purpose (Python catalog, Python fit, server, screens) and
`qwen4-family.test.mjs` is what keeps them from drifting; `test_setup_qwen4.py` pins the Python side.

## Two comments elsewhere still under-list the quants

Not staged, not functional, left for the owner's call:

* `terminal/tools/strata_mcp.py:1005` -- "(UD-Q4_K_XL, UD-IQ4_XS, UD-IQ3_XXS)" in the comment on the GGUF
  build branch of the catalog, and `:1273` -- "UD-IQ4_XS and UD-IQ3_XXS installs name Unsloth's shared PLE
  table".  Both are now incomplete (UD-IQ3_S shares that table too).
* `terminal/tests/terminal/test_qwen4_launch.py:424` -- "The three Unsloth GGUF quants", which was
  already stale at HEAD (it described the three the test exercises, not the six the family offered).
* `app/host/src/lib/native.ts`'s `qwen4?.build` union held only `Compact`/`Balanced`/`Ultra`/`UD-Q4_K_XL`/
  `UD-IQ4_XS`/`UD-IQ3_XXS` before this change: `UD-Q5_K_XL`, `UD-Q6_K_XL` and `UD-Q8_K_XL` were missing at
  HEAD.  Only `UD-IQ3_S` was added, so `tsc --noEmit` exits 0 as it did before.

## The UD-Q2_K_XL experiment, and why it is not in the code

An `UD-Q2_K_XL` row, its screens, its run config `strata-qwen4-35b-a3b-ud-q2_k_xl.json`, its start script
and its pack were tried on this box the same day and removed: it did not fit (22 GiB of RAM against a
2.5 GiB engine floor leaves no room for its expert set alongside the KV).  It was never committed, so the
staged diff contains no removal -- the entry existed only in the working tree for a few hours.  Its JSON,
script and pack were deleted by the owner, so serving it again means re-downloading about 16 GB.  Per the
owner's decision, `GGUF_BUILDS` carries **no note about it**; the history lives here and nowhere in the
source.

## Commit draft

`/tmp/qwen4_ud_quants_msg.txt` on this box, mirrored at `/tmp/opencode/qwen4_ud_quants_commit_msg.txt`
on the workstation.  It describes only the UD-IQ3_S story, and quotes the corrected byte figures.
`turing` has **no git identity** (`user.name` and `user.email` unset), so committing needs that set
first -- and committing has deliberately not happened.

## How to re-check any of this

    # sizes and oids at the pinned revision
    curl -s 'https://huggingface.co/api/models/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ3_S'

    # tensor types and bits-per-weight of a local GGUF
    cd ~/Strata/terminal && .venv/bin/python tools/quantscope.py ~/Strata-data/models/qwen4-35b-a3b/trunk40-UD-IQ3_S.gguf

    # the Python side agrees with the server and the screens
    cd ~/Strata/terminal && PYTHONPATH=. .venv/bin/python tools/test_setup_qwen4.py
    cd ~/Strata/terminal && PYTHONPATH=. .venv/bin/python tools/test_qwen4_offered_builds.py

    # what is staged, and that nothing was committed
    cd ~/Strata && git status --short && git diff --cached --stat && git log --oneline -1
