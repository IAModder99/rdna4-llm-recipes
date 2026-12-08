# Recipe: `STR-20261202-QW38-IQ3XXS-SPEC6`

- **Date Tested:** `2026-12-02`
- **Engine:** Strata 0.1.73 (ROCm 7.2.4, gfx1201)
- **Model:** Qwen3.8-Flash-Next-GSQ-RCO-IQ3_XXS (71 GB GGUF) + MTP (latin draft vocab)
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **CERTIFIED (94.5/100 · 100% SWE-bench · 12/12 std-v1)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `82.4 / 67.9 / 69.5 tok/s` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `1,818 / 3,102 tok/s` |
| **`strata_bench standard-v1` Quality** | `12/12` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | 94.5/100 (76/79 tasks, 100% SWE-bench 5/5, 86.6 tok/s avg, 109.3 peak, 0.45 GB NVMe) |

## Reproducible Launch Recipe

```bash
STRATA_PF_FUSED=1 STRATA_HIP_WMMA=1 STRATA_DFLASH_WMMA=1 STRATA_HIP_FAST_DEC=1 STRATA_SSD_GBPS=12.8 STRATA_ENGINE_NICE=0 \
strata \
  --pack /models/packs/iq3_xxs \
  --native /models/qwen38/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf \
  --ple-gguf /models/qwen38/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_XXS-00002-of-00002.gguf \
  --expert-profile /models/data/expert-profile.bin \
  --expert-cache auto \
  --prefill auto \
  --spec 6 --spec-min-p 0.5 \
  --mtp /models/mtp/rt \
  --mtp-draft-vocab /models/data/draft_vocab_latin.bin \
  --max-context 131072 \
  --kv int8 --vision --prompt-cache-spread \
  --resident-budget-gib 70
```

## Engineering Notes

Optimized RDNA4 WMMA flags + `--spec 6` + `--prompt-cache-spread` + Latin draft vocab.
