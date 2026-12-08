# Recipe: `STR-20261204-QW4-ULTRA-STRATA`

- **Date Tested:** `2026-12-04`
- **Engine:** Strata 0.1.74 / 0.1.75.1 (strata-q4-lite, ROCm 7.2.4, gfx1201)
- **Model:** Qwen4-35B-A3B-Ultra.strata (28.1 GB) + PLE-Q8_0.gguf (21.8 GB) + MTP.strata
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **CERTIFIED (93.2/100 · 100% SWE-bench 5/5)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `46.0 / 38.2 / 41.4 tok/s (stock main)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `400.5 / 433.0 tok/s` |
| **`strata_bench standard-v1` Quality** | `10/12` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | 93.2/100 (74/79 tasks, 100% SWE-bench 5/5, 44.6 tok/s avg, 4.93 GB NVMe) |

## Reproducible Launch Recipe

```bash
STRATA_SSD_GBPS=12.8 STRATA_HIP_VMM=0 STRATA_ENGINE_NICE=0 \
strata \
  --model /models/qwen4-35b-a3b/Qwen4-35B-A3B-Ultra.strata \
  --ple-gguf /models/qwen4-35b-a3b/Qwen4-35B-A3B-PLE-Q8_0.gguf \
  --max-ctx 131072 --device 0 --kv int8 \
  --vram-reserve 2560 \
  --mtp /models/qwen4-35b-a3b/Qwen4-35B-A3B-MTP.strata \
  --spec 4
```

## Engineering Notes

Requires `STRATA_HIP_VMM=0` on Linux ROCm 7.2.4 RDNA4. See PR #8376 recipe for +22-30% decode speedup.
