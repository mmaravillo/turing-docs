# Qwen4-35B-A3B on turing

Notes for the Qwen4-35B-A3B model as it runs on this box (Proxmox LXC, NVIDIA GTX 1660 SUPER 6 GiB,
22 GiB of RAM, one disk, no GPU passthrough tricks).  Written 2026-12-07 (+08:00, Asia/Manila).

    ~/docs/qwen4-35b-a3b/INDEX.md                 this page
    ~/docs/qwen4-35b-a3b/PRODUCTION.md            the serving setup on port 9931: files, config, how to
                                                  start it, how to stop it, what must not be deleted
    ~/docs/qwen4-35b-a3b/UD-IQ3_S.md              the quant that was added: its pinned files, its measured
                                                  tensor numbers, and every place in the tree that changed
    ~/docs/qwen4-35b-a3b/CONTEXT-262K.md          the 262144-token context experiment and why it was reverted
    ~/docs/qwen4-35b-a3b/VISION-TRANSCRIPTION.md  the picture-reader token cap 300 -> 1024
    ~/docs/qwen4-35b-a3b/TESTS.md                 what the suites looked like before and after the change
    ~/docs/qwen4-35b-a3b/UD-IQ3_S.patch           the staged change as a patch, taken 2026-12-07 22:27 +0800
                                                  against HEAD 209be8e61: insurance against losing the index,
                                                  not a source of truth.  Verified to apply cleanly onto a
                                                  clean HEAD and to reproduce all 11 staged files exactly.
                                                  Delete it once the commit lands.

## The state in one paragraph

The model that runs here is **Unsloth's UD-IQ3_S GGUF** of Qwen4-35B-A3B, in Strata's `q4_lite` shape,
served on **port 9931** behind an api key (the value lives in the run config, not in these notes),
context **131072** (128K), K/V **int8** with 4096 cells
per QSA layer resident in VRAM, drafting **off**, and the CPU picture reader capped at 1024 tokens.
Engine 0.1.75.1, Strata 0.2.28.  The code that offers this quant to the setup menu and the app screens
is **staged but not committed**: branch `qwen4-ud-quants` in `~/Strata`, 11 files, 37 insertions and
32 deletions, sitting on `209be8e61`.

## What the numbers here are, and what they are not

Every figure in these notes was read off a file, a config, a log or a command run on this box: the
download sizes and SHA-256s come from the Hugging Face file API at the revision the code pins
(`GGUF_REVISION 85a51187d937d87d799be9a10fa30732ee31432c`), the tensor numbers come from
`terminal/tools/quantscope.py` over the GGUF headers, and the memory and speed figures come from
`~/Strata/terminal/strata-qwen4-35b-a3b-ud-iq3_s.log`.

Nothing here compares the quality of one quant with another.  The golden probe has not been run for
UD-IQ3_S, so `top1` and `kl` are `null` in `qwen4_family.GGUF_QUANTS` and must stay that way until the
probe runs; only bits-per-weight and byte sizes are stated.  The speed figures are single observations
on a 6 GiB card that also carries a CPU vision tower, not a benchmark protocol
(`~/Strata/docs/BENCHMARK_PROTOCOL.md` is the real protocol).
