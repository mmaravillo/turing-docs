# Serving Qwen4-35B-A3B on port 9931 (production)

What runs on this box, where its files are, and how to bring it back up.  State as of 2026-12-07
(+08:00): engine `strata` 0.1.75.1 (the `q4_lite` shape), Strata 0.2.28, up and answering.

## The three files that make the run

    ~/Strata/terminal/strata-qwen4-35b-a3b-ud-iq3_s.json   the run config: exe, args, port, key, vision
    ~/Strata/terminal/run-qwen4-35b-a3b-ud-iq3_s.sh        the start script Strata wrote from it
    ~/Strata/terminal/strata-qwen4-35b-a3b-ud-iq3_s.log    the engine's own log, everything below is quoted from it

The start script is one `exec`:

    cd "/home/orange/Strata/terminal"
    exec "/home/orange/Strata/terminal/.venv/bin/python" "/home/orange/Strata/terminal/serve/server.py" \
         "--engine" "strata" --config ".../strata-qwen4-35b-a3b-ud-iq3_s.json" \
         --api-key "<the api key, verbatim in the script>" --port "9931" --open

These notes deliberately hold **no credentials**: the key is a value in the run script and in the run
config, and reading it is a command, not a quote --

    cd ~/Strata/terminal && python3 -c 'import json; print(json.load(open("strata-qwen4-35b-a3b-ud-iq3_s.json"))["api_key"])'

## Start it, stop it

Start detached, so the process outlives the ssh session that typed it:

    ssh turing
    cd ~/Strata/terminal
    setsid nohup bash run-qwen4-35b-a3b-ud-iq3_s.sh > run-9931-iq3s-restart.log 2>&1 < /dev/null &

Check it came up (the key is read from the config, never pasted):

    cd ~/Strata/terminal
    KEY=$(python3 -c 'import json; print(json.load(open("strata-qwen4-35b-a3b-ud-iq3_s.json"))["api_key"])')
    curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $KEY" http://127.0.0.1:9931/v1/models
    tail -30 ~/Strata/terminal/strata-qwen4-35b-a3b-ud-iq3_s.log

Stop it by killing **the `serve/server.py` process only**:

    pgrep -af '[s]erve/server.py --engine strata'      # bracket pattern, see the trap below

Two traps, both of which have bitten on this box:

1. `pgrep -f "strata-qwen4"` matches the ssh command line that is asking, so it appears to find the
   server when it is already gone, or finds the thing you did not mean.  Use the bracket form
   (`[s]erve/server.py`) or match the config file name.
2. Killing the script's whole process group (`kill -- -PID`) kills the engine too and leaves the GPU
   half-released.  Kill the `server.py` pid: it terminates the engine and the vision reader itself
   (`proc.terminate()` at `serve/server.py:1184` and `:3283`).

## The API

Listens on **127.0.0.1:9931 only** -- `ss -ltnp | grep 9931` shows `127.0.0.1`, and
`serve/server.py:10038` defaults the host to `127.0.0.1` when the run script passes no `--host`.
`--open` in the script does not change the bind: it opens the local page in a browser once the model is
ready (`serve/server.py:9905`).  It requires an api key, which is **not written in these notes**: it is
the `api_key` field of the run config, read with the command above.  The key sits in plaintext in the
config and in the run script, which is acceptable only because the socket is loopback-only -- so the
config, the script and the logs are private files, and forwarding 9931 anywhere would turn that weak
key into a real exposure.

    /v1/models          200, model id qwen4-35b-a3b-ud-iq3_s
    /v1/chat/completions, /v1/completions

## The engine argv, and what each part is doing

    --pack            ~/Strata-data/packs/qwen4-35b-a3b-ud-iq3_s   the small tensors: token embedding Q5_K
                                                                     in mapped host memory, largest blob 1.70 MB
    --native          ~/Strata-data/models/qwen4-35b-a3b/trunk40-UD-IQ3_S.gguf
    --native-dense-gguf   the same trunk view file
    --ple-gguf        ~/Strata-data/models/qwen4-35b-a3b/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf
                                                                     160003584 rows; see the name trap below
    --expert-profile  ~/Strata-data/models/qwen4-35b-a3b/expert-profile-40x256.bin  10240 ranked pairs
    --expert-cache auto   sizes itself against the free VRAM
    --prefill 4096
    --vram-reserve-mib 512
    --kv int8
    --vision
    --spec 2
    --max-context 131072
    --kv-resident 4096

`drafting` is `"off"` in the config: the draft layer is not loaded, so no `--mtp` and no `--spec`
draft target beyond the 2 the engine always keeps.  The picture reader runs as its own process,
`strata-vision`, on the **CPU**, 4 threads, `max_tokens: 1024` (see `VISION-TRANSCRIPTION.md`).

## Memory, measured

From the log of the current run:

    memory guard: limit 22.0 GiB (source: meminfo); available 20.4 GiB
    PCIe probe: 13.1 GB/s host->device -> pcie_frac 0.36
    KV streaming: 4096 of 131072 cells per QSA layer in VRAM, the K/V in 1.29 GiB of pinned RAM
    expert arena: cudaHostRegister PORTABLE ok; hugetlb 2 MB pages
    expert cache auto: 2.79 GiB free, 512 MiB reserved (+0 MiB for the draft head, +256 MiB for
      what is allocated after the cache) -> 1441 slots
    expert cache 1442 slots, 2.03 GiB of VRAM
    pre-filled 1442 of 1442 slots from the profile in 0.2 s (12380 MB/s); slot 0 verified
    R4 hit path ON - resident experts are computed on the GPU
    681 MiB of VRAM free with everything loaded

GPU: GTX 1660 SUPER, compute capability 7.5, 5162 of 6144 MiB used while serving, 681 MiB free.
`nvidia-smi` says 6144 total; the engine prices its cache against what is genuinely left after the
trunk, the vision reader and the 512 MiB reserve, which is why the cache lands at 2.03 GiB and not more.

### Hugepages are not optional

The expert arena needs **7401 2 MiB hugepages (14.46 GiB)**.  If the box has fewer, the engine is
killed while allocating, with this in the log:

    expert arena: MAP_HUGETLB unavailable (needed 7401 2 MiB pages, vm.nr_hugepages=6400)

Set it before starting (from the Proxmox host, or inside the container if it is permitted):

    echo 7401 > /proc/sys/vm/nr_hugepages

**It does not survive a Proxmox host reboot**, and nothing in this container persists it: the user
chose not to add a persistent hugepage setting or a systemd unit, and starts the server by hand.  A
host reboot therefore needs the `echo` before the server will start.

## Files on disk, and which ones are load-bearing

`~/Strata-data/models/qwen4-35b-a3b/` (the pack is 819,743,042 bytes, one file per small tensor):

    trunk40-UD-IQ3_S.gguf                       17,802,148,992   RUNTIME: --native, the trunk view setup wrote
    Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf 11,520,258,240  RUNTIME: the IQ4_NL PLE table (name trap below)
    mmproj-BF16.gguf                               902,822,144   RUNTIME: the picture reader's tower
    expert-profile-40x256.bin                         81,944     RUNTIME: the expert ranking
    Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf  18,288,935,008   NOT runtime: shard 1, the build input only
    trunk40-UD-IQ3_S.gguf.prepared.json                     71   what tools/qwen4_split_gguf.py recorded
    *.done                                        71 bytes each  per-file completion markers

About **18 GB** can be freed by deleting `Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf` and its `.done`:
after `qwen4_split_gguf.py` wrote the trunk view, nothing at serve time reads that shard.  Refetching
it costs the download again, so it is a decision to make deliberately, not during a cleanup.  Nothing
in these notes deletes anything: disk free on `/` is 34 GB and the owner frees space by hand.

### The name trap: `--ple-gguf` points at a file that says Q4_K_XL

The file named `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf` is **not** a Q4_K_XL weight file in use.
It is Unsloth's shared **IQ4_NL** per-layer-token-embedding table, and it is byte-identical across the
UD-Q4_K_XL, UD-IQ3_XXS and UD-IQ3_S folders of the pinned revision (same 11,520,258,240 bytes, same LFS
oid `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`).  Strata keeps one local copy
under the default quant's name so an existing UD-Q4_K_XL install stays complete, which is why UD-IQ3_S
installs downloaded only shard 1.  Delete that file and every GGUF build of this model stops serving.

## The speed figures observed, honestly labelled

From the same log, each line a single request on this box (prefill then decode, drafts = accepted of
offered):

    prompt   28 tokens  prefill  55.3 tok/s   decode  25.0 tok/s   drafts 0 of 0
    prompt  531 tokens  prefill  78.6 tok/s   decode  35.1 tok/s   drafts 8 of 19
    prompt 13128 tokens prefill  63.9 tok/s   decode  18.2 tok/s   drafts 36 of 45
    prompt   24 tokens  prefill  58.8 tok/s   decode  40.8 tok/s   drafts 0 of 0

Decode expert-cache hit rate on the long decodes: 79.6%, 78.9%, 84.1% of lookups; 8.7% to 13.1% of
routed experts went over PCIe.  KV streaming hit 90.75% of block reads on the longest run with this
note in the log: `OVERFLOW (too few resident cells)` -- at `--kv-resident 4096` out of 131072 cells a
very long context spills to the pinned RAM copy, which is the designed behaviour, not an error.
