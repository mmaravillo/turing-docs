# UD-IQ3_S: the quant added to the Qwen4-35B-A3B GGUF menu

Added 2026-12-07 (+08:00).  Offered to the setup menu, the app screens and `strata launch` as
`UD-IQ3_S`; the run config it produces is `qwen4-35b-a3b-ud-iq3_s`.  **Committed** 2026-12-07 as
`0ef5f31e7` on branch `qwen4-ud-quants` (one commit ahead of `209be8e61`, 11 files, 37 insertions,
32 deletions) and pushed to `https://github.com/mmaravillo/Strata`, a fork of `Niko1221/Strata`.  The
fork's `main` and upstream's `main` are untouched.  A second commit followed it the next day,
`63b9124e7`, after upstream re-exported its GGUF files (see "The 2026-12-07 re-export" below).

## Where the numbers came from

Nothing was assumed from the quant's name.  Two sources, both re-run on 2026-12-07:

* **Download sizes and SHA-256s**: the Hugging Face file API at the revision the code already pins --
  `GET https://huggingface.co/api/models/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/<folder>`,
  reading `size` and `lfs.oid` for each `.gguf`.
* **Tensor types and bits-per-weight**: `~/Strata/terminal/tools/quantscope.py` over the GGUF headers
  (local file for the installed shard, and header-only HTTP range reads of `UD-IQ3_XXS`'s shard 1 at
  the same revision for the comparison).  `quantscope`'s own line: file names are recipe labels, the
  header is the ground truth.

| file (all at the pin in force when the row was written, `85a51187`) | bytes | LFS oid (sha256) |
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

Per group, from the same run.  UD-IQ3_S buys 1.34 GB more in the routed experts and gives back
0.26 GB of precision everywhere else small -- total 18.28 GB against 17.20 GB, and the difference
between the two totals is 1.08 GB because the group figures round.

| group | UD-IQ3_S GB / bits/w | UD-IQ3_XXS GB / bits/w | |
|---|---|---|---|
| routed experts | 15.97 / 3.87 | 14.63 / 3.54 | +1.34 GB: IQ3_XXS leans on IQ3_XXS and IQ3_S blocks, IQ3_S on IQ4_XS |
| attention (incl. GDN qkv/gate) | 0.79 / 5.89 | 0.95 / 7.13 | -0.16 GB: XXS keeps Q6_K and Q8_0, IQ3_S drops to Q5_K |
| output head | 0.42 / 6.56 | 0.42 / 6.56 | the same, Q6_K in both |
| token embedding | 0.35 / 5.50 (Q5_K) | 0.29 / 4.50 (IQ4_NL) | +0.06 GB, and the only tensor class where IQ3_S is *more* precise outside the experts |
| hyper-connections | 0.33 / 7.44 | 0.37 / 8.36 | -0.04 GB: XXS is Q8_0 |
| linear attn / SSM | 0.18 / 5.65 | 0.28 / 8.59 | -0.10 GB: XXS is Q8_0 |
| shared experts | 0.11 / 6.53 | 0.14 / 8.42 | -0.03 GB |
| router | 0.09 / 32 | 0.09 / 32 | F32 in both, unquantised |
| n-gram / PLE rows | 0.04 / 16 | 0.04 / 16 | BF16 in both |
| MTP / nextn | 0.00 | 0.00 | Q4_K in both; not served here (drafting off) |

That embedding swap -- `Q5_K` where UD-IQ3_XXS uses `IQ4_NL` -- is why the overall 4.07 falls less than
the routed-expert gap alone would suggest: 92% of the file's bytes are experts, but the embedding is
the part that is always resident and always read.

The first version of the `BUILD_ABOUT` line said "expert tensors 15.2 GB against 13.9 GB"; those
figures were wrong by ~0.75 GB each and were corrected to 15.97 GB against 14.63 GB after
`quantscope` was run.  The hint's 4.07 and 3.83 bits were already right.

### The raw run

Reproduce it on the box with `~/Strata/terminal/.venv/bin/python` (the system `python3` has no
matplotlib, and `quantscope` needs it only if you ask for a plot):

    cd ~/Strata/terminal
    .venv/bin/python tools/quantscope.py ~/Strata-data/models/qwen4-35b-a3b/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf
    .venv/bin/python tools/quantscope.py ~/Strata-data/models/qwen4-35b-a3b/trunk40-UD-IQ3_S.gguf
    REV=85a51187d937d87d799be9a10fa30732ee31432c
    .venv/bin/python tools/quantscope.py \
      "https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/$REV/UD-IQ3_XXS/Qwen4-35B-A3B-UD-IQ3_XXS-00001-of-00002.gguf"

The third reads only headers over HTTP range requests, so it costs nothing.  Output verbatim,
2026-12-07:

```
=== Qwen4-35B-A3B-UD-IQ3_S ===            (shard 1, local)
total 18.28 GB, 35.90 B weights, 4.07 bits/weight overall
group                            weights       GB  bits/w  types (share of bytes)
routed experts                    33.02B    15.97    3.87  IQ4_XS 43%, IQ3_S 29%, Q4_K 18%, IQ3_XXS 10%
attention (incl. GDN qkv/gate)     1.07B     0.79    5.89  Q5_K 66%, Q6_K 28%, BF16 4%, Q4_K 2%
output head                        0.51B     0.42    6.56  Q6_K 100%
token embedding                    0.51B     0.35    5.50  Q5_K 100%
hyper-connections                  0.36B     0.33    7.44  Q8_0 56%, Q6_K 42%, Q4_K 2%
linear attn/SSM                    0.26B     0.18    5.65  Q5_K 96%, Q8_0 2%, F32 2%
shared experts                     0.13B     0.11    6.53  Q6_K 98%, Q4_K 2%, F32 0%
router                             0.02B     0.09   32.00  F32 100%
n-gram/per-layer embeddings        0.02B     0.04   16.00  BF16 100%, F16 0%
MTP / nextn                        0.01B     0.00    4.50  Q4_K 100%
norms                              0.00B     0.00   32.00  F32 100%
-> routed experts are 3.87 bits/weight (Q4 class)

=== trunk40-UD-IQ3_S ===                   (the view the engine loads, 1021 tensors)
total 17.79 GB, 35.04 B weights, 4.06 bits/weight overall
group                            weights       GB  bits/w  types (share of bytes)
routed experts                    32.21B    15.52    3.85  IQ4_XS 44%, IQ3_S 30%, Q4_K 16%, IQ3_XXS 11%
attention (incl. GDN qkv/gate)     1.04B     0.77    5.91  Q5_K 68%, Q6_K 29%, BF16 3%
output head                        0.51B     0.42    6.56  Q6_K 100%
token embedding                    0.51B     0.35    5.50  Q5_K 100%
hyper-connections                  0.34B     0.32    7.55  Q8_0 57%, Q6_K 43%
linear attn/SSM                    0.26B     0.18    5.65  Q5_K 96%, Q8_0 2%, F32 2%
shared experts                     0.13B     0.10    6.58  Q6_K 100%, F32 0%
router                             0.02B     0.08   32.00  F32 100%
n-gram/per-layer embeddings        0.02B     0.04   16.00  BF16 100%, F16 0%
norms                              0.00B     0.00   32.00  F32 100%
-> routed experts are 3.85 bits/weight (Q4 class)

=== Qwen4-35B-A3B-UD-IQ3_XXS ===           (shard 1, header range reads at the pinned revision)
total 17.20 GB, 35.90 B weights, 3.83 bits/weight overall
group                            weights       GB  bits/w  types (share of bytes)
routed experts                    33.02B    14.63    3.54  IQ3_XXS 34%, IQ3_S 32%, IQ4_XS 23%, Q4_K 11%
attention (incl. GDN qkv/gate)     1.07B     0.95    7.13  Q6_K 65%, Q8_0 30%, BF16 3%, Q4_K 2%
output head                        0.51B     0.42    6.56  Q6_K 100%
hyper-connections                  0.36B     0.37    8.36  Q8_0 98%, Q4_K 2%
token embedding                    0.51B     0.29    4.50  IQ4_NL 100%
linear attn/SSM                    0.26B     0.28    8.59  Q8_0 99%, F32 1%
shared experts                     0.13B     0.14    8.42  Q8_0 98%, Q4_K 1%, F32 0%
router                             0.02B     0.09   32.00  F32 100%
n-gram/per-layer embeddings        0.02B     0.04   16.00  BF16 100%, F16 0%
MTP / nextn                        0.01B     0.00    4.50  Q4_K 100%
norms                              0.00B     0.00   32.00  F32 100%
-> routed experts are 3.54 bits/weight (Q3 class)
```

Both quants have the same 33.02 B of routed expert weights and the same 35.90 B overall, so every
difference in the totals is packing, not architecture.

## What the split changed, and why the sizes on disk do not add up to the download

`tools/qwen4_split_gguf.py` turns shard 1 into the trunk view the engine loads, and `tools/iq_pack.py`
turns that into the pack directory the engine streams the small tensors from:

* **trunk40-UD-IQ3_S.gguf -- 17,802,148,992 B.**  1021 tensors against shard 1's 911: it is the same
  weights in Strata's `qwen4exp` layout, so the merged tensors (`attn_qkv_gate`, `ssm_beta_alpha`,
  `hc_*_down_inject`) are split apart, `block_count` becomes 40 (41 minus `nextn_predict_layers`), and
  `attention.compress_ratios` / `recurrent_layers` are cut to 40 so the geometry guard reads the trunk.
  Two things are **dropped**: the in-file MTP block `blk.40.*` and `per_layer_token_embd.weight`, which
  is why the trunk's routed experts measure 32.21 B instead of 33.02 B -- about 0.81 B, one block's
  worth of experts.  Drafting is off here, so neither is loaded.
* **the pack -- 819,743,042 B in total**, from the same file: `dense.bin` is an 809,652,736-byte pool of
  901 tensors aligned to 64 bytes, then `tokenizer/` at 9,847,119 B, then `index.txt`,
  `compat-bf16.json` and `conversions.json`.

Trunk + pack = 18.62 GB against shard 1's 18.28 GB, a 333 MB overshoot, and that is expected: the pack
is a *second copy* of the small tensors that are also still in the trunk (`blk.0.ffn_gate_inp.weight`
and `token_embd.weight` appear in both files -- checked against the trunk's header strings), so the two
on-disk figures overlap rather than partitioning the download, and the pool's 64-byte alignment pads it.
Nothing on disk here equals 18,288,935,008; that number is only the download, and it is the figure the
install checks the fetch against.

## The 2026-12-07 re-export, and the per-build revision pin that followed it

On 2026-12-07 (21:12 UTC for the last commit of the run) Unsloth re-exported every shard 1 in
`unsloth/Qwen4-35B-A3B-GGUF`, under the commit message "Official Qwen4 MTP update"; the repo tip is
now `252c8a4e6592fd0e6e9a603f0230eb55eddcbe5c`.  The UD-IQ3_S shard was overwritten on this box the
next morning and verified before anything was changed in the code:

    sha256sum ~/Strata-data/models/qwen4-35b-a3b/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf
    # f90fbe8b2910dab37fb5302320f68282c760370834011f3b914f07641f02380b   -- the LFS oid the file API reports
    # for that path at 252c8a4e, at the same 18,288,935,008 bytes

**What the re-export actually changed.**  Range reads over HTTP, comparing the file at the old pin with
the file at the new one:

    https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/<rev>/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf

* The GGUF header (`0..11,006,560` bytes) is byte-identical: same 911 tensor names, types, dimensions
  and offsets, so bits-per-weight and every tensor figure in this note are unchanged.
* Differing bytes are confined to one absolute range, `17040640096..17522090080` (486,792,192 bytes),
  which is the tensors named `blk.40.*` -- the in-file MTP block.  15 of 16 probes inside it differ;
  every probe outside it, including into the routed expert tables, compares equal.
* The sidecar drafter file was re-uploaded too; its pin was left where it is, because nothing on this
  box uses it and its new bytes have not been checked here.

So the trunk view this box serves (`trunk40-UD-IQ3_S.gguf`, built 2026-12-07 from the old revision) is
still the right file: `qwen4_split_gguf.py` drops `blk.40`, and the bytes it kept are the same bytes.
Nothing was re-split, re-packed or restarted; the running server never reads shard 1.

**The pin.**  `GGUF_REVISION` stays at `85a51187d937d87d799be9a10fa30732ee31432c`.  Repinning the whole
family would point six downloads at bytes nobody here compared, for an upstream change nobody here has
measured.  Instead the revision is now a property of a build:

    GGUF_BUILD_REVISIONS = {"UD-IQ3_S": "252c8a4e6592fd0e6e9a603f0230eb55eddcbe5c"}

    def gguf_revision(build=None) -> str      # the build's own revision when it has one, else GGUF_REVISION

`setup.py`'s `qwen4_gguf_urls` builds its address from `gguf_revision(build)` rather than from the
family constant, and the two URL tests ask each build for its revision instead of assuming one revision
for the family.  Committed as `63b9124e7` ("qwen4-35b-a3b: pin one build's revision, not the whole
family"), 4 files `+26 / -6`, pushed on top of `0ef5f31e7`.

The `.done` mark beside the shard on this box was rewritten to the new sha, so setup's "already here and
checked" test (`f"sha256 {sha}" in mark_text(p)`) agrees with the new pin.  Note the gap this closes:
setup's integrity check compares size and tensor layout, never the sha of a file already on disk, so a
stale mark would have passed while the pin said something else.

## What the catalog row says

    "UD-IQ3_S": {"title": "UD-IQ3_S (Unsloth GGUF)",
                 "hint": "the middle of the small quants: 4.07 bits a weight (UD-IQ3_XXS: 3.83)",
                 "top1": None, "kl": None, "vram_min_gib": 17.0, "extra_gb": 20.6,
                 "trunk_view": 17_802_148_992, "pack": 819_743_042,
                 "shard1": ("Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf", 18_288_935_008, "f90fbe8b...")}

* `top1` and `kl` are **`null`**: the golden probe has not been run for this quant, and no text in the
  tree may claim one quant is better than another.  They stay `null` until the probe runs.
* `trunk_view` and `pack` are the byte sizes the 2026-12-07 install on this box actually wrote --
  verified byte-for-byte against `~/Strata-data` (`trunk40-UD-IQ3_S.gguf` is 17,802,148,992 and the pack
  folder sums to 819,743,042).
* `extra_gb` = trunk view + pack + about 2 GB of slack (18.62 + ~2.0 = 20.6), the same convention the
  UD-Q5_K_XL / UD-Q6_K_XL / UD-Q8_K_XL rows use.
* `vram_min_gib: 17.0` is the "everything on the card" floor, a hint and never a block (this is an MoE:
  what does not fit streams from RAM/SSD).

## The 11 files in the commit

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

Not in the commit, not functional, left for the owner's call:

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
2.5 GiB engine floor leaves no room for its expert set alongside the KV).  It was never committed to any
branch, so `0ef5f31e7` contains no removal of it -- the entry existed only in the working tree for a few
hours.  Its JSON,
script and pack were deleted by the owner, so serving it again means re-downloading about 16 GB.  Per the
owner's decision, `GGUF_BUILDS` carries **no note about it**; the history lives here and nowhere in the
source.

## The commit

`0ef5f31e7` ("qwen4-35b-a3b: UD-IQ3_S joins GGUF_BUILDS (six -> seven), sized from the pinned revision
rather than the name"), authored Mike Maravillo, 11 files `+37 / -32`.  Its body is 409 words and names
only `UD-IQ3_S`: no other quant, no drafting, no context experiment, no host administration -- those
were in earlier drafts and were removed as out of scope.  The same text was drafted in
`/tmp/qwen4_ud_quants_msg.txt` on this box and
`/tmp/opencode/qwen4_ud_quants_commit_msg.txt` on the workstation.

The push went through the workstation, because `gh` on this box is installed (2.46.0) but not
authenticated: `~/docs`-style relay -- a workstation clone of the fork with `origin` set to the fork and
a temporary remote at `ssh://turing/home/orange/Strata`, fetch, then `git push -u origin
qwen4-ud-quants`.  Since `209be8e61` is already in the fork's history, the transfer was one commit.

## How to re-check any of this

    # sizes and oids: ask the folder at the revision it is pinned to (UD-IQ3_S: 252c8a4e..., the others 85a51187...)
    REV=$(cd ~/Strata/terminal && .venv/bin/python -c "import strata_control.qwen4_family as F; print(F.gguf_revision('UD-IQ3_S'))")
    curl -s "https://huggingface.co/api/models/unsloth/Qwen4-35B-A3B-GGUF/tree/$REV/UD-IQ3_S"

    # tensor types and bits-per-weight of a local GGUF
    cd ~/Strata/terminal && .venv/bin/python tools/quantscope.py ~/Strata-data/models/qwen4-35b-a3b/trunk40-UD-IQ3_S.gguf

    # the Python side agrees with the server and the screens
    cd ~/Strata/terminal && PYTHONPATH=. .venv/bin/python tools/test_setup_qwen4.py
    cd ~/Strata/terminal && PYTHONPATH=. .venv/bin/python tools/test_qwen4_offered_builds.py

    # the commit, and that the branch is one ahead of upstream main
    cd ~/Strata && git log --oneline -1 && git show --stat --oneline HEAD | head -14
    cd ~/Strata && git rev-list --count origin/main..qwen4-ud-quants
