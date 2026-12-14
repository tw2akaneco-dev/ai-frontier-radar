---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 916 条内容中按规则筛选出 12 条重要资讯。

---

1. [docs: use jsonc for code blocks that contain comments (#3641)](#item-1) ⭐️ 8.4/10
2. [shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)](#item-2) ⭐️ 8.3/10
3. [I’m leaving Canonical and planning to support open source software in Namibia](#item-3) ⭐️ 8.2/10
4. [Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release](#item-4) ⭐️ 8.2/10
5. [modelcontextprotocol/registry released v1.8.30](#item-5) ⭐️ 8.1/10
6. [modelcontextprotocol/registry released v1.8.29](#item-6) ⭐️ 8.1/10
7. [modelcontextprotocol/registry released v1.8.28](#item-7) ⭐️ 8.1/10
8. [Deterministic BitTorrent Infohashes for Open-Weight Models](#item-8) ⭐️ 8.1/10
9. [GPT-6.3 Astra is a beast at video creation and 3D modeling](#item-9) ⭐️ 7.8/10
10. [google-gemini/gemini-cli released v0.75.0-nightly.20261214.g1ae374fd5](#item-10) ⭐️ 7.3/10
11. [RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving](#item-11) ⭐️ 7.0/10
12. [How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?](#item-12) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [docs: use jsonc for code blocks that contain comments (#3641)](https://github.com/modelcontextprotocol/modelcontextprotocol/commit/e913a6032fb7dcb9862ddf25953f07cbc6f2c563) ⭐️ 8.4/10

原文摘要：docs: use jsonc for code blocks that contain comments (#3641) Closes #3622. Opened from @amila-t-kumarasekara's branch, since non-members can't open PRs here. Four code blocks in the draft spec are labelled `json` but contain `//` comments. This labels them `jsonc`, like the commented capabilities example in...

rss · MCP Protocol Commits · Dec 14, 07:58

**背景**: 来自 MCP Protocol Commits 的最新内容。

**标签**: `#mcp`

---

<a id="item-2"></a>
## [shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)](https://simonwillison.net/2026/Dec/13/shot-scraper-video/) ⭐️ 8.3/10

原文摘要：shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13) Earlier this year I added the shot-scraper video command to my shot-scraper CLI tool for taking screenshots and interacting with web pages from the terminal. shot-scraper video uses a YAML format to describe a sequence of actions...

rss · Simon Willison · Dec 13, 23:45

**背景**: 来自 Simon Willison 的最新内容。

**标签**: `#agent`, `#research`, `#ai-engineering`

---

<a id="item-3"></a>
## [I’m leaving Canonical and planning to support open source software in Namibia](https://vurt.org/articles/leaving-canonical/) ⭐️ 8.2/10

原文摘要：I’m leaving Canonical and planning to support open source software in Namibia

hackernews · lumpa · Dec 13, 23:31 · [社区讨论](https://news.ycombinator.com/item?id=50882876)

**社区讨论**: 社区热度 422，讨论 105 条。

**标签**: `#open-source`

---

<a id="item-4"></a>
## [Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.2/10

原文摘要：Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**社区讨论**: 社区热度 558，讨论 248 条。

**标签**: `#open-source`

---

<a id="item-5"></a>
## [modelcontextprotocol/registry released v1.8.30](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.30) ⭐️ 8.1/10

原文摘要：## What's Changed * Provision per-stack sweep signing keys and enable staging previews by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1992 * Promote registry v1.8.29 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1993 * Isolate the sweep signing key from...

github · rdimitrov · Dec 13, 22:53

**背景**: 项目 modelcontextprotocol/registry 发布 v1.8.30。

**标签**: `#model`, `#open-source`

---

<a id="item-6"></a>
## [modelcontextprotocol/registry released v1.8.29](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.29) ⭐️ 8.1/10

原文摘要：## What's Changed * Promote registry v1.8.28 to production by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1987 * Check server.json npm releases before registry login in CI by @rdimitrov in https://github.com/modelcontextprotocol/registry/pull/1990 * Wait for exact npm releases before login...

github · rdimitrov · Dec 13, 22:30

**背景**: 项目 modelcontextprotocol/registry 发布 v1.8.29。

**标签**: `#model`, `#open-source`

---

<a id="item-7"></a>
## [modelcontextprotocol/registry released v1.8.28](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.28) ⭐️ 8.1/10

原文摘要：This release identifies publisher versions in publish requests, improves guidance for CI reruns and classifies OCI and MCPB validation errors. It also adds validation recovery counts to Grafana and a registry pod drain period for coordinated deployments. ## What's Changed * Promote registry v1.8.27 to production by...

github · rdimitrov · Dec 13, 20:48

**背景**: 项目 modelcontextprotocol/registry 发布 v1.8.28。

**标签**: `#model`, `#open-source`

---

<a id="item-8"></a>
## [Deterministic BitTorrent Infohashes for Open-Weight Models](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md) ⭐️ 8.1/10

原文摘要：Deterministic BitTorrent Infohashes for Open-Weight Models

hackernews · thepirateface · Dec 13, 14:26 · [社区讨论](https://news.ycombinator.com/item?id=50876782)

**社区讨论**: 社区热度 301，讨论 42 条。

**标签**: `#model`

---

<a id="item-9"></a>
## [GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 7.8/10

原文摘要：It's only been generally available for about 48 hours, but it's quickly becoming apparent that one of the most impressive capabilities of OpenAI's new GPT-6.3 Astra is its talent for 2D and 3D animation and modeling. I'll share some of my own experiments and dig into how it achieved these results. 2D animated AI...

rss · Simon Willison · Dec 13, 22:16

**背景**: 来自 Simon Willison 的最新内容。

**标签**: `#model`, `#ai-engineering`

---

<a id="item-10"></a>
## [google-gemini/gemini-cli released v0.75.0-nightly.20261214.g1ae374fd5](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261214.g1ae374fd5) ⭐️ 7.3/10

原文摘要：## What's Changed * fix(core): align shell comment and line-continuation parsing with bash word boundaries by @luisfelipe-alt in https://github.com/google-gemini/gemini-cli/pull/30748 **Full Changelog**:...

github · gemini-cli-robot · Dec 14, 01:16

**背景**: 项目 google-gemini/gemini-cli 发布 v0.75.0-nightly.20261214.g1ae374fd5。

**标签**: `#model`, `#open-source`

---

<a id="item-11"></a>
## [RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving](https://arxiv.org/abs/2612.18163) ⭐️ 7.0/10

原文摘要：arXiv:2612.18163v1 Announce Type: new Abstract: Deploying large language models (LLMs) across heterogeneous accelerators and diverse serving workloads demands coordinated optimization across operator kernels, computation graphs, request schedulers, and collective communication. Recent coding agents have shown...

rss · arXiv cs.AI · Dec 14, 05:00

**背景**: 来自 arXiv cs.AI 的最新内容。

**标签**: `#agent`, `#model`, `#inference`, `#research`

---

<a id="item-12"></a>
## [How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?](https://arxiv.org/abs/2612.18401) ⭐️ 7.0/10

原文摘要：arXiv:2612.18401v1 Announce Type: new Abstract: Tasks for large language model agents now range from single tool calls to workflows that combine local tools with remote services. A command-line interface (CLI) lets an agent work with local files, run shell commands, and use Git. The Model Context Protocol (MCP) can...

rss · arXiv cs.AI · Dec 14, 05:00

**背景**: 来自 arXiv cs.AI 的最新内容。

**标签**: `#mcp`, `#agent`, `#model`, `#research`

---