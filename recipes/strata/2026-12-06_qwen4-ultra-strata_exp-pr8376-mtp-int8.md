# Recipe: `STR-20261206-QW4-ULTRA-PR8376`

- **Date Tested:** `2026-12-06`
- **Engine:** Strata 0.1.75.2 source build (main 209be8e61 + PR #8376, ROCm 7.2.4, gfx1201)
- **Model:** Qwen4-35B-A3B-Ultra.strata (28.1 GB) + PLE-Q8_0.gguf (21.8 GB) + MTP.strata
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **EXPERIMENTAL WINNER (+30.6% Decode @ 4K & -152 MiB VRAM)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `56.1 / 49.9 / 49.3 tok/s (+22.0% / +30.6% / +19.1% vs stock main; peaks 62.1-74.4 tok/s)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `392.4 / 424.5 tok/s` |
| **`strata_bench standard-v1` Quality** | `10/12` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | Gate F01+F05: 91.6/100 (14/14 PASS, 100% RULER 18.6K, 53.0 avg / 74.4 peak, 59C max) |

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

PR #8376 quantizes MTP head from fp32 (203 MiB) to int8 (51 MiB), saving 152 MiB VRAM and boosting decode up to +30.6%.
