# Picture-reader token cap: 300 -> 1024

Changed 2026-12-07 (+08:00) in the run config, in the `vision` block:

    "vision": { "exe": ".../0.1.75.1-linux-x86_64-cuda-cuda13/strata-vision",
                "mmproj": "/home/orange/Strata-data/models/qwen4-35b-a3b/mmproj-BF16.gguf",
                "model":  "/home/orange/Strata-data/models/qwen4-35b-a3b/trunk40-UD-IQ3_S.gguf",
                "gpu": false, "max_tokens": 1024, "threads": 4 }

The picture reader is a separate process (`strata-vision`), its own tower
(`qwen3vl_merger`, 27 layers, width 1152), running on the **CPU** with 4 threads, loaded in about
1 s per engine start.  `max_tokens` is the cap on what the reader may emit before the text model
sees the result, not on the conversation.

## Why it moved

At 300 tokens, a screenshot of a table came back as a truncated CSV: the transcription stopped in the
middle of the rows.  That looked like a model failure but was the reader's own budget.  With the cap at
1024 the same image transcribes the whole table.

The check was one image, `/tmp/table.png` (35 KB, still on the box):

* at 300: the CSV was short, and exactly one row of the table differed from the full transcription
  (the sixth).  The row's contents are not reproduced here: the notes keep the shape of the result,
  not the user's data.
* at 1024: 23 rows, and the row values are arithmetically self-consistent (the totals add up), which is
  what made the 1024 output trustworthy enough to keep.

No benchmark protocol was involved; this is a transcription-fidelity observation on one image, not a
quality measurement.

## What is not on the box

`strata-qwen4-35b-a3b-ud-iq3_s.json.bak-vision300`, the backup of the old `max_tokens: 300`, was
**deleted by the owner**.  `ls ~/Strata/terminal/*.bak*` now finds nothing, so the previous value
exists only in this note.  To go back:

    cd ~/Strata/terminal
    python3 - <<'EOF'
    import json; p = "strata-qwen4-35b-a3b-ud-iq3_s.json"; c = json.load(open(p))
    c["vision"]["max_tokens"] = 300; json.dump(c, open(p, "w"), indent=1)
    EOF

then restart the server (`PRODUCTION.md`).
