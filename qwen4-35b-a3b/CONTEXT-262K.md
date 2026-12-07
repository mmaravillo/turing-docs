# The 262144-token context experiment, reverted

Tested 2026-12-07 (+08:00) on the same UD-IQ3_S install, then reverted: **production stays at
`--max-context 131072`**.  Everything below is quoted from
`~/Strata/terminal/strata-qwen4-35b-a3b-ud-iq3_s.log`.

## What the wider window costs on a 6 GiB card

The engine sizes the expert cache from whatever VRAM is left after the trunk, the vision reader and the
reserve.  Doubling the context makes it reserve more VRAM *before* that sizing happens, so the cache gets
smaller:

| run | free VRAM when the cache was sized | slots | hit rate on the long decode | routed experts over PCIe |
|---|---|---|---|---|
| 131072 | 2.79 GiB | **1441** | **84.8%** (30078 / 35466) | **8.4%** |
| 262144 | 2.59 GiB | **1304** | **80.9%** (25044 / 30973) | **11.2%** |

About 200 MiB of the cache went to the larger context bookkeeping, 137 slots were lost, the hit rate
fell by ~4 points and the PCIe share of routed experts rose by ~2.8 points.  Prefill did not change
measurably between the two runs.

## Why the decode side was never settled

The point of the wider window is decode throughput at long context, and that measurement was **not
confirmed**: the paired A/B run (`run-9931-pair262.log`) died while loading the experts -- the owner
cancelled it and the box reverted (`KeyboardInterrupt` in `serve/server.py:9969`, after
`loading the experts into RAM (about 18 GB)`).  The decode figures seen in the earlier unpaired run
(roughly 44-48 tok/s at 262K against 31-36 tok/s at 128K) are single observations from a run that was
not paired against a control, and are recorded here so nobody reads them as a measured win.

## One accident worth remembering

The A/B script that drove the experiment fell through to its own 262K restart after being signalled, so
line 26 of the run config was left at `262144` while the log still said 128K -- a config that disagreed
with the intent.  It was fixed with

    sed -i '26s/"262144"/"131072"/' ~/Strata/terminal/strata-qwen4-35b-a3b-ud-iq3_s.json

and the server was relaunched with `setsid` (see `PRODUCTION.md`).  After any interrupted experiment,
check the run config's `args` array against what was intended, not just the log.
