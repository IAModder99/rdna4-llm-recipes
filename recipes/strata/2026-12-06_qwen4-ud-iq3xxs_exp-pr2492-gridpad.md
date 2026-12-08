# Recipe: `STR-20261206-QW4-IQ3XXS-PR2492`

- **Date Tested:** `2026-12-06`
- **Engine:** Strata 0.1.75.2 source build (main 209be8e61 + PR #2492, ROCm 7.2.4, gfx1201)
- **Model:** Qwen4-35B-A3B-UD-IQ3_XXS (trunk40 + PLE shard + MTP IQ4_NL)
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **EXPERIMENTAL WINNER (Strata GGUF +6.8% @ 16K)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `122.0 / 101.9 / 104.3 tok/s (+3.5% / +2.6% / +6.8% vs stock main)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `3,558 / 3,894 tok/s` |
| **`strata_bench standard-v1` Quality** | `10/12 (0 watchdog timeouts)` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | Gate F01+F05: 97.3/100 (14/14 PASS, 100% RULER 18.6K, 125.0 avg / 154.5 peak, 55C max) |

## Reproducible Launch Recipe

```bash
STRATA_GRID_PAD=1 STRATA_SSD_GBPS=12.8 STRATA_ENGINE_NICE=0 STRATA_HIP_WMMA=1 STRATA_SELECT_WMMA=1 STRATA_GDN_CHUNK=1 STRATA_QSA_ROWS=1 STRATA_VERIFY_QDEDUP=1 STRATA_ADAPT_OVERLAP=1 STRATA_GR_FUSED=1 \
strata \
  --pack /models/packs/gguf-UD-IQ3_XXS \
  --native /models/qwen4-gguf/trunk40-UD-IQ3_XXS.gguf \
  --native-dense-gguf /models/qwen4-gguf/trunk40-UD-IQ3_XXS.gguf \
  --ple-gguf /models/qwen4-gguf/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf \
  --expert-profile /models/qwen4-gguf/expert-profile-40x256.bin \
  --expert-cache auto --prefill 4096 --vram-reserve-mib 768 \
  --kv int8 --max-context 131072 --kv-resident 32768 \
  --mtp /models/qwen4-gguf/mtp-rt-iq4nl --spec 4 --spec-min-p 0.5
```

## Engineering Notes

PR #2492 (`STRATA_GRID_PAD=1`) beat main cleanly on both IQ3_XXS and Q4_K_XL. PRs #7343 and #7287 were neutral/regressed on RDNA4.
