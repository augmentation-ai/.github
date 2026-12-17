# Augmentation AI

Open-source tools for persistent agent memory, private networking and local model inference.

[Website](https://augmentationai.com/) · [Documentation](https://augmentationai.com/docs/) · [Benchmarks](https://augmentationai.com/benchmarks/) · [Downloads](https://augmentationai.com/download/)

## Open-source projects

| Project | What it does | Version | License |
|---|---|---|---|
| [augmem](https://github.com/augmentation-ai/augmem) | Local-first Rust memory engine and MCP server for AI agents. The Linux x86_64 binary is 16.2 MB. Compressed release archives are about 8 MiB each. | [v0.5.0](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.0) | AGPL-3.0-or-later |
| [VPQN](https://github.com/augmentation-ai/VPQN) | Self-hosted mesh networking with hybrid post-quantum TLS. Includes AugShell for remote access and a native Android VPN client. Current source uses Go 1.27.5. | [v0.2.0](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.0) | AGPL-3.0-or-later |
| [Augur](https://github.com/augmentation-ai/Augur) | Rust tools for running local mixture-of-experts models on Linux using memory-mapped model files. | [Source](https://github.com/augmentation-ai/Augur/tree/main) | Apache-2.0 |

VPQN is awaiting external audit. See its [security policy](https://github.com/augmentation-ai/VPQN/blob/main/SECURITY.md) before deployment. For Augur, the license above covers the source on main. Check the terms included with older binary releases and individual model weights.

## Run augmem locally

After [installing augmem](https://github.com/augmentation-ai/augmem#readme), use this command to start a local MCP server over standard input and output.

```bash
~/.augmem/augmem --mcp --store ~/.augmem/memory.store
```

For hosted synchronization across devices, see the [Console documentation](https://augmentationai.com/docs/).

## LongMemEval-S

Augmentation AI’s hosted system scored **98.0% (490/500)** in a self-reported run. The hosted system retrieved and assembled the evidence, Claude Opus 5.5 read it and answered the questions, and the unmodified official evaluator graded the answers with `gpt-4o-2024-08-06`. This measures the complete question-answering system. Local augmem retrieval alone was evaluated separately.

[Inspect the results and verify the saved grades offline](https://github.com/augmentation-ai/augmem/tree/main/bench/longmemeval-s-20261212).

## Community

Read the [contribution guide](https://github.com/augmentation-ai/.github/blob/main/CONTRIBUTING.md) and [code of conduct](https://github.com/augmentation-ai/.github/blob/main/CODE_OF_CONDUCT.md). Contact [admin@augmentationai.com](mailto:admin@augmentationai.com) and follow the [security policy](https://github.com/augmentation-ai/.github/blob/main/SECURITY.md) for private reports.
