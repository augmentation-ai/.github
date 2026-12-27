![Augmentation AI](https://augmentationai.com/brand/l2/aug-og-1200x630.png)

# Augmentation AI

**Pick up where another assistant left off.** Save a decision in one editor, revise it in another and check what changed from a fresh chat.

[![Official MCP Registry v0.5.4](https://img.shields.io/badge/Official%20MCP%20Registry-v0.5.4-1967ac.svg)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.augmentation-ai%2Faugmem/versions/latest)
[![GitHub MCP Search](https://img.shields.io/badge/GitHub%20MCP-Search-1967ac.svg)](https://github.com/mcp?search=augmem)
[![PyPI v0.5.5](https://img.shields.io/badge/PyPI-v0.5.5-1967ac.svg)](https://pypi.org/project/augmem/)
[![Rust v0.5.4](https://img.shields.io/badge/Rust-v0.5.4-1967ac.svg)](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.4)\
[![Augur v0.5.0 Apache-2.0](https://img.shields.io/badge/Augur-v0.5.0%20Apache--2.0-1967ac.svg)](https://github.com/augmentation-ai/Augur/releases/tag/v0.5.0)
[![VPQN v0.2.1](https://img.shields.io/badge/VPQN-v0.2.1-1967ac.svg)](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.1)
[![LongMemEval-S 98.0%](https://img.shields.io/badge/LongMemEval--S-98.0%25-1967ac.svg)](https://augmentationai.com/benchmarks/)
[![Verification Briefs](https://img.shields.io/badge/Verification-Briefs-1967ac.svg)](https://augmentationai.com/security/#verification)

[Start in 60 seconds](#quickstart-in-60-seconds) | [Watch the demos](#demo-showcase) | [Check the evidence](#verification-briefs)

## Choose your project

| Project | What you can do | Release |
| --- | --- | --- |
| [augmem](https://github.com/augmentation-ai/augmem) | Search local memory, revisit decisions and run scripted tools. | [Rust v0.5.4](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.4) / [PyPI v0.5.5](https://pypi.org/project/augmem/) |
| [Augur](https://github.com/augmentation-ai/Augur) | Run CPU-first Rust inference and stream replies on hardware you control. | [v0.5.0](https://github.com/augmentation-ai/Augur/releases/tag/v0.5.0) / Apache-2.0 |
| [VPQN + AugShell](https://github.com/augmentation-ai/VPQN) | Connect your machines and transfer files through a self-hosted mesh. | [v0.2.1](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.1) / pre-external-audit |

Find `io.github.augmentation-ai/augmem` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.augmentation-ai%2Faugmem/versions/latest) or search the [GitHub MCP Marketplace](https://github.com/mcp?search=augmem).

## Quickstart in 60 seconds

**Python client.** Install the wrapper, then [install the native engine](https://github.com/augmentation-ai/augmem#linux-quickstart) separately. The client and the engine have separate release numbers.

```sh
pip install augmem
```

**Docker with MCP over stdio.** Docker starts the server and keeps your store in a named volume after the container exits. The process waits for input from an MCP client.

```sh
docker run -i --rm --mount type=volume,src=augmem-data,dst=/data \
  ghcr.io/augmentation-ai/augmem:0.5.4 --store /data/memory.store
```

**Connect an editor.** Let the client start Docker for you. Stop the manual process first. Merge the entry into your existing configuration.

Use `claude_desktop_config.json` for Claude Desktop, `.cursor/mcp.json` for Cursor or `mcp_config.json` for Windsurf.

```json
{
  "mcpServers": {
    "augmem": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm", "--mount",
        "type=volume,src=augmem-data,dst=/data",
        "ghcr.io/augmentation-ai/augmem:0.5.4",
        "--store", "/data/memory.store"
      ]
    }
  }
}
```

For portable Copilot configuration use the first example in workspace-root `.mcp.json`. For a VS Code workspace using `.vscode/mcp.json`, use the `servers` key.

```json
{
  "servers": {
    "augmem": {
      "type": "stdio",
    "command": "docker",
      "args": [
        "run", "-i", "--rm", "--mount",
        "type=volume,src=augmem-data,dst=/data",
        "ghcr.io/augmentation-ai/augmem:0.5.4",
        "--store", "/data/memory.store"
      ]
    }
  }
}
```

**Claude Code** can register the same server from your terminal.

```sh
claude mcp add --transport stdio augmem -- docker run -i --rm \
  --mount type=volume,src=augmem-data,dst=/data \
  ghcr.io/augmentation-ai/augmem:0.5.4 --store /data/memory.store
```

**ChatGPT** requires a remote MCP service and an eligible workspace. Follow the [custom connector guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). A local Docker command cannot be pasted into a remote URL field.

**Try a handoff.** Save a delivery date in one client. Correct it in another using the same store. Ask a fresh chat for today's plan and the previous date.

## Verification briefs

[Open the verification briefs](https://augmentationai.com/security/#verification) and choose the evidence that matters for your deployment.

- **01-augmem** covers memory retrieval and the limits of hosted results.
- **02-augur** covers the local runtime and release checksums.
- **03-vpqn-augshell** covers the mesh and shell before external audit.

**Self-reported LongMemEval-S** on hosted augmem with Claude Opus 5.5 as the reader. The unmodified official `evaluate_qa.py` used `gpt-4o-2024-08-06` as grader.

| Question set | Correct | Accuracy |
| --- | ---: | ---: |
| Full set, including development questions | 490/500 | 98.0% |
| Fresh-267 held out | 262/267 | 98.13% |
| Knowledge updates | 78/78 | 100% |
| Abstention, overlapping subset | 30/30 | 100% |

**Open-core scope.** Standalone augmem includes a retrieval adapter. The hosted evaluation uses a separate answer reader and grader. The open-source package alone cannot reproduce the hosted answering pipeline. [Review the methods](https://augmentationai.com/benchmarks/) or [check the published labels](https://github.com/augmentation-ai/augmem/tree/main/bench/longmemeval-s-20261212).

## Demo showcase

[![Six models repair one Rust bug](https://i.ytimg.com/vi/JrXZK6kx014/hqdefault.jpg)](https://youtu.be/JrXZK6kx014)

**[Six models repair one Rust bug](https://youtu.be/JrXZK6kx014)**

Augur, Neon, MiniMax, Z.ai, Astra and DeepSeek work through a packet rollover bug. Follow a changed rule into the fix, 12 passing tests and an independent check of 458,752 cases.

[![One bakery, four assistants](https://i.ytimg.com/vi/M8pCfC6Hpy8/hqdefault.jpg)](https://youtu.be/M8pCfC6Hpy8)

**[One bakery, four assistants](https://youtu.be/M8pCfC6Hpy8)**

Save a flower preference and a flour order, change both, then open a fresh chat. Watch it find white orchids and Valley Flour and decline to invent a phone number.

[Original v0.1.0 Live Hub Demo](https://github.com/augmentation-ai/augmem/releases/download/v0.1.0/augmem-v0.1.0-live-hub-demo.mp4) | Three clients share a store and revisit a decision.

The films replay isolated work in the Console. The bakery uses synthetic data and a relevance filter. Reminders, messages, sign-in and the device map are illustrations. The Rust repair is a learning candidate. The films do not measure network speed or train model weights.

## Community

[Website](https://augmentationai.com/) | [Docs](https://augmentationai.com/docs/) | [Changelog](https://augmentationai.com/changelog/) | [X @Augmemory](https://x.com/Augmemory) | [YouTube @AugTeam-v5z](https://www.youtube.com/@AugTeam-v5z)

[GitHub](https://github.com/augmentation-ai) | [PyPI](https://pypi.org/project/augmem/) | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.augmentation-ai%2Faugmem/versions/latest) | [Contributing](https://github.com/augmentation-ai/.github/blob/main/CONTRIBUTING.md)

If you use augmem, [star the repository](https://github.com/augmentation-ai/augmem) or tell us how you tested it.

---

## Side project / Hobby game dev

[Swkotg](https://github.com/augmentation-ai/Swkotg) is a separate hobby project exploring a federated sci-fi MMO. Build an offline Realm City with Godot 4.6.3. The source is available under the Business Source License 1.1 (BSL-1.1). Federation requires operator approval.

[Watch the separate game demo](https://youtu.be/ARjuUipuNbs) | [Game channel](https://www.youtube.com/@swkotg)
