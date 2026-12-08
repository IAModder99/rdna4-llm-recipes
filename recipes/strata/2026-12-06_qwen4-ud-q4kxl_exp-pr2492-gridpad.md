# Recipe: `STR-20261206-QW4-Q4KXL-PR2492`

- **Date Tested:** `2026-12-06`
- **Engine:** Strata 0.1.75.2 source build (main 209be8e61 + PR #2492, ROCm 7.2.4, gfx1201)
- **Model:** Qwen4-35B-A3B-UD-Q4_K_XL (trunk40 + PLE shard + MTP IQ4_NL)
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **EXPERIMENTAL WINNER (Strata Q4_K_XL +7.0% @ 4K)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `117.2 / 104.1 / 97.6 tok/s (+4.4% / +7.0% / +0.6% vs stock main)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `5,303 / 5,648 tok/s (+1.7% @ 4K)` |
| **`strata_bench standard-v1` Quality** | `10/12` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | Gate F01+F05: 92.7/100 (14/14 PASS, 100% RULER 18.6K, 115.5 avg / 129.0 peak, 57C max) |

## Reproducible Launch Recipe

```bash
STRATA_GRID_PAD=1 STRATA_SSD_GBPS=12.8 STRATA_ENGINE_NICE=0 STRATA_HIP_WMMA=1 STRATA_SELECT_WMMA=1 STRATA_GDN_CHUNK=1 STRATA_QSA_ROWS=1 STRATA_VERIFY_QDEDUP=1 STRATA_ADAPT_OVERLAP=1 STRATA_GR_FUSED=1 \
strata \
  --pack /models/packs/gguf-UD-Q4_K_XL \
  --native /models/qwen4-gguf/trunk40-UD-Q4_K_XL.gguf \
  --native-dense-gguf /models/qwen4-gguf/trunk40-UD-Q4_K_XL.gguf \
  --ple-gguf /models/qwen4-gguf/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf \
  --expert-profile /models/qwen4-gguf/expert-profile-40x256.bin \
  --expert-cache auto --prefill 4096 --vram-reserve-mib 768 \
  --kv int8 --max-context 131072 --kv-resident 32768 \
  --mtp /models/qwen4-gguf/mtp-rt-iq4nl --spec 4 --spec-min-p 0.5
```

## Engineering Notes

Combines cleanly with PR #8376 on Strata main (zero merge conflicts).
