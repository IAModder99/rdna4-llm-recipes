# Recipe: `STR-20261201-INKLING2-SQ20`

- **Date Tested:** `2026-12-01`
- **Engine:** Strata 0.1.73 (inkling2_loop, ROCm 7.2.4, gfx1201)
- **Model:** Inkling-2-Mini-SQv2-20.strata (19.4 GB) + Inkling-2-Mini-Vision-v2.strata
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **CERTIFIED (94.2/100 · 100% SWE-bench)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `37.5 tok/s avg (Suite 10/10)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `621 tok/s peak` |
| **`strata_bench standard-v1` Quality** | `12/12` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | 94.2/100 (75/79 tasks, 100% SWE-bench 5/5, 100% LCB, 0.0 GB NVMe) |

## Reproducible Launch Recipe

```bash
STRATA_ENGINE_NICE=0 \
strata \
  --native /models/inkling-2-mini/Inkling-2-Mini-SQv2-20.strata \
  --max-context 131072 \
  --vision /models/inkling-2-mini/Inkling-2-Mini-Vision-v2.strata \
  --vision-reader cpu \
  --vram-experts-gb 7.64 \
  --ram-experts-gb 7.72
```

## Engineering Notes

Uses `--vision-reader cpu` to free VRAM for the larger 19.4 GB SQv2-20 checkpoint.
