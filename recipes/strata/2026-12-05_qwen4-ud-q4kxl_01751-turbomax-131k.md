# Recipe: `STR-20261205-QW4-Q4KXL-TURBOMAX`

- **Date Tested:** `2026-12-05`
- **Engine:** Strata 0.1.75.1 (qwen4exp_q4_lite, ROCm 7.2.4, gfx1201)
- **Model:** Qwen4-35B-A3B-UD-Q4_K_XL (trunk40 + PLE shard + MTP IQ4_NL)
- **Hardware:** AMD Radeon RX 9070 XT 16 GB (`gfx1201`) · Ryzen 7 7800X3D · 96 GB DDR5-6400 · Gen5 NVMe · Linux ROCm 7.2.4
- **Status:** **CERTIFIED (#1 Community 16K Prefill on Strata: 5,838 tok/s)**

## Verified Benchmark Results

| Metric | Result |
|---|---|
| **`strata_bench standard-v1` Decode (Short / 4K / 16K)** | `113.3 / 94.7 / 88.0 tok/s (Agent: 147.1 tok/s)` |
| **`strata_bench standard-v1` Prefill (4K / 16K)** | `5,248 / 5,838 tok/s` |
| **`strata_bench standard-v1` Quality** | `11/12` |
| **Suite 10/10 / Gate (`local-llm-bench`)** | 91.1/100 (73/79 tasks, 80% SWE-bench, 118.2 avg / 150.2 peak, 0.03 GB NVMe) |

## Reproducible Launch Recipe

```bash
STRATA_SSD_GBPS=12.8 STRATA_ENGINE_NICE=0 STRATA_HIP_WMMA=1 STRATA_SELECT_WMMA=1 STRATA_GDN_CHUNK=1 STRATA_QSA_ROWS=1 STRATA_VERIFY_QDEDUP=1 STRATA_ADAPT_OVERLAP=1 STRATA_GR_FUSED=1 \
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

Highest 16K prefill (5,838 tok/s) of all single-GPU reports in Strata COMMUNITY_BENCHMARKS.md.
