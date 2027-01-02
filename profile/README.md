# Augmentation AI

**Self-compiled zero-libc systems language, 205 KB laptop-CPU LLM inference, 98.0% deterministic zero-LLM agent memory, and post-quantum device mesh -- compressing a 32-binary Sovereign Stack down to 3.463 MiB.**

> **Zero cloud lock-in. Zero Python bloat. Zero model-curated memory.** If you find any of these tools useful, **please leave a star on the repositories below** -- every star helps independent open-source systems tooling reach more engineers! Watch the live demos ([Technical Demo](https://youtu.be/JrXZK6kx014) | [Everyday Demo](https://youtu.be/M8pCfC6Hpy8) | [Direct MP4](https://github.com/augmentation-ai/augmem/releases/download/v0.1.0/augmem-v0.1.0-live-hub-demo.mp4)), and follow [@Augmemory on X](https://x.com/Augmemory) for release drops.

- Website & Release Dossier: https://augmentationai.com/news/auglang-v3-0-0-and-sovereign-stack/
- Benchmarks & Proofs: https://augmentationai.com/benchmarks/ | https://augmentationai.com/llms-full.txt
- Hugging Face: https://huggingface.co/AugmentationAI | Contact: admin@augmentationai.com

## Core Open-Source Stack (5 Repositories)

| Repository | Latest Release | Footprint / Key Proof | What It Does |
|---|---|---|---|
| **[auglang](https://github.com/augmentation-ai/auglang)** | **[v3.0.1](https://github.com/augmentation-ai/auglang/releases/tag/v3.0.1)** (`v3.0.0` tarball) | `32`-binary stack = **`3.463 MiB`** | Self-compiled typed systems language with explicit effects (`effect[Pure]`, `effect[Io]`), linear ownership diagnostics, Merkle AST caching, `36` stdlib modules, zero-libc `x86-64` ELF, hardened C11 PIE, & `16 KiB` AArch64 static ELF codegen. |
| **[Augur](https://github.com/augmentation-ai/Augur)** | **[v0.6.2](https://github.com/augmentation-ai/Augur/releases/tag/v0.6.2)** (`7` Pure-AugLang bins in `544 KB`) + `v0.5.0` Rust | **`205 KB`** AVX2 CPU engine | Local CPU-first AI runtime: runs `5-9 GB` GGUF/MoE models (up to `24B` MoE) on a `15 GB` laptop CPU with zero GPU/Python/C++, `14.22x` 2-bit Walsh-Hadamard KV cache compression, `320 KB` on-CPU rank-16 LoRA trainer, `77 ms` dynamic peer mesh failover, & `2.968 ms` reflex router. |
| **[augmem](https://github.com/augmentation-ai/augmem)** | **[v0.5.4](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.4)** + PyPI `0.5.5` (`v0.6.0` Pure-AugLang shadow candidate) | **`98.0%` (`490/500`)** LongMemEval-S | Deterministic zero-LLM persistent AI memory & MCP server using scripted tools. Offline Pure-AugLang `v0.6.0` (`322-350 KiB`) runs `100K` records in `28.2 MiB` RSS, packs `99.15%` gold sessions in `4 KiB`, and diffs grounding in `7.8 us/query`. |
| **[VPQN](https://github.com/augmentation-ai/VPQN)** | **[v0.3.0](https://github.com/augmentation-ai/VPQN/releases/tag/v0.3.0)** ([`v0.2.1`](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.1) Go binaries + Pure-AugLang bridge) | Zero external control plane | Self-hosted post-quantum WireGuard private device mesh + `AugShell` agent daemon + Pure-AugLang `x64`/`16 KiB arm64` CLI bridge. Pre-external-audit (`MAINNET_ENABLED=false`). |
| **[augnet](https://github.com/augmentation-ai/augnet)** | **[v0.2.0-alpha](https://github.com/augmentation-ai/augnet/releases/tag/v0.2.0-alpha)** (Apache-2.0) | 3-hop `X25519 + ML-KEM-768` | Decentralized post-quantum onion overlay: self-certifying `*.vpqn` addresses, zero-port services, BLAKE3 swarm, and testnet PoUW ledger (`MAINNET_ENABLED=false`, pre-external-audit). |

## Verified Engineering Highlights (LIVE vs. OFFLINE-SEALED)

- **AugLang Compiler & Hardening (`v3.0.1` + Part 11):**
  - `680/680` official BurntSushi TOML conformance (`0` failures), `6/6` MP3 fixtures decoded to exact sample counts, JPEG round-trip byte-identical to ImageMagick.
  - `O(1)` `str_byte` indexing cache: `3 MiB` byte scan cut from `>15,000 ms` to **`4 ms` (`>3,750x` speedup)**.
  - Default C11 PIE hardening (`NX`, `Full RELRO`, `BIND_NOW`, stack canary, `_FORTIFY_SOURCE=2`, `RPATH=0`, `SIGPIPE=IGN`), direct zero-libc `x64-elf`, Android 15/16 `16 KiB` `arm64-elf` (`p_align=0x4000`, `0 PT_INTERP`, `0 DT_NEEDED`), and bit-for-bit dual-umask (`022 == 077`) reproducible builds (`32/32` binaries = `3,631,320` B / `3.463 MiB`).
- **Augur Local CPU AI (`v0.6.2` Pure-AugLang + `v0.5.0` Rust):**
  - **`205 KB`** libc-only AVX2 ELF binary running `Nemotron-3.5-Bolt-E4B` (`5.8 GB`), `LFM2.5-8B-A1B` (`4.9 GB`), and `LFM2.5-24B-A2B` (`8.9 GB` MoE) on a `15 GB` laptop CPU.
  - **`14.22x`** real-weight 2-bit Walsh-Hadamard KV cache compression (`600 MiB -> 42.19 MiB` at `4,096` context, `0.955` logit cosine, `17.94 tok/s` speculative WH2 K4 on repetition; serial `12.04-13.02 tok/s`; open prose `12.59-12.60 tok/s`).
  - **`320 KB`** on-CPU rank-16 LoRA dream trainer (`83.192 s` verified promotion, conflict/poison rejection, `13/13` Merkle `A -> B -> A` rollback) + `2.968 ms` deterministic reflex router (`2.1 MB` RSS, `0` tokens) + `77 ms` dynamic peer mesh failover with BLAKE3 delta sync.
- **AugMem Zero-LLM Persistent Memory (`v0.5.4` LIVE / `v0.6.0` Offline-Sealed HOLD):**
  - **Self-reported live hosted LongMemEval-S** (unmodified `evaluate_qa.py`, `gpt-4o-2024-08-06` grader, Claude reader, verifiable via `python3 bench/longmemeval-s-20261212/verify.py`): **98.0% (`490/500`, Wilson 95% CI `96.36%-98.91%`)**, held-out Fresh-267 **98.13% (`262/267`)**, Lab-233 **97.85% (`228/233`)**.
  - **Offline-sealed Pure-AugLang `v0.6.0` (`322-350 KiB`, cutover on HOLD pending 490/500 E2E QA):** `100,000` records (`176.47 MB`) in `28.2 MiB` RSS, `171 ms` warm Merkle audit, `1.24 ms` p50 repeat recall (`797 req/s`), zero-loss `SIGKILL` recovery, `470/470 (100%)` Recall@50 in `4.56 s`, surgical `4 KiB` turn micro-packer (`466/470 = 99.15%`, beating `64 KiB` whole-session by `+29` rows), and `7.8 us/query` deterministic grounding diff under `mprotect PROT_NONE` metadata isolation.

## 10-Second Quick Verify

```sh
# 1. AugLang compiler (Linux x86-64)
curl -fsSLO https://github.com/augmentation-ai/auglang/releases/download/v3.0.0/auglang-3.0.0-linux-x86_64.tar.gz
(tar -xzf auglang-3.0.0-linux-x86_64.tar.gz && cd auglang-3.0.0 && sha256sum --strict --quiet -c SHA256SUMS && ./bin/auglang build stdlib/collections.aug --backend x64-elf --opt 3 -o demo && ./demo)

# 2. Augur v0.6.2 Pure-AugLang Linux x86-64 suite (7 binaries, 544 KB total)
curl -fsSLO https://github.com/augmentation-ai/Augur/releases/download/v0.6.2/augur-v0.6.2-pure-auglang-linux-x86_64.tar.gz
tar -xzf augur-v0.6.2-pure-auglang-linux-x86_64.tar.gz && sha256sum --strict -c SHA256SUMS

# 3. AugMem Python client & MCP server
pip install augmem==0.5.5
```

> **Honest Boundaries:** All memory indexing and governance run via deterministic scripted tools with zero LLM curation. `VPQN` and `AugNet` stay `MAINNET_ENABLED=false` pending independent external security audit. Android `16 KiB` `arm64-elf` binaries pass static `readelf` verification and await physical real-device verification.

---

**Building local-first AI or systems tools?** Star [auglang](https://github.com/augmentation-ai/auglang), [Augur](https://github.com/augmentation-ai/Augur), [augmem](https://github.com/augmentation-ai/augmem), [VPQN](https://github.com/augmentation-ai/VPQN), and [augnet](https://github.com/augmentation-ai/augnet) to follow new releases and benchmarks.
