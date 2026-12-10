# basalt-configs

Configuration files for local [Basalt](https://basalt.jgulfo.com) inference engine setups,
with measured performance on the hardware they target.

## qwen4-35b-12gb.config.json

Qwen4-35B-A3B (NVFP4 pack) on an **RTX 5070 Ti Laptop GPU — 12 GB VRAM**, 47 GiB system RAM.

```sh
bin\basalt.exe serve --config qwen4-35b-12gb.config.json
```

Edit the `model` path to your pack location (`D:/models/qwe4-35b/Qwen4-35B-A3B-NVFP4.basalt` here).
Requires Basalt v0.7.2 Windows x64 with the CUDA 13 runtime DLLs (`cublas64_13.dll`,
`cublasLt64_13.dll`, `cudart64_13.dll`) beside `basalt.exe`.

### Key settings and why

| Setting | Value | Reason |
|---|---|---|
| `kv` | `int8` | the measured/recommended KV format for this model; ~12 KiB/token |
| `max-context` | `409600` | top of the good-performance range; KV is elastic so the ceiling costs nothing until used |
| `resident-experts` | `true` | the ~9 GiB of experts that don't fit in 12 GB stay page-locked in RAM, computed by the CPU pool on misses — no SSD reads, no PCIe streaming |
| `ple-io` | `direct` | the IQ4_NL n-gram table is most of the 34 GB pack; locking it in RAM would starve the expert tier. NVMe random reads are fine |
| `vram-reserve-mib` | `256` | the engine's Windows floor; nothing else uses the card |
| single slot | (no `max-running`) | concurrency is negative-sum on single-card experts-in-RAM setups (upstream default since v0.7.2; community-confirmed) |

### Measured performance (Basalt v0.7.2, DFlash 2 drafter, spec 8)

| Workload | tok/s |
|---|---:|
| Decode, short context (prose) | ~150–162 |
| Decode, code + thinking | ~208–227 |
| Decode, structured output (bench) | ~448 |
| Decode, 135K-token context | ~143 |
| Decode, 369K-token context | ~123 |
| Prefill, 32K–131K prompts | ~10–11K |

VRAM layout: ~7.75 GiB expert cache, ~2.3 GiB dense weights, ~0.5 GiB head, elastic KV,
256 MiB reserve. ~9.1 GiB of experts page-locked in system RAM.

Full measurement notes: see the Basalt tree's `basalt-qwen4-35b.md`.

## qwen4-35b-8gb.config.json

Same model for an **8 GB VRAM** card (e.g. RTX 4060 Ti 8 GB / 3070 class). Identical to the
12 GB config except `max-context: 262144`: the expert cache is left on `auto` so the engine
sizes it from whatever VRAM the card actually has free (~2,400 slots on 8 GB, vs ~4,700 on
12 GB), and the lower context ceiling keeps the KV-vs-cache balance healthy.

```sh
bin\basalt.exe serve --config qwen4-35b-8gb.config.json
```

### Measured performance

Numbers measured on a 12 GB card with the expert cache forced to the 8 GB size
(`--expert-cache 2400`); a real 8 GB card should land within a few percent.

| Workload | 12 GB | 8 GB | drop |
|---|---:|---:|---:|
| Decode — conversation | 179 tok/s | ~110–145 | ~25–35% |
| Decode — structured output | 448 tok/s | ~210 | ~53% |
| Decode — prose | 157 tok/s | ~90 | ~43% |
| Decode — 200K-token context | 136 tok/s | ~118 | ~13% |
| Prefill (16K, warm) | ~11.2K tok/s | ~11.0K | ~2% |

Notes:

- Prefill is unaffected: prompt reads stream experts through in chunks and are not bound by
  the resident cache size.
- Decode loses proportionally to the expert-cache share: 8 GB holds ~23% of the experts vs
  ~46% on 12 GB, so more reads fall to the CPU pool. Structured output suffers most — it
  leans hardest on the drafter keeping whole verify windows resident.
- Deep context is nearly a wash: past ~200K tokens both cards are dominated by KV and
  CPU-pool expert compute, so the extra 2 GB of cache matters less.
- Do not push `max-context` to 400K on 8 GB: the smaller cache gets squeezed by the elastic
  KV much sooner. 262,144 is the sweet spot.