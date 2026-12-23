# Augmentation AI

Open-source tools for persistent agent memory, private networking and local model inference.

[Website](https://augmentationai.com/) | [Documentation](https://augmentationai.com/docs/) | [Benchmarks](https://augmentationai.com/benchmarks/) | [Engineering Due Diligence](https://augmentationai.com/security/#verification) | [Changelog](https://augmentationai.com/changelog/) | [Downloads](https://augmentationai.com/download/)

## Open-source projects

| Project | What it does | Version | License |
|---|---|---|---|
| [augmem](https://github.com/augmentation-ai/augmem) | Local-first Rust memory engine and MCP server for AI agents. Single native binary (~16 MB Linux x86_64), 23 deterministic scripted tools, zero LLMs organizing memory. | [v0.5.4](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.4) | AGPL-3.0-or-later |
| [VPQN](https://github.com/augmentation-ai/VPQN) | Self-hosted post-quantum overlay mesh VPN with hybrid ML-KEM-768 + X25519 WireGuard and X25519MLKEM768 TLS. Includes AugShell remote shell and native Android VPN client (Go 1.27.5, Waves 1-42 merged on main). | [v0.2.1](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.1) | AGPL-3.0-or-later |
| [Augur](https://github.com/augmentation-ai/Augur) | Pure-Rust local mixture-of-experts inference and agent runtime on Linux using memory-mapped model files. Five stripped Linux x86_64 binaries, zero Python runtime. | [v0.4.0](https://github.com/augmentation-ai/Augur/releases/tag/v0.4.0) | Apache-2.0 |

VPQN is explicitly pre-external-audit; review its [security policy](https://github.com/augmentation-ai/VPQN/blob/main/SECURITY.md) before deployment. For Augur, Apache-2.0 covers the source on `main`; verify terms included with individual model weights and older binary releases.

## Engineering Due Diligence & Reproducible Verification

Every public release is backed by deterministic verification scripts and offline receipts you can rerun directly from the repositories:

- **VPQN ([v0.2.1](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.1), PR #23 Waves 1-42, Go 1.27.5):** 3,674,105 deterministic check iterations across 328 fail-closed clusters, 602 race-enabled Go tests (`go test -race`) across 26 packages, and 6/6 CI green on `main` (pre-external-audit). Rerun `bash tools/run_vpqn_hardening_gates.sh` and `bash scripts/preship.sh` in [VPQN](https://github.com/augmentation-ai/VPQN).
- **augmem ([v0.5.4](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.4), Waves 1-42 hardening rollup live on GitHub Releases, PyPI, GHCR, and the Official MCP Registry):** 57/57 Rust hardening suites (851,305 checks), 403/403 Python hardening tests, 1,364 engine unit tests, 13 bundled skills, zero LLMs organizing memory, and 23 deterministic scripted tools. Self-reported hosted LongMemEval-S run (2026-12-12): 490/500 = 98.0% (Wilson 95% CI 96.36%-98.91%; Fresh-267 262/267 = 98.13%, Lab-233 228/233 = 97.85%). Rerun `python3 bench/longmemeval-s-20261212/verify.py` `python3 bench/verify_receipts.py`, `bash tools/run_augmem_hardening_gates.sh`, and `bash python/tools/run_gates.sh` in [augmem](https://github.com/augmentation-ai/augmem).
- **Augur (`v0.4.0`, Apache-2.0):** Five stripped pure-Rust Linux x86_64 binaries with zero Python runtime, clean-room preship verification (`243/243` files, `0` findings), and 48/48 auxiliary hardening suites (478,958 checks). Rerun `bash scripts/preship-augur.sh --repo .` and `cargo test --workspace` in [Augur](https://github.com/augmentation-ai/Augur).

Verification methodology, receipts and changelog: [Security & verification](https://augmentationai.com/security/#verification), [Benchmarks](https://augmentationai.com/benchmarks/), [Changelog](https://augmentationai.com/changelog/).

## Run augmem locally

After [installing augmem](https://github.com/augmentation-ai/augmem#readme), start a local MCP server over stdio:

```bash
~/.augmem/augmem --mcp --store ~/.augmem/memory.store
```

For hosted synchronization across devices, see the [Console documentation](https://augmentationai.com/docs/).

## LongMemEval-S

Augmentation AI's hosted system scored **98.0% (490/500)** in a self-reported run (2026-12-12). The hosted system retrieved and assembled the evidence, Claude Opus 5.5 read it and answered the questions, and the unmodified official evaluator graded the answers with `gpt-4o-2024-08-06`. Standalone open-core `augmem` excludes the proprietary hosted encoder adapter.

[Inspect the 500 graded outputs and verify offline](https://github.com/augmentation-ai/augmem/tree/main/bench/longmemeval-s-20261212).

## Community

Read the [contribution guide](https://github.com/augmentation-ai/.github/blob/main/CONTRIBUTING.md) and [code of conduct](https://github.com/augmentation-ai/.github/blob/main/CODE_OF_CONDUCT.md). Contact [admin@augmentationai.com](mailto:admin@augmentationai.com) and follow the [security policy](https://github.com/augmentation-ai/.github/blob/main/SECURITY.md) for private reports.
