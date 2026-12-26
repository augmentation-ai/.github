# Augmentation AI

Start a task in one assistant. Change the plan in another. Pick up the latest decision in a fresh chat, with the original still available to check.

[Documentation](https://augmentationai.com/docs/) | [Benchmarks](https://augmentationai.com/benchmarks/) | [Release history](https://augmentationai.com/changelog)

## Choose a starting point

| Project | Start here | Release |
| --- | --- | --- |
| [augmem](https://github.com/augmentation-ai/augmem) | Give agents a shared local store with hybrid search, history and scripted tools. | [Rust v0.5.4](https://github.com/augmentation-ai/augmem/releases/tag/v0.5.4) / [Python v0.5.5](https://pypi.org/project/augmem/) |
| [Augur](https://github.com/augmentation-ai/Augur) | Run local inference, route requests and stream responses on your own hardware. | [v0.5.0](https://github.com/augmentation-ai/Augur/releases/tag/v0.5.0) |
| [VPQN](https://github.com/augmentation-ai/VPQN) | Connect devices you operate. AugShell supports remote work and file transfers. | [v0.2.1](https://github.com/augmentation-ai/VPQN/releases/tag/v0.2.1) / pre-external-audit |

## Demo showcase

[![Six models repair one Rust bug](https://i.ytimg.com/vi/JrXZK6kx014/hqdefault.jpg)](https://youtu.be/JrXZK6kx014)

**[Six models repair one Rust bug](https://youtu.be/JrXZK6kx014)**  
Augur, Neon, MiniMax, Z.ai, Astra and DeepSeek work through a packet rollover bug. Follow a changed rule into the fix, 12 passing tests and an independent check of 458,752 cases.

[![One bakery, four assistants](https://i.ytimg.com/vi/M8pCfC6Hpy8/hqdefault.jpg)](https://youtu.be/M8pCfC6Hpy8)

**[One bakery, four assistants](https://youtu.be/M8pCfC6Hpy8)**  
Save a flower preference and a flour order, change both, then open a fresh chat. Watch it find white orchids and Valley Flour and decline to invent a phone number.

[Original v0.1.0 Live Hub Demo](https://github.com/augmentation-ai/augmem/releases/download/v0.1.0/augmem-v0.1.0-live-hub-demo.mp4) | Three clients share a store and revisit a decision.

The films replay isolated work in the Console. The bakery uses synthetic data and a relevance filter. Reminders, messages, sign-in and the device map are illustrations. The Rust repair is a learning candidate. The films do not measure network speed or train model weights.

## How well does the hosted system remember?

**LongMemEval-S** | **98.0%** (490/500) overall and **98.13%** (262/267) on held-out Fresh-267. The full set includes development questions. The system handled 78/78 knowledge updates and 30/30 overlapping abstention items.

[Self-reported hosted results](https://augmentationai.com/benchmarks/) used a private encoder adapter and Claude Opus 5.5 as reader. The official `evaluate_qa.py` used `gpt-4o-2024-08-06` as grader. These scores measure answered questions. Local retrieval has its own [evaluation procedure](https://github.com/augmentation-ai/augmem/tree/main/bench/longmemeval-s-20261212).

## Try one handoff

Install [augmem](https://github.com/augmentation-ai/augmem#linux-quickstart), connect two MCP clients to the same store and save your next delivery date. Correct it in the second client. Open a new conversation and ask for the current date and the previous decision.

If this saves you setup time, [star augmem on GitHub](https://github.com/augmentation-ai/augmem) and share your use case. [Contributing](https://github.com/augmentation-ai/.github/blob/main/CONTRIBUTING.md)
