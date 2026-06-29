# serve-yi-1.5-9b — how to serve **Yi-1.5-9B (01.AI)** efficiently (any GPU)

*A GPU-agnostic operations manual for one model. The reference tok/s is from one rig; the **recipe applies to any GPU**
— figure out your VRAM, then follow it.*

- **Architecture:** 01.AI Yi-1.5 dense 9B
- **Fits in VRAM?** YES — Q4 ≈5 GB fits any ≥8 GB card

## Recipe
**Single card, full residency**. 01.AI's Yi dense 9B.

**Serving flags (llama.cpp):**
```
-ngl 99 -fa on --cache-type-k q8_0 --cache-type-v q8_0 --no-mmap --jinja
```

## Reference throughput
~156 tok/s (±5% — benched during a brief 122B-collision window; in-range for the 9B-dense class).

## Failures → fixes
- None notable.

## Verdict
New vendor family (01.AI); fast 9B dense, ~the 9B-class speed.

---
## The one decision: does it FIT in your VRAM?
Estimate size ≈ params × bytes/weight (Q4≈0.5, Q8≈1, FP16≈2 B/param) + KV + ~2–3 GB overhead.
- **Fits** → full GPU residency, **no offload**, single card if it fits on one → *bandwidth-bound, fast.*
- **Doesn't fit** → offload experts to RAM (use `-fit on`), keep the active path on GPU → *RAM-bandwidth-bound, slower.*

## Measure honestly
Use the server's **`/completion` decode timings** (`predicted_per_second`), greedy, cache off, multiple workloads —
NOT short OpenAI wall-time (it understates decode). See `bench_decode.py`.

## Files
- `REPORT.md` — the detailed benchmark (throughput · config · tuning-research+sources · analysis · failures), if present.
- `bench_decode.py` — honest decode-tok/s measurement (`/completion` timings).
- `launcher-entry.json` — a ready-to-paste config (name + serving flags) for whatever model server you run.

*Part of a per-model serving-playbook set.*
