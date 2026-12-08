# Recipe: `STR-20261205-QW4-IQ3XXS-TURBOMAX`

- **Date Tested:** `2026-12-05`
- **Engine:** Strata 0.1.75.1 (qwen4exp_q4_lite, ROCm 7.2.4, gfx1201)
- **Model:** Qwen4-35B-A3B-UD-IQ3_XXS (trunk40 + Q4_K_XL PLE shard + MTP IQ4_NL)
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **CERTIFIED STRATA CHAMPION (#1 AMD Single-GPU on Strata Community Benchmarks)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `122.3 / 101.9 / 101.2 tok/s (Agent: 154.9 tok/s)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `3,574 / 3,932 tok/s` |
| **`strata_bench standard-v1` Quality** | `9/12 (Recert 2026-12-07: 11/12, 92.5/100)` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | 94.2/100 (76/79 tasks, 100% SWE-bench 5/5, 127.1 avg / 163.9 peak, 0.02 GB NVMe) |

## Reproducible Launch Recipe

```bash
STRATA_SSD_GBPS=12.8 STRATA_ENGINE_NICE=0 STRATA_HIP_WMMA=1 STRATA_SELECT_WMMA=1 STRATA_GDN_CHUNK=1 STRATA_QSA_ROWS=1 STRATA_VERIFY_QDEDUP=1 STRATA_ADAPT_OVERLAP=1 STRATA_GR_FUSED=1 \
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

Full RDNA4 TurboMax env bundle. Listed in Niko1221/Strata `docs/COMMUNITY_BENCHMARKS.md`. Sampling: temp=0.6, top_p=0.95, top_k=20.
