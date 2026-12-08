# RDNA4 LLM Recipes & Verified Benchmarks — RX 9070 XT 16 GB (`gfx1201`)

Open-access archive of **30 date-stamped, reproducible recipes** (**19 Radiance `2.6.0`** YAML configs + **11 Strata** launch profiles) and their verified benchmark results on a single **AMD Radeon RX 9070 XT 16 GB (`gfx1201`)**, curated by **[IAModder99](https://iamodder99.pages.dev/)**.

- **Web Portal (ES/EN):** https://iamodder99.pages.dev/
- **Video Proof (Unedited Terminal Clips):** https://www.youtube.com/@IAModder99
- **X / Twitter:** https://x.com/IAModder99
- **License:** MIT (recipes & configs) · CC BY 4.0 (benchmark datasets — please attribute `IAModder99`)

---

## Test Rig Specification

| Component | Hardware |
|---|---|
| **GPU** | AMD Radeon RX 9070 XT OC 16 GB GDDR6 (**RDNA 4 / `gfx1201`**, 64 CUs, `640 GB/s`, 360 W cap, `-25 mV`) |
| **CPU** | AMD Ryzen 7 7800X3D (8C/16T, 96 MB 3D V-Cache, AVX-512) |
| **RAM** | 96 GB (2×48 GB) DDR5-6400 CL32 (~91.1 GiB usable, `ttm.pages_limit=45.57 GiB`) |
| **Motherboard** | ASRock X870 Pro RS (PCIe Gen5 x16 GPU + Gen5 x4 NVMe) |
| **Storage** | Samsung SSD 9100 PRO 2 TB NVMe Gen5 x4 (~14.0 GB/s `O_DIRECT`) |
| **OS / ROCm** | Ubuntu 26.04.1 LTS (kernel `7.0.0-44-generic`, `cwsr_enable=1`, IOMMU passthrough) · ROCm 7.2.4 (Strata) & Radiance `2.6.0` AQL (`libr4d@0.5.0`) |

### Silicon Floor (`rad-kbench` on `libr4d@0.5.0`, `gfx1201`)
- **Boost Clock:** `3,173–3,220 MHz` · **AQL Launch Floor:** `2.13 µs` batched (`4.82 µs` solo)
- **GDDR6 Cold Read (`256 MiB`):** **`612 GB/s`** (**95.6 %** of `640 GB/s` spec) · **Infinity Cache (`64 MiB` warm):** **`1,770 GB/s`**
- **`r4d_selftest`:** **531/531 rows PASS (0 failures)** natively on Linux kernel `7.0`.

---

## Highlights (Top Recipes by Category)

| Category | Winner Recipe | Date | Decode | Prefill | Quality / Suite |
|---|---|---|---:|---:|---|
| **Fastest Code Edit / Rewrite (Experimental)** | [`armC2-256k-patched-hybrid15`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_exp-armC2-256k-patched-hybrid15.yaml) | `2026-12-07` | **`592.0 tok/s`** *(45K edit)* / **`299.1`** F01 avg | `10,451 tok/s` | `10/12` std-v1 · `8/8` RULER · **22.7×** warm TTFT |
| **Fastest General Decode @ 4K/16K (Experimental)** | [`armC1-256k-patched-spec3`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_exp-armC1-256k-patched-spec3.yaml) | `2026-12-07` | **`234.4 / 235.3 tok/s`** *(4K/16K)* · **`284.1`** F01 | `10,465 tok/s` | `10/12` std-v1 · `8/8` RULER · **22.9×** warm TTFT |
| **Production Daily Driver (Stock Radiance 2.6.0)** | [`prod-256k-prefix-cache`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_prod-256k-prefix-cache.yaml) | `2026-12-07` | **`226.2 / 226.6 tok/s`** *(4K/16K)* · `277.2` F01 | `10,445 tok/s` | `256K` ctx · Vision in RAM · **0.20 s** warm 45K TTFT |
| **Best Speed + Coding Balance (10/10 Certified)** | [`C1-champion-131k-i6r-pin70`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_C1-champion-131k-i6r-pin70.yaml) | `2026-12-06` | **`245.3 tok/s`** avg *(peak `349.0`)* · `229.1 @16K` | **`10,579 tok/s`** | **`93.9/100`** (`76/79`, **`95.3%`** F02–F10, **5m 14s**) |
| **Best Pure Coding Score (Strata)** | [`inkling2-mini-sq15`](recipes/strata/2026-12-01_inkling2-mini-sq15_0173-131k-vram.md) | `2026-12-01` | `77.6 tok/s` avg | `408 tok/s` | **`95.2/100`** (`76/79`, **100% SWE**, `12/12` std-v1) |
| **Best Strata Qwen4 (GGUF TurboMax + PR #2492)** | [`qwen4-ud-iq3xxs_exp-pr2492`](recipes/strata/2026-12-06_qwen4-ud-iq3xxs_exp-pr2492-gridpad.md) | `2026-12-06` | `122.0 / 101.9 / 104.3 tok/s` *(+6.8% @16K)* | `3,558 / 3,894 tok/s` | `97.3/100` Gate F01+F05 · `10/12` std-v1 *(stock `0.1.75.1`: `94.2/100`, `100%` SWE)* |

---

## 1. Radiance `2.6.0` Tested Recipes (`19` configs)

All YAML files under [`recipes/radiance/`](recipes/radiance/) are ready to run with `radiance --config <recipe.yaml>` (adjust `/models/rad/...` and `/var/cache/radiance/...` mount paths to your environment).

| Date | Recipe File | `std-v1` Short / 4K / 16K Dec | `std-v1` 4K / 16K PP | `std-v1` Qual | `F01` Inference | Status |
|---|---|---:|---:|---:|---|---|
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_A0-baseline-i8.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_A0-baseline-i8.yaml) | `209.7 / 224.3 / 207.8 tok/s` | `10,757 / 10,099 tok/s` | `10/12 (4/4 tool_call, 3/4 instruction, 3/4 retrieval)` | 236.2 / 296.9 tok/s (CV 11.3%) | Baseline (A/B Control) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_A1-cputail-i8.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_A1-cputail-i8.yaml) | `205.9 / 225.6 / 208.9 tok/s` | `10,751 / 10,113 tok/s` | `10/12` | 247.3 / 292.7 tok/s (CV 11.9%) | Tested (A/B Env Sweep) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_A2-moelive-i8.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_A2-moelive-i8.yaml) | `206.0 / 225.4 / 208.9 tok/s` | `10,738 / 10,102 tok/s` | `10/12` | 247.9 / 305.9 tok/s (CV 18.1%) | Tested (A/B Env Sweep) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_A3-cputail-moelive-i8.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_A3-cputail-moelive-i8.yaml) | `206.0 / 225.4 / 208.9 tok/s` | `10,731 / 10,082 tok/s` | `10/12` | 238.0 / 306.5 tok/s (CV 5.2%, F01 score 93.7%) | Tested (Lowest Jitter on i8) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_B1-kv-i6r.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_B1-kv-i6r.yaml) | `211.7 / 226.1 / 228.7 tok/s` | `10,518 / 9,856 tok/s` | `10/12 (zero quality loss vs i8)` | 242.9 / 300.9 tok/s (CV 15.3%) | Pareto Winner (KV Cache Sweep) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_B2-kv-i4r.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_B2-kv-i4r.yaml) | `223.9 / 233.0 / 217.9 tok/s` | `10,795 / 10,248 tok/s` | `9/12 (lost 1 retrieval check vs i8/i6r)` | 223.3 / 298.7 tok/s (CV 15.7%) | Tested (Fastest Short/4K, -1 Retrieval Quality) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_B3-spec-auto-adaptive.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_B3-spec-auto-adaptive.yaml) | `200.9 / 221.9 / 209.5 tok/s` | `10,696 / 10,122 tok/s` | `10/12` | 246.6 / 346.0 tok/s (CV 2.3%, F01 score 97.3%) | Tested (Ultra-Low Jitter & Peak Burst) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_B4-expert-pin70-i8.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_B4-expert-pin70-i8.yaml) | `206.5 / 226.6 / 209.9 tok/s` | `10,784 / 10,136 tok/s` | `10/12` | 251.4 / 323.8 tok/s (CV 15.1%) | Tested (Highest F01 Average on Stock 2.6.0) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_B5-kv-resident-32k-regression.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_B5-kv-resident-32k-regression.yaml) | `159.5 / 145.0 / 130.5 tok/s (REGRESSION)` | `9,262 / 8,803 tok/s` | `10/12` | 175.8 / 242.1 tok/s (CV 1.7%) | REJECTED (Negative A/B Control -25% to -37%) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_C1-champion-131k-i6r-pin70.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_C1-champion-131k-i6r-pin70.yaml) | `211.9 / 227.1 / 229.1 tok/s` | `10,579 / 9,897 tok/s` | `10/12 (4/4 tool_call, 3/4 instruction, 3/4 retrieval)` | 245.3 tok/s avg / 349.0 tok/s peak (Gate CV 4.8%) | CERTIFIED CHAMPION (10/10 Suite · 79 tasks) |
| `2026-12-06` | [`2026-12-06_qwen4-iq3r-v4_C2-adaptive-peak-131k-i6r-pin70.yaml`](recipes/radiance/2026-12-06_qwen4-iq3r-v4_C2-adaptive-peak-131k-i6r-pin70.yaml) | `211.8 / 218.7 / 201.1 tok/s` | `10,632 / 9,914 tok/s` | `10/12` | 240.6 / 303.9 tok/s (CV 8.9%) | Tested (Highest Single-Stream Peak on Stock 2.6.0: 419.1 tok/s) |
| `2026-12-07` | [`2026-12-07_qwen4-iq3r-v4_prod-131k-vision-ram.yaml`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_prod-131k-vision-ram.yaml) | `211.1 / 226.2 / 225.5 tok/s` | `10,579 / 9,897 tok/s` | `10/12` | 250.0 tok/s avg (Vision query: 251.7 tok/s) | CERTIFIED (131K + Vision in RAM + 96K Recall) |
| `2026-12-07` | [`2026-12-07_qwen4-iq3r-v4_prod-256k-prefix-cache.yaml`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_prod-256k-prefix-cache.yaml) | `211.4 / 226.2 / 226.6 tok/s` | `10,445 / 9,771 tok/s` | `10/12` | 277.2 tok/s avg (CV 8.6%) | PRODUCTION DAILY DRIVER (256K + 12 GiB Prefix Cache + Vision RAM) |
| `2026-12-07` | [`2026-12-07_inkling2-mini-iq4r-v4_100pct-vram-vision-ram.yaml`](recipes/radiance/2026-12-07_inkling2-mini-iq4r-v4_100pct-vram-vision-ram.yaml) | `146.7 / 115.5 / 107.2 tok/s` | `6,932 / 6,701 tok/s (17x faster than Strata SQ-15!)` | `12/12 PERFECT` | 161.2 / 279.9 tok/s (Vision query: 233.3 tok/s) | CERTIFIED (10/10 Suite · 100% SWE-bench 5/5 · 12/12 std-v1) |
| `2026-12-07` | [`2026-12-07_qwen4-iq4r-v4_4bit-pin60-vision-ram.yaml`](recipes/radiance/2026-12-07_qwen4-iq4r-v4_4bit-pin60-vision-ram.yaml) | `197.7 / 195.7 / 187.6 tok/s` | `10,436 / 9,714 tok/s` | `10/12` | 224.0 / 305.0 tok/s (Vision query: 194.7 tok/s) | CERTIFIED (10/10 Suite · 4-bit Qwen4 on 16 GB VRAM) |
| `2026-12-07` | [`2026-12-07_qwen4-iq3r-v4_exp-armA-256k-stock-nocache.yaml`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_exp-armA-256k-stock-nocache.yaml) | `211.5 / 211.4 / 210.7 tok/s` | `9,986 / 9,720 tok/s` | `11/12 (4/4 retrieval, 4/4 tool_call, 3/4 instruction)` | 277.4 tok/s avg (CV 8.6%) | Experimental Control Arm A (256K, no prefix cache) |
| `2026-12-07` | [`2026-12-07_qwen4-iq3r-v4_exp-armB-256k-stock-prefixcache.yaml`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_exp-armB-256k-stock-prefixcache.yaml) | `211.4 / 226.2 / 226.6 tok/s` | `10,445 / 9,771 tok/s` | `10/12` | 277.2 tok/s avg (CV 8.6%) | Experimental Arm B (Stock 2.6.0 + 12 GiB Prefix Cache + Draft Window Ckpt) |
| `2026-12-07` | [`2026-12-07_qwen4-iq3r-v4_exp-armC1-256k-patched-spec3.yaml`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_exp-armC1-256k-patched-spec3.yaml) | `219.6 / 234.4 / 235.3 tok/s (+3.9% / +3.6% / +3.8% vs stock Arm B)` | `10,465 / 9,793 tok/s` | `10/12` | 284.1 tok/s avg (CV 8.1%) | EXPERIMENTAL WINNER (Fastest General Decode @ 4K/16K: 234.4 / 235.3 tok/s) |
| `2026-12-07` | [`2026-12-07_qwen4-iq3r-v4_exp-armC2-256k-patched-hybrid15.yaml`](recipes/radiance/2026-12-07_qwen4-iq3r-v4_exp-armC2-256k-patched-hybrid15.yaml) | `216.2 / 222.7 / 202.6 tok/s` | `10,451 / 9,800 tok/s` | `10/12` | 299.1 tok/s avg (CV 15.5%) | EXPERIMENTAL SPEED RECORD (592.0 tok/s Code Edit · 299.1 tok/s F01 Avg!) |

### Multi-Turn 45K Prefix Cache & Patched Build A/B (`2026-12-07`)
Tested on `qwen4-35b-a3b-iq3r-v4-df2.rad` at `256K` context (`kv=i6r`, `pin-top=0.70`, Vision in RAM). Full CSV: [`benchmarks/radiance_spizzerp_ab_2026-12-07.csv`](benchmarks/radiance_spizzerp_ab_2026-12-07.csv).

| Arm | Build / Feature | 45K Cold TTFT | 45K Warm TTFT | TTFT Speedup | 45K Warm Edit Decode | 40K Cold Rewrite Decode | F01 Avg |
|---|---|---:|---:|---:|---:|---:|---:|
| **Arm A** | Stock `2.6.0` (no prefix cache) | `4.69 s` | `4.69 s` | `1.00×` | `321.1 tok/s` | `323.3 tok/s` | `277.4 tok/s` |
| **Arm B** | Stock `2.6.0` + `prefix-cache-mib: 12288` | `4.71 s` | **`0.205 s`** | **`22.99×`** | `326.1 tok/s` | `323.9 tok/s` | `277.2 tok/s` |
| **Arm C1** | Patched `2.6.0` (PR `#889/#890/#891` + Spizzerp `0004–0006`, `spec=3`) | `5.39 s` | `0.235 s` | `22.92×` | `325.1 tok/s` | `324.2 tok/s` | `284.1 tok/s` |
| **Arm C2** | Patched `2.6.0` + **`draft-hybrid: on` (`agree=1`, `window=15`)** | `5.40 s` | `0.238 s` | `22.72×` | **`592.0 tok/s`** | **`587.7 tok/s`** | **`299.1 tok/s`** |

---

## 2. Strata Tested Recipes (`11` profiles)

All launch recipes under [`recipes/strata/`](recipes/strata/) include exact environment variables, CLI flags, and verified benchmarks.

| Date | Recipe File | `std-v1` Short / 4K / 16K Dec | `std-v1` 4K / 16K PP | `std-v1` Qual | Suite 10/10 or Gate Result |
|---|---|---:|---:|---:|---|
| `2026-12-01` | [`2026-12-01_inkling2-mini-sq15_0173-131k-vram.md`](recipes/strata/2026-12-01_inkling2-mini-sq15_0173-131k-vram.md) | `65.4 / 63.3 / 56.9 tok/s` | `408 / 403 tok/s` | `12/12` | 95.2/100 (76/79 tasks, 100% SWE-bench 5/5, 77.6 tok/s avg, 0.0 GB NVMe) |
| `2026-12-01` | [`2026-12-01_inkling2-mini-sq20_0173-131k-vision-cpu.md`](recipes/strata/2026-12-01_inkling2-mini-sq20_0173-131k-vision-cpu.md) | `37.5 tok/s avg (Suite 10/10)` | `621 tok/s peak` | `12/12` | 94.2/100 (75/79 tasks, 100% SWE-bench 5/5, 100% LCB, 0.0 GB NVMe) |
| `2026-12-01` | [`2026-12-01_qwen38-flash-next-iq4xs_0173-131k.md`](recipes/strata/2026-12-01_qwen38-flash-next-iq4xs_0173-131k.md) | `67.9 tok/s avg (Suite 10/10)` | `3,018 tok/s peak` | `12/12` | 94.0/100 (75/79 tasks, 80% SWE-bench, 100% LCB, 12.09 GB NVMe) |
| `2026-12-02` | [`2026-12-02_qwen38-flash-next-iq3xxs_0173-spec6-opt.md`](recipes/strata/2026-12-02_qwen38-flash-next-iq3xxs_0173-spec6-opt.md) | `82.4 / 67.9 / 69.5 tok/s` | `1,818 / 3,102 tok/s` | `12/12` | 94.5/100 (76/79 tasks, 100% SWE-bench 5/5, 86.6 tok/s avg, 109.3 peak, 0.45 GB NVMe) |
| `2026-12-02` | [`2026-12-02_hy4-flash-sq64_0167-220b-moe.md`](recipes/strata/2026-12-02_hy4-flash-sq64_0167-220b-moe.md) | `31.6 tok/s avg (Suite 10/10)` | `162 tok/s peak` | `12/12` | 92.5/100 (75/79 tasks, 100% EvalPlus/Polyglot/BigCode/Terminal, 27.77 GB NVMe) |
| `2026-12-04` | [`2026-12-04_qwen4-ultra-strata_0174-131k-mtp.md`](recipes/strata/2026-12-04_qwen4-ultra-strata_0174-131k-mtp.md) | `46.0 / 38.2 / 41.4 tok/s (stock main)` | `400.5 / 433.0 tok/s` | `10/12` | 93.2/100 (74/79 tasks, 100% SWE-bench 5/5, 44.6 tok/s avg, 4.93 GB NVMe) |
| `2026-12-05` | [`2026-12-05_qwen4-ud-iq3xxs_01751-turbomax-131k.md`](recipes/strata/2026-12-05_qwen4-ud-iq3xxs_01751-turbomax-131k.md) | `122.3 / 101.9 / 101.2 tok/s (Agent: 154.9 tok/s)` | `3,574 / 3,932 tok/s` | `9/12 (Recert 2026-12-07: 11/12, 92.5/100)` | 94.2/100 (76/79 tasks, 100% SWE-bench 5/5, 127.1 avg / 163.9 peak, 0.02 GB NVMe) |
| `2026-12-05` | [`2026-12-05_qwen4-ud-q4kxl_01751-turbomax-131k.md`](recipes/strata/2026-12-05_qwen4-ud-q4kxl_01751-turbomax-131k.md) | `113.3 / 94.7 / 88.0 tok/s (Agent: 147.1 tok/s)` | `5,248 / 5,838 tok/s` | `11/12` | 91.1/100 (73/79 tasks, 80% SWE-bench, 118.2 avg / 150.2 peak, 0.03 GB NVMe) |
| `2026-12-06` | [`2026-12-06_qwen4-ud-iq3xxs_exp-pr2492-gridpad.md`](recipes/strata/2026-12-06_qwen4-ud-iq3xxs_exp-pr2492-gridpad.md) | `122.0 / 101.9 / 104.3 tok/s (+3.5% / +2.6% / +6.8% vs stock main)` | `3,558 / 3,894 tok/s` | `10/12 (0 watchdog timeouts)` | Gate F01+F05: 97.3/100 (14/14 PASS, 100% RULER 18.6K, 125.0 avg / 154.5 peak, 55C max) |
| `2026-12-06` | [`2026-12-06_qwen4-ud-q4kxl_exp-pr2492-gridpad.md`](recipes/strata/2026-12-06_qwen4-ud-q4kxl_exp-pr2492-gridpad.md) | `117.2 / 104.1 / 97.6 tok/s (+4.4% / +7.0% / +0.6% vs stock main)` | `5,303 / 5,648 tok/s (+1.7% @ 4K)` | `10/12` | Gate F01+F05: 92.7/100 (14/14 PASS, 100% RULER 18.6K, 115.5 avg / 129.0 peak, 57C max) |
| `2026-12-06` | [`2026-12-06_qwen4-ultra-strata_exp-pr8376-mtp-int8.md`](recipes/strata/2026-12-06_qwen4-ultra-strata_exp-pr8376-mtp-int8.md) | `56.1 / 49.9 / 49.3 tok/s (+22.0% / +30.6% / +19.1% vs stock main; peaks 62.1-74.4 tok/s)` | `392.4 / 424.5 tok/s` | `10/12` | Gate F01+F05: 91.6/100 (14/14 PASS, 100% RULER 18.6K, 53.0 avg / 74.4 peak, 59C max) |

---

## 3. Machine-Readable Datasets (`benchmarks/`)

- [`benchmarks/summary_all_recipes.csv`](benchmarks/summary_all_recipes.csv) — Unified index of all **30 recipes** with dates, paths, and results.
- [`benchmarks/radiance_coding_10of10.csv`](benchmarks/radiance_coding_10of10.csv) — Full 10-phase (79-task) coding breakdown for certified Radiance `.rad` models.
- [`benchmarks/radiance_ab_tuning_2026-12-06.csv`](benchmarks/radiance_ab_tuning_2026-12-06.csv) — Single-variable A/B tuning matrix (`A0–A3`, `B1–B5`, `C1–C2`).
- [`benchmarks/radiance_spizzerp_ab_2026-12-07.csv`](benchmarks/radiance_spizzerp_ab_2026-12-07.csv) — 256K prefix cache + Spizzerp / Codeberg PR `#889–#891` A/B sweep.
- [`benchmarks/strata_coding_10of10.csv`](benchmarks/strata_coding_10of10.csv) — Full 10-phase (79-task) coding breakdown across 12 Strata models.

---

## Key RDNA4 16 GB Tuning Lessons

1. **`kv-cache-dtype: i6r` (Radiance)** is the Pareto sweet spot on 16 GB VRAM: frees `+330 MiB` for routed experts, adds `+10.1%` at 16K decode (`228.7 tok/s`), and keeps zero quality loss (`10/12`, `8/8` RULER). `i4r` is faster at Short/4K but drops 1 retrieval point.
2. **`expert-profile` + `expert-pin-top: 0.70` (Radiance)** pins `7,144 / 10,208` decode-hot experts permanently in 16 GB VRAM so long prefills never evict them.
3. **`vision-tower-placement: ram` + `ngram-placement: ram` (Radiance)** keeps both the BF16 vision tower and the `19.07 GiB` PLE n-gram table in system DDR5 (`0 B` NVMe reads during inference, full VRAM reserved for routed experts + KV).
4. **`kv-resident: 32768` (Radiance)** regressed decode `-25%` to `-37%` due to host-mirror write overhead (documented in `B5` negative control).
5. **`STRATA_GRID_PAD=1` (PR `#2492`) & PR `#8376` (Strata)** delivered clean, conflict-free gains on `gfx1201`: `+6.8%` @16K on GGUF `UD-IQ3_XXS`, `+7.0%` @4K on `UD-Q4_K_XL`, and `+30.6%` @4K (`-152 MiB` VRAM) on `Ultra.strata`.
