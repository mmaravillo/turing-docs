# turing-docs

Operational notes for **turing**: a Proxmox LXC running Strata's `q4_lite` shape on an
NVIDIA GTX 1660 SUPER (6 GiB) with 22 GiB of RAM and no GPU passthrough tricks.

Start at `qwen4-35b-a3b/INDEX.md`.

| file | what it is |
|---|---|
| `qwen4-35b-a3b/INDEX.md` | the state of the box in one paragraph, and what the numbers here are and are not |
| `qwen4-35b-a3b/PRODUCTION.md` | the model served on port 9931: config, engine argv, measured memory, hugepages, how to start and stop it, which files must not be deleted |
| `qwen4-35b-a3b/UD-IQ3_S.md` | the quant added to Strata's Qwen4 menu: pinned file sizes and SHA-256s, measured tensor numbers, every file in the tree that changed |
| `qwen4-35b-a3b/CONTEXT-262K.md` | a 262144-token context experiment, the measured cost, and why it was reverted |
| `qwen4-35b-a3b/VISION-TRANSCRIPTION.md` | the picture reader's token cap, 300 -> 1024, and what it fixed |
| `qwen4-35b-a3b/TESTS.md` | test baselines before and after the change, and which failures are pre-existing |

The Strata changes these notes describe are `0ef5f31e7` and `63b9124e7` on branch
`qwen4-ud-quants` of [mmaravillo/Strata](https://github.com/mmaravillo/Strata), a fork of
[Niko1221/Strata](https://github.com/Niko1221/Strata): the first adds the quant, the second pins the
revision its files are fetched from after upstream re-exported them.

**No credentials are stored here.** The api key for port 9931 lives only in the run config on the box;
the notes read it with a command rather than quoting it.  The notes quote a few lines of Strata source
for context, which is fine: the upstream project is public and MIT/Apache-licensed.

Machine notes are as of 2026-12-08. Timestamps in these notes are Asia/Manila (+08:00); the tzdata
abbreviation for it is also "PST", which here is **Philippine** Standard Time, not Pacific.
