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