# Augmentation AI

Local-first open-source memory for AI agents and self-hosted post-quantum overlay networking.

[![Website](https://img.shields.io/badge/Website-augmentationai.com-1d4ed8?style=flat-square)](https://augmentationai.com/)
[![Docs](https://img.shields.io/badge/Docs-augmentationai.com%2Fdocs-0f766e?style=flat-square)](https://augmentationai.com/docs/)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-94.60%25%20LongMemEval--S-047857?style=flat-square)](https://augmentationai.com/benchmarks/)
[![X](https://img.shields.io/badge/X-%40Augmemory-111827?style=flat-square)](https://x.com/Augmemory)

---

## Open-Source Projects (AGPL-3.0)

| Project | Stack | What It Does | Release |
|---|---|---|---|
| **[augmem](https://github.com/augmentation-ai/augmem)** | Rust (`13.9 MB` single binary) | Local-first persistent memory engine and MCP server for AI coding agents. `0 MB` idle RAM, `1 ms` lazy opens, `8-25 MiB` active RAM, `~37 ms` exact cosine scan at `1.03M x 384`, `0` LLM calls in memory/retrieval. | `v0.1.0` |
| **[VPQN](https://github.com/augmentation-ai/VPQN)** | Go `1.27.4` (`tsnet` + `headscale`) | Self-hosted post-quantum overlay mesh VPN using user-space `tsnet` (no kernel VPN driver required), stock `headscale` coordination, fail-closed `derper`/`vpqn-admit` relays, hybrid `ML-KEM-768 + X25519` WireGuard PQ, and `X25519MLKEM768` PQ TLS (`--pq require`). Linux/Windows/macOS + Android `.aar` via `gomobile`. | `v0.1.0` (`pre-external-audit`) |

---

## Quick Start: Local `augmem` over MCP

Run `augmem` 100% locally over stdio MCP (works with Claude Code, Claude Desktop, Codex CLI, Gemini CLI, Cursor, Windsurf, VS Code, and Cline):

```bash
~/.augmem/augmem --mcp --store ~/.augmem/memory.store
```

Prefer zero-setup sync across devices? Connect directly to the optional hosted MCP endpoint at `https://augmentationai.com/mcp/memory`.

---

## Benchmarks & Transparency

- **LongMemEval-S (self-reported, unmodified official grader):** `94.60%` (`473/500`) overall and `91.01%` (`243/267`) on held-out questions for the deployed open-core system (`https://augmentationai.com/benchmarks/`). The open-core Rust engine is public under AGPL-3.0; the proprietary encoder adapter is closed.
- **`VPQN` Security Posture:** Explicitly `pre-external-audit`. Reproducible pre-ship checks and build logs live in `scripts/preship.sh` and `BUILD-LOG.md`.

---

## Hosted Platform & Companion Apps (Open Public Sign-Up)

Self-hosted `augmem` and `VPQN` are free and open source (AGPL-3.0).

Optional hosted Augmentation AI Console (open public sign-up at `https://augmentationai.com/signup` and `https://augmentationai.com/pricing/`):
- **Starter:** `CAD $9.99/mo` (`2 GB`)
- **Pro:** `CAD $19.99/mo` (`5 GB`)
- **Unlimited:** `CAD $49.99/mo` (`350 GB`)
- **Prepaid Usage Wallet:** from `CAD $10`
- **Downloads & Android Phone Link (`v2.4.5`):** `https://augmentationai.com/download/` and `https://augmentationai.com/phone/`

---

## Contact & Security

- General & maintainer contact: `admin@augmentationai.com`
- Official X updates: `https://x.com/Augmemory`
- Vulnerability reports: see `SECURITY.md` or email `admin@augmentationai.com`
