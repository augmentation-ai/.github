# Augmentation AI

Deterministic AI memory, a typed zero-dependency systems language, and a pure-AugLang local CPU AI runtime.

> **Support independent, zero-cloud AI infrastructure:** Star the repos you find useful, subscribe to demos on [YouTube (@AugTeam-v5z)](https://www.youtube.com/@AugTeam-v5z), and follow [@Augmemory on X](https://x.com/Augmemory) for release drops.

- Website: https://augmentationai.com/
- News: https://augmentationai.com/news/auglang-v3-0-0-and-sovereign-stack/
- Full AI-readable dossier: https://augmentationai.com/llms-full.txt
- Demo Videos (YouTube `@AugTeam-v5z`): [Technical Demo](https://youtu.be/JrXZK6kx014) | [Everyday Demo](https://youtu.be/M8pCfC6Hpy8)
- X: https://x.com/Augmemory
- Hugging Face: https://huggingface.co/AugmentationAI
- Contact: admin@augmentationai.com

## Public Repositories (6)

| Repository | Status | Summary |
|---|---|---|
| [auglang](https://github.com/augmentation-ai/auglang) | **LIVE v3.0.0** + Part 11 offline-sealed | Typed systems language with explicit effects, linear ownership diagnostics, direct Linux x86-64 ELF, `16 KiB` AArch64 ELF (Part 11), & hardened C11 codegen, Merkle build cache, and 36 stdlib modules (`680/680` TOML corpus). |
| [augmem](https://github.com/augmentation-ai/augmem) | **LIVE v0.5.4** + PyPI `0.5.5` + Official MCP Registry (Pure-AugLang `v0.6.0` offline/shadow) | Deterministic zero-LLM AI memory engine & MCP server using scripted tools. Hosted `v0.5.x` scored **98.0% (490/500)** LongMemEval-S and **98.13% (262/267)** Fresh-267 (self-reported, unmodified `evaluate_qa.py`). |
| [Augur](https://github.com/augmentation-ai/Augur) | **LIVE v0.5.0** + Pure-AugLang offline-sealed | Local CPU-first AI runtime for Linux. Offline-sealed `205 KB` libc-only AVX2 binary runs real 5-9 GB GGUFs on a 15 GB laptop CPU (zero GPU, Python, or C++). |
| [VPQN](https://github.com/augmentation-ai/VPQN) | **LIVE v0.2.1** | Private device network you manage. Pre-external-audit. |
| [augnet](https://github.com/augmentation-ai/augnet) | `v0.1.0-alpha` public / `v0.2.0-auglang-alpha` preview | Clean-room post-quantum peer-to-peer overlay network (`MAINNET_ENABLED=false`, testnet-only, pre-external-audit). |
| [Swkotg](https://github.com/augmentation-ai/Swkotg) | Public | Public organization repository. |

## Verified Engineering Highlights

- **LIVE -- AugLang v3.0.0:** `auglang-3.0.0-linux-x86_64.tar.gz` (`9,878,807` B, SHA-256 `c213867785c6876e06d2149d2e45c235ddfcbdfe9a92f0a9e5c1186d51bea40b`), `680/680` BurntSushi TOML, `6/6` MP3 fixtures, JPEG byte-identical to ImageMagick, dual-umask reproducible libc-only PIEs.
- **OFFLINE-SEALED -- AugLang Part 11 & 32-Binary Stack:** `cd3415d3...` (`115/115` tests, `stage2 == stage3` self-hosting, default C11 PIE/NX/Full RELRO/`BIND_NOW`/canary/`FORTIFY`/`SIGPIPE=IGN`, `16 KiB` `arm64-elf` `p_align=0x4000`, `O(1)` `str_byte` cache `>3,750x` on `3 MiB`); `32/32` Pure-AugLang binaries totaling `3,631,320` B (`3.463 MiB`, dual-umask `022 == 077`, zero-libc SBOM verified).
- **OFFLINE-SEALED -- Pure-AugLang Augur:** `205 KB` binary (`567caeb4...`) running `Nemotron-3.5-Bolt-E4B` (`5.8 GB`), `LFM2.5-8B-A1B` (`4.9 GB`), and `LFM2.5-24B-A2B` (`8.9 GB` MoE) on laptop CPU; `14.22x` real-weight 2-bit Walsh-Hadamard KV compression (`600 MiB -> 42.19 MiB` at 4,096 context, `0.955` cosine, `17.94 tok/s` speculative WH2 K4 on repetition (24/24 accepted; serial WH2 12.04-13.02 tok/s, open prose K4 12.59-12.60 tok/s)); `320 KB` rank-16 on-CPU LoRA dream trainer (`83.192 s`, `poison:rejected`, `13/13` Merkle rollback); `2.968 ms` deterministic reflex bridge.
- **OFFLINE-SEALED / HOLD -- Pure-AugLang AugMem v0.6.0:** `358,312` B `augmemd`, `100,000` records (`176.47 MB`) in `28.2 MiB` RSS, `171 ms` warm Merkle audit, `1.24 ms` p50 repeat recall (`797 req/s`), zero-loss `SIGKILL` recovery; `470/470 (100%)` LongMemEval-S Recall@50 in `4.56 s` zero-LLM; surgical turn-level micro-packing retains `466/470 (99.15%)` gold sessions in `4 KiB` (`+29` over 64 KiB whole-session) and `467/470 (99.36%)` in `8 KiB`; `7.8 us/query (8 KiB) / 8.3 us/query (4 KiB)` deterministic grounding diff. Hosted cutover remains on HOLD pending full 490/500 E2E QA.
- **Design Notes:** All memory organization and tool execution use deterministic scripted tools only; no model curates memory. `AugNet` stays `MAINNET_ENABLED=false` pending independent external security audit, and `arm64-elf` binaries await real-device verification.
