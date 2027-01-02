<div align="center">

<img src="assets/banner.svg" alt="Awesome Blood" width="880">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)
[![Lint](https://github.com/rbobillot/awesome-blood/actions/workflows/lint.yml/badge.svg)](https://github.com/rbobillot/awesome-blood/actions/workflows/lint.yml)

A curated list of awesome libraries, tools and resources for [Blood](https://github.com/anomalyco/blood), a systems programming language that compiles to native code and WebAssembly.

</div>

> [!NOTE]
> This is a community list. It is not affiliated with or endorsed by the authors of Blood.

> [!WARNING]
> Blood is early pre-alpha, with no backward compatibility before 1.0. Its cryptography and TLS are unaudited: do not use them in production.

## Contents

- [Official](#official)
- [Getting started](#getting-started)
- [Editor support](#editor-support)
- [Libraries](#libraries)
- [Applications](#applications)
- [Learning](#learning)
- [Community projects](#community-projects)
- [Contributing](#contributing)

## Official

- [Blood](https://github.com/anomalyco/blood) - Compiler, standard library and first-party packages.
- [Releases](https://github.com/anomalyco/blood/releases) - Prebuilt toolchains.
- [Website](https://blood-lang.org) - Home page of the language.

## Getting started

- [Examples](https://github.com/anomalyco/blood/blob/HEAD/examples/README.md) - Starter programs, smallest first.
- [Guide](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/README.md) - Language, effects, ownership, testing and more.
- [Skill for coding agents](https://github.com/anomalyco/blood/blob/HEAD/skills/blood/SKILL.md) - Condensed instructions on writing Blood.

## Editor support

- [blood-mode](https://github.com/0xhenrique/blood-mode) - Emacs major mode, with commands to check, build and test, and Eglot support.
- [blood-ts-mode](https://github.com/GodJeam/blood-ts-mode) - Tree-sitter major mode for Emacs, with language server and toolchain commands.
- [blood-zed](https://github.com/WillCraig/blood-zed) - Community extension for Zed, with the language server, runnable tests and tasks.
- [Neovim](https://github.com/anomalyco/blood/tree/HEAD/editors/nvim) - Filetype detection and Tree-sitter setup.
- [TextMate grammar](https://github.com/anomalyco/blood/tree/HEAD/editors/textmate) - Extension for VS Code and editors built on it.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Tree-sitter grammar.
- [Zed](https://github.com/anomalyco/blood/tree/HEAD/editors/zed) - Syntax highlighting extension.

## Libraries

First-party packages, added with `blood pkg add NAME`. The [full index](https://github.com/anomalyco/blood/blob/HEAD/pkg/README.md) lists more.

<!-- libraries: generated from official.blood by `blood run -- write`, do not edit by hand. -->

### Data formats

- [csv](https://github.com/anomalyco/blood/tree/HEAD/pkg/csv) - CSV and TSV reading and writing.
- [image](https://github.com/anomalyco/blood/tree/HEAD/pkg/image) - Decodes, resizes and encodes images.
- [md](https://github.com/anomalyco/blood/tree/HEAD/pkg/md) - Renders Markdown to HTML or terminal text.
- [toml](https://github.com/anomalyco/blood/tree/HEAD/pkg/toml) - Parses, edits and formats TOML, keeping comments.
- [xml](https://github.com/anomalyco/blood/tree/HEAD/pkg/xml) - Scans XML 1.0 a chunk at a time.
- [yaml](https://github.com/anomalyco/blood/tree/HEAD/pkg/yaml) - Parses and writes YAML.
- [zip](https://github.com/anomalyco/blood/tree/HEAD/pkg/zip) - Reads and writes ZIP archives.

### Databases

- [bsqlite](https://github.com/anomalyco/blood/tree/HEAD/pkg/bsqlite) - Reads and writes SQLite 3 files.
- [kv](https://github.com/anomalyco/blood/tree/HEAD/pkg/kv) - Embedded key-value store.
- [pg](https://github.com/anomalyco/blood/tree/HEAD/pkg/pg) - PostgreSQL client.
- [redis](https://github.com/anomalyco/blood/tree/HEAD/pkg/redis) - Redis client.
- [sql](https://github.com/anomalyco/blood/tree/HEAD/pkg/sql) - One interface for SQL databases.

### Networking

- [grpc](https://github.com/anomalyco/blood/tree/HEAD/pkg/grpc) - Clients and servers for gRPC.
- [http](https://github.com/anomalyco/blood/tree/HEAD/pkg/http) - HTTP clients and servers, routing and WebSockets.
- [jsonrpc](https://github.com/anomalyco/blood/tree/HEAD/pkg/jsonrpc) - JSON-RPC 2.0 messages, clients and servers.
- [tls](https://github.com/anomalyco/blood/tree/HEAD/pkg/tls) - TLS 1.3 and certificate checks, unaudited.

### Observability

- [log](https://github.com/anomalyco/blood/tree/HEAD/pkg/log) - Structured logs to stderr, files or memory.
- [metrics](https://github.com/anomalyco/blood/tree/HEAD/pkg/metrics) - Prometheus counters, gauges and histograms, at an early stage.
- [otel](https://github.com/anomalyco/blood/tree/HEAD/pkg/otel) - OpenTelemetry tracing, at an early stage.

### Text and search

- [diff](https://github.com/anomalyco/blood/tree/HEAD/pkg/diff) - Diffs, patches and three-way merges.
- [fuzzy](https://github.com/anomalyco/blood/tree/HEAD/pkg/fuzzy) - Scored fuzzy matching for pickers.
- [regex](https://github.com/anomalyco/blood/tree/HEAD/pkg/regex) - Regular expressions.

### User interfaces

- [tui](https://github.com/anomalyco/blood/tree/HEAD/pkg/tui) - Terminal user interfaces.
- [ui](https://github.com/anomalyco/blood/tree/HEAD/pkg/ui) - Native windows drawn on the GPU.

<!-- end of libraries -->

## Applications

Programs written in Blood by [Anomaly](https://anoma.ly), the makers of the language.

<!-- applications: generated from official.blood by `blood run -- write`, do not edit by hand. -->

- [bbat](https://github.com/anomalyco/blood/tree/HEAD/apps/bbat) - Prints files with syntax highlighting and Git change marks.
- [bdiff](https://github.com/anomalyco/blood/tree/HEAD/apps/bdiff) - Compares files and applies unified patches.
- [bdu](https://github.com/anomalyco/blood/tree/HEAD/apps/bdu) - Disk usage analyzer, interactive or scriptable.
- [bfd](https://github.com/anomalyco/blood/tree/HEAD/apps/bfd) - File finder compatible with `fd`.
- [bfzf](https://github.com/anomalyco/blood/tree/HEAD/apps/bfzf) - Fuzzy filter for lines from standard input.
- [bgrep](https://github.com/anomalyco/blood/tree/HEAD/apps/bgrep) - Line search across directories.
- [bjq](https://github.com/anomalyco/blood/tree/HEAD/apps/bjq) - Runs jq filters over JSON.
- [bmd](https://github.com/anomalyco/blood/tree/HEAD/apps/bmd) - Markdown renderer for the terminal.
- [bsed](https://github.com/anomalyco/blood/tree/HEAD/apps/bsed) - POSIX and GNU `sed`.
- [Casket](https://github.com/anomalyco/casket) - Runs a build in a fresh native workspace, without a daemon or container.
- [Crypt](https://github.com/anomalyco/crypt) - Local-first email client for the desktop and browser.
- [Thermite](https://github.com/anomalyco/thermite) - Infrastructure as code in JavaScript or TypeScript, with a preview of each change.
- [Thorn](https://github.com/anomalyco/thorn) - Package manager and build system for command-line tools, with JavaScript recipes.

<!-- end of applications -->

## Learning

<!-- learning: generated from learning.blood by `blood run -- write`, do not edit by hand. -->

🎬 **Video:** the preview opens it.<br>
📝 **Article:** something to read.<br>
🎓 **Tutorial:** something to follow step by step.

| Preview | Resource |
|---|---|
|  | 🎓 **[Blood by Example](https://github.com/Auhely/blood-by-example)**<br>Forty runnable lessons with tests and challenges, in English and Spanish. |
| <a href="https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681"><img src="assets/thumbnails/blood-presentation-video.jpg" width="240" alt="Blood presentation video"></a> | 🎬 **[Blood presentation video](https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681)**<br>Official four-minute video that presents the language, its speed and its safety. |
|  | 🎓 **[Blood samples](https://github.com/closetheloop-dev/blood-samples)**<br>Six small programs written in Blood, TypeScript and Rust to compare them, with code generated by an AI model. |
|  | 🎓 **[bloodbath](https://github.com/akshat-OwO/bloodbath)**<br>Small exercises checked by the compiler as you edit, inspired by Rustlings. |
|  | 🎓 **[Bloodlings](https://bloodlings.dev)**<br>Sixty-nine small broken programs to fix, from the basics to whole projects, modeled on Ziglings and Rustlings. |
|  | 🎓 **[Everyday scripts for beginners](https://github.com/drunk-kraken/everyday-scripts-for-beginners)**<br>Beginner script templates for everyday tasks such as renaming photos, organizing downloads and counting words. |

<!-- end of learning -->

## Community projects

Made by the community, not by the Blood team. Built something in Blood? [Add it](CONTRIBUTING.md#community-projects).

<!-- community projects: generated from projects.blood by `blood run -- write`, do not edit by hand. -->

**Browse:** [🤖 AI agents](#-ai-agents) · [🧠 AI and search](#-ai-and-search) · [🌐 APIs and networking](#-apis-and-networking) · [🎬 Audio and video](#-audio-and-video) · [📟 Command line](#-command-line) · [💾 Databases](#-databases) · [🧪 Demos and experiments](#-demos-and-experiments) · [🎨 Desktop apps](#-desktop-apps) · [🔧 Developer tools](#-developer-tools) · [🎮 Games](#-games) · [⚡ GPU](#-gpu) · [📝 Markdown](#-markdown) · [📱 Mobile](#-mobile) · [🔬 Science and geometry](#-science-and-geometry) · [🪟 User interface](#-user-interface) · [🧰 Utilities](#-utilities) · [🛒 Web](#-web)

📦 **Package:** add it to your project, with the command in its README.<br>
💻 **Program:** install it and run it.

**This list is for people who want to play with Blood projects, so they should work.** Blood is very new: until it is stable, each new version can break existing code. That is why our [checks](CONTRIBUTING.md#automated-review) are quite opinionated:

**Working:** projects build and pass their tests, before we add them and then every week.<br>
**Up to date:** packages work with the latest Blood, and programs with the version they were made for.<br>
**Safety:** we do not audit the code, so have a look before you run a project.

The status shows the latest result:

✅ **Passing:** it builds, and its tests pass.<br>
⚠️ **Failing:** its issue has the details, and the number of failures in a row. It is removed after five.<br>
🗄️ **Archived:** its repository is read-only. It will be removed.<br>
➖ **Not tested:** the checks cannot run it, or have not yet.

### 🤖 AI agents

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[argos](https://github.com/ribelo/argos)** | [@ribelo](https://github.com/ribelo) | 💻 Headless virtual Wayland window manager for AI agents, with per-window capture, direct input, human handoff and recording. | ➖ |
| **[bctx](https://github.com/saadel/bctx)** | [@saadel](https://github.com/saadel) | 💻 Codebase context engine that gives coding agents a repository map, search and impact analysis over MCP. | ✅ |
| **[blood-computer-use](https://github.com/robzilla1738/blood-computer-use)** | [@robzilla1738](https://github.com/robzilla1738) | 📦 Lets AI agents use Mac apps in the background, without taking over your pointer or keyboard. | ✅ |
| **[blood-instructor](https://github.com/Zul-Qarnain/blood-instructor)** | [@Zul-Qarnain](https://github.com/Zul-Qarnain) | 📦 Structured extraction library for Blood agents that validates OpenAI-compatible model JSON replies against a schema and retries with the exact validation errors. | ✅ |
| **[blood-mcp](https://github.com/ericfode/blood-mcp)** | [@ericfode](https://github.com/ericfode) | 📦 Model Context Protocol servers and clients over HTTP, with input schemas made from Blood types. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/269) |
| **[bloodborne](https://github.com/sxnzs/bloodborne)** | [@sxnzs](https://github.com/sxnzs) | 💻 Terminal coding agent, ported from Pi and compatible with its profiles and sessions. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/189) |
| **[bloodgraph](https://github.com/oieduardorabelo/bloodgraph)** | [@oieduardorabelo](https://github.com/oieduardorabelo) | 📦 Early workflow runtime inspired by LangGraph that saves every step to survive crashes. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/270) |
| **[bloodwall](https://github.com/yanstd888/bloodwall)** | [@yanstd888](https://github.com/yanstd888) | 💻 Local firewall between a coding agent and the model: secret redaction, credential guard, MCP scan with hash pins. | ✅ |
| **[bloody-agents](https://github.com/hlix-ai/bloody-agents)** | [@hlix-ai](https://github.com/hlix-ai) | 📦 Blood-native framework for durable agents, workflows and graphs that runs the same code natively and on Cloudflare Workers, Vercel, Netlify and Deno. | ✅ |
| **[jamesward/blood-mcp](https://github.com/jamesward/blood-mcp)** | [@jamesward](https://github.com/jamesward) | 📦 Model Context Protocol servers and clients over stdio and HTTP, with the Tasks, Skills and MCP Apps extensions and authorization. | ✅ |
| **[mcp-blood](https://github.com/phil65/mcp-blood)** | [@phil65](https://github.com/phil65) | 📦 Experimental Model Context Protocol servers and clients, over stdio and HTTP. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/271) |
| **[mcp-blood-sdk](https://github.com/reality-tunnel/mcp-blood-sdk)** | [@reality-tunnel](https://github.com/reality-tunnel) | 📦 Model Context Protocol SDK for servers and clients, with the Tasks and Events extensions and OAuth. | ✅ |
| **[odst](https://github.com/jackbisceglia/odst)** | [@jackbisceglia](https://github.com/jackbisceglia) | 💻 Early engine that runs coding agent sessions and lets you follow them from several clients. | ✅ |
| **[openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk)** | [@oieduardorabelo](https://github.com/oieduardorabelo) | 📦 Unofficial OpenRouter SDK, from chat and streaming to embeddings, images and audio. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/272) |
| **[rss2mcp](https://github.com/jamesward/rss2mcp)** | [@jamesward](https://github.com/jamesward) | 💻 MCP server that sends agents an event for each new item of an RSS or Atom feed. | ✅ |
| **[sonora](https://github.com/tedin7/sonora)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood zero-I/O protocol codec, hibernate/resume session state machine, and micro-USD budget meter for the Gemini Live API. | ✅ |
| **[superblood](https://github.com/yanstd888/superblood)** | [@yanstd888](https://github.com/yanstd888) | 💻 Pre-alpha coding agent harness in Blood with quota-aware routing, 429 fallback, Telegram control, scope-locked tools and secret redaction. | ✅ |
| **[type-o](https://github.com/oorestisime/type-o)** | [@oorestisime](https://github.com/oorestisime) | 📦 Early library to call AI models from several providers through one interface, with tools and typed answers. | ✅ |

### 🧠 AI and search

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[blood-attention](https://github.com/0xZKnw/blood-attention)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Causal attention with grouped queries on Apple Metal. | ➖ |
| **[blood-compute-graph](https://github.com/0xZKnw/blood-compute-graph)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Plans the order of compute operations and the scratch memory that they share. | ✅ |
| **[blood-exl3](https://github.com/0xZKnw/blood-exl3)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Experimental EXL3 quantized matrix operations on Apple Metal. | ➖ |
| **[blood-generation](https://github.com/0xZKnw/blood-generation)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Token budgets, cancellation and stop sequences for text generation, whatever the model. | ✅ |
| **[blood-hub](https://github.com/0xZKnw/blood-hub)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Early read-only client toolkit for the Hugging Face Hub, with metadata, download plans and resumable ranges. | ✅ |
| **[blood-jinja](https://github.com/0xZKnw/blood-jinja)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Renders text templates in a subset of Jinja from JSON data. | ✅ |
| **[blood-kv-cache](https://github.com/0xZKnw/blood-kv-cache)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Paged key-value cache for language models, with prefix sharing, snapshots and optional quantization. | ✅ |
| **[blood-llm-api](https://github.com/0xZKnw/blood-llm-api)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Parses and writes the OpenAI Chat Completions format for servers, streaming included. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/255) |
| **[blood-ml-lab](https://github.com/AmiraliFirouzi/BLOOD-ML-LAB)** | [@AmiraliFirouzi](https://github.com/AmiraliFirouzi) | 📦 Implements machine learning algorithms from scratch in pure Blood, with tests, plots, and reproducible cross-language benchmarks. | ✅ |
| **[blood-moe](https://github.com/0xZKnw/blood-moe)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Mixture-of-experts routing and dispatch on the CPU. | ✅ |
| **[blood-nn](https://github.com/0xZKnw/blood-nn)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Neural-network primitives for the CPU, with checked errors. | ✅ |
| **[blood-nn-metal](https://github.com/0xZKnw/blood-nn-metal)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Neural-network primitives for Apple Metal. | ➖ |
| **[blood-quant](https://github.com/0xZKnw/blood-quant)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Low-bit quantization of tensors on the CPU, in its own memory layout. | ✅ |
| **[blood-safetensors](https://github.com/0xZKnw/blood-safetensors)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Reads and validates Safetensors files, with streaming for large checkpoints. | ✅ |
| **[blood-sampling](https://github.com/0xZKnw/blood-sampling)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Picks tokens from model outputs, greedily or with temperature, top-k, top-p and min-p. | ✅ |
| **[blood-sampling-metal](https://github.com/0xZKnw/blood-sampling-metal)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Greedy and top-k token selection on Apple Metal. | ➖ |
| **[blood-speculative](https://github.com/0xZKnw/blood-speculative)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Speculative decoding primitives, with prompt lookup and verification of the drafts. | ✅ |
| **[blood-tensor](https://github.com/0xZKnw/blood-tensor)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 CPU tensors with checked shapes, broadcasting and matrix multiplication. | ✅ |
| **[blood-tensor-metal](https://github.com/0xZKnw/blood-tensor-metal)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Matrix multiplication, addition and softmax on Apple Metal. | ➖ |
| **[blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Loads a subset of Hugging Face BPE tokenizers, to encode and decode text. | ✅ |
| **[bloody-tokens](https://github.com/mixlayer/bloody-tokens)** | [@mixlayer](https://github.com/mixlayer) | 💻 Terminal chat and API server that runs Qwen models on NVIDIA GPUs or the CPU. | ➖ |
| **[bpe](https://github.com/superintelligenceco/bpe)** | [@superintelligenceco](https://github.com/superintelligenceco) | 📦 Pure-Blood tiktoken-compatible BPE tokenizer supporting cl100k_base, o200k_base, and r50k_base. | ✅ |
| **[hnsw](https://github.com/superintelligenceco/hnsw)** | [@superintelligenceco](https://github.com/superintelligenceco) | 📦 Pure-Blood SIMD-accelerated HNSW approximate nearest-neighbor vector index with SQ8 quantization. | ✅ |
| **[ksearch](https://github.com/tedin7/ksearch)** | [@tedin7](https://github.com/tedin7) | 💻 Markdown full-text search engine and interactive knowledge-graph HTTP server. | ✅ |
| **[mrouter](https://github.com/tedin7/mrouter)** | [@tedin7](https://github.com/tedin7) | 💻 Multi-port LoRA-switching HTTP/1.1 LLM router for llama-server and non-blocking epoll TCP port forwarder. | ✅ |
| **[phonema](https://github.com/tedin7/phonema)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood Whisper GGML speech-to-text inference engine and Q4_0 model compressor with zero FFI and zero host I/O. | ✅ |
| **[phonema-mic](https://github.com/tedin7/phonema-mic)** | [@tedin7](https://github.com/tedin7) | 📦 Glue package connecting the mic audio driver and phonema for push-to-talk and energy-VAD offline speech input. | ✅ |
| **[sillaba](https://github.com/tedin7/sillaba)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood SentencePiece Unigram tokenizer for XLM-RoBERTa, multilingual E5, and BGE-M3 models. | ✅ |

### 🌐 APIs and networking

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[bento-blood](https://github.com/bentonow/bento-blood)** | [@bentonow](https://github.com/bentonow) | 📦 Experimental SDK for the Bento email API, to send emails, manage subscribers and track events. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/257) |
| **[blood-dav](https://github.com/blood-labs/blood-dav)** | [@blood-labs](https://github.com/blood-labs) | 💻 Standalone WebDAV server for testing sync clients with files in memory or on disk. | ✅ |
| **[blood-fetch](https://github.com/jamesward/blood-fetch)** | [@jamesward](https://github.com/jamesward) | 📦 Fetches URLs that users supply, blocking private addresses and limiting redirects, size and time, with its own TLS 1.2 client. | ✅ |
| **[blood-jwt](https://github.com/jamesward/blood-jwt)** | [@jamesward](https://github.com/jamesward) | 📦 JSON Web Tokens with RSA and ECDSA verification, JWK Sets and remote key sets with rotation, with unaudited cryptography. | ✅ |
| **[blood-oath](https://github.com/baronunread/blood-oath)** | [@baronunread](https://github.com/baronunread) | 📦 Early accounts and sign-in for apps, with passwords, sessions and GitHub sign-in in SQLite or PostgreSQL, with unaudited cryptography. | ✅ |
| **[blood-oauth](https://github.com/ericfode/blood-oauth)** | [@ericfode](https://github.com/ericfode) | 📦 OAuth 2.1 authorization server that follows the sign-in rules of the Model Context Protocol. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/260) |
| **[blood-passkey](https://github.com/ericfode/blood-passkey)** | [@ericfode](https://github.com/ericfode) | 📦 Checks passkey registrations and sign-ins (WebAuthn level 3). | ✅ |
| **[blood-snmp](https://github.com/wmclendon/blood-snmp)** | [@wmclendon](https://github.com/wmclendon) | 📦 Read-only SNMP v2c and v3 client library with a small command-line tool, with unaudited cryptography. | ✅ |
| **[blood-spacemolt](https://github.com/ericfode/blood-spacemolt)** | [@ericfode](https://github.com/ericfode) | 📦 Typed messages for the WebSocket API of the game SpaceMolt, with a fake game to test against. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/261) |
| **[Bloodcord](https://github.com/Logan9312/Bloodcord)** | [@Logan9312](https://github.com/Logan9312) | 📦 Discord bot library with typed slash commands, buttons and modals, automatic rate limiting and sharding, and an optional server cache. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/152) |
| **[bloodrdp](https://github.com/orkuhh/bloodrdp)** | [@orkuhh](https://github.com/orkuhh) | 📦 Early Remote Desktop Protocol client library, with unaudited cryptography. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/258) |
| **[bussola](https://github.com/tedin7/bussola)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood RFC 1035 DNS wire codec, RFC 8484 DoH query builder, and SPF/DMARC/DKIM diagnostics with a WebAssembly target. | ✅ |
| **[corrente](https://github.com/tedin7/corrente)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood Miniflux v1 REST API client built on Blood's http.Client service seam. | ✅ |
| **[discord.blood](https://github.com/infinitytmbots/discord.blood)** | [@infinitytmbots](https://github.com/infinitytmbots) | 📦 Discord bot library with typed gateway events, slash commands, automatic sharding and optional Redis support. | ✅ |
| **[hemogram](https://github.com/AmanoTeam/hemogram)** | [@AmanoTeam](https://github.com/AmanoTeam) | 📦 Experimental Telegram client library (MTProto 2.0), with unaudited cryptography. | ✅ |
| **[inboxjot-blood](https://github.com/inboxjot/inboxjot-blood)** | [@inboxjot](https://github.com/inboxjot) | 📦 Experimental official SDK for the Inboxjot email API. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/262) |
| **[JakubSokolowski/sanguine](https://github.com/JakubSokolowski/sanguine)** | [@JakubSokolowski](https://github.com/JakubSokolowski) | 💻 Distributed S3-compatible object store built on Raft, with deterministic simulation tests. | ✅ |
| **[monolito](https://github.com/tedin7/monolito)** | [@tedin7](https://github.com/tedin7) | 📦 MongoDB client and BSON 1.1 library without C code or TLS, for private networks; SCRAM uses Blood's unaudited cryptography. | ✅ |
| **[passaporto](https://github.com/tedin7/passaporto)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood Google OAuth 2.0 Authorization Code with PKCE (S256) and signed cookie helpers, using unaudited cryptography. | ✅ |
| **[Plasmaflow](https://github.com/ctrlaltship/plasmaflow)** | [@ctrlaltship](https://github.com/ctrlaltship) | 📦 Durable workflow SDK that replays completed steps and waits for timers, signals or approvals. | ✅ |
| **[postshiba-blood](https://github.com/postshiba/postshiba-blood)** | [@postshiba](https://github.com/postshiba) | 📦 Experimental client for the PostShiba email API, with stubs to test sends offline. | ➖ |
| **[sanguicord](https://github.com/orkuhh/sanguicord/tree/HEAD/core)** | [@orkuhh](https://github.com/orkuhh) | 📦 Discord bot library with typed events, slash commands, message builders and offline replay without system capabilities. | ✅ |
| **[sanguicord.live](https://github.com/orkuhh/sanguicord/tree/HEAD/live)** | [@orkuhh](https://github.com/orkuhh) | 📦 Native Discord Gateway and REST transport for Sanguicord with session resume and rate limits, using Blood’s experimental, unaudited TLS. | ✅ |
| **[socketio](https://github.com/JellyPork/blood-socketio)** | [@JellyPork](https://github.com/JellyPork) | 📦 Socket.IO server and client that works with the official JavaScript packages. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/256) |
| **[squillo](https://github.com/tedin7/squillo)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood Web Push library implementing RFC 8291 aes128gcm encryption and RFC 8292 VAPID ES256 authentication, with unaudited cryptography. | ✅ |
| **[telegram-bot.blood](https://github.com/distortriver/telegram-bot.blood)** | [@distortriver](https://github.com/distortriver) | 📦 Telegram Bot API library with every method and type, long polling, webhooks and file uploads. | ✅ |
| **[temporal-blood](https://github.com/jmeyers35/temporal-blood)** | [@jmeyers35](https://github.com/jmeyers35) | 📦 Experimental Temporal SDK that runs workflows written in Blood over gRPC. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/170) |
| **[Tokiobleeds](https://github.com/yuriharrison/Tokiobleeds)** | [@yuriharrison](https://github.com/yuriharrison) | 📦 Runs nonblocking TCP connections with individual deadlines and bounded parallel jobs. | ✅ |

### 🎬 Audio and video

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[arteria](https://github.com/regueiroangel/arteria)** | [@regueiroangel](https://github.com/regueiroangel) | 💻 Renders motion graphics from a JSON scene to an MP4 file, without a browser. | ✅ |
| **[blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp)** | [@ayayaQ](https://github.com/ayayaQ) | 💻 MCP server to arrange and mix songs in FL Studio on Apple Silicon. | ✅ |
| **[blood-orng](https://github.com/JalopyMusic/blood-orng)** | [@JalopyMusic](https://github.com/JalopyMusic) | 💻 Builds VST3 effects and instruments for music programs, and checks that their knobs come back after reopening. | ✅ |
| **[bloodbond](https://github.com/irlserver/bloodbond)** | [@irlserver](https://github.com/irlserver) | 💻 Spreads an SRT video stream over several network links, as a rewrite of srtla_send. | ✅ |
| **[bloodline](https://github.com/evalexpr/bloodline)** | [@evalexpr](https://github.com/evalexpr) | 💻 Replays the history of a Git repository as an animation, as a rewrite of Gource. | ➖ |
| **[blotion](https://github.com/OxFrancesco/blotion)** | [@OxFrancesco](https://github.com/OxFrancesco) | 💻 Makes videos with code, as an unofficial port of Remotion that needs no browser or graphics card. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/24) |
| **[cinema](https://github.com/AksharP5/cinema)** | [@AksharP5](https://github.com/AksharP5) | 💻 Records a web app as layers, to change its camera, theme and text afterwards. | ✅ |
| **[interstellar-fm-cli](https://github.com/andyklimczak/interstellar-fm-cli)** | [@andyklimczak](https://github.com/andyklimczak) | 💻 Internet radio player for the terminal, with search, favorites and history. | ✅ |
| **[lens](https://github.com/AksharP5/lens)** | [@AksharP5](https://github.com/AksharP5) | 💻 Turns a short Playwright script into a demo video, with zooms, pointer and captions. | ✅ |
| **[rebound](https://github.com/kkondaurov/rebound)** | [@kkondaurov](https://github.com/kkondaurov) | 💻 Browser synthesizer where bouncing balls pluck strings, with matching Blood and Rust engines to compare. | ✅ |
| **[seal](https://github.com/sxndmxn/seal)** | [@sxndmxn](https://github.com/sxndmxn) | 💻 Turns a word into sound and a pattern of grains on a vibrating plate, in the browser. | ✅ |
| **[soglia](https://github.com/tedin7/soglia)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood zero-I/O speech activity gate, pre-roll PCM ring buffer, and fuzzy Italian/English wake-word matcher. | ✅ |
| **[the-last-elevator](https://github.com/Adolanium/the-last-elevator)** | [@Adolanium](https://github.com/Adolanium) | 💻 Forty-five second film whose frames are all computed by a path tracer. | ✅ |
| **[vial](https://github.com/bentsignal/vial)** | [@bentsignal](https://github.com/bentsignal) | 💻 Records games or the desktop on Windows 11, and saves the last minutes with a hotkey. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/263) |

### 📟 Command line

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[aorte](https://github.com/elcoosp/aorte)** | [@elcoosp](https://github.com/elcoosp) | 📦 CLI experience layer for Blood: man pages, shell completions, config provenance and a zero-allocation argv scanner. | ✅ |
| **[apexkb-blood](https://github.com/estridell/apexkb-blood)** | [@estridell](https://github.com/estridell) | 💻 Controls SteelSeries Apex keyboards on Linux, from key colors to the OLED screen. | ✅ |
| **[baoc](https://github.com/WillCraig/baoc)** | [@WillCraig](https://github.com/WillCraig) | 💻 Early client for Advent of Code, a reimplementation of aoc-cli. | ✅ |
| **[bcloc](https://github.com/caspiano/blood-cloc)** | [@caspiano](https://github.com/caspiano) | 💻 Counts code, comments and blank lines by language. | ✅ |
| **[bdupes](https://github.com/gonzalogjuka/bdupes)** | [@gonzalogjuka](https://github.com/gonzalogjuka) | 💻 Finds files with the same content on Windows, without changing or deleting anything. | ➖ |
| **[bleedhix](https://github.com/kulmicas/bleedhix)** | [@kulmicas](https://github.com/kulmicas) | 💻 Modal text editor for the terminal, with Helix-style keys. | ✅ |
| **[bless](https://github.com/hyein-cbio/bless)** | [@hyein-cbio](https://github.com/hyein-cbio) | 💻 Terminal pager for plain text and BGZF-compressed files. | ✅ |
| **[blood-adb-client](https://github.com/milesegan/blood-adb-client)** | [@milesegan](https://github.com/milesegan) | 💻 Android Debug Bridge client and library, ported from adb_client. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/264) |
| **[blood-pressure](https://github.com/fedeya/blood-pressure)** | [@fedeya](https://github.com/fedeya) | 💻 Shows the CPU load of a Mac or a process as a heart monitor. | ➖ |
| **[blood-transfusion](https://github.com/robzilla1738/blood-transfusion)** | [@robzilla1738](https://github.com/robzilla1738) | 💻 Sends encrypted files to another computer with a short code, compatible with magic-wormhole. | ✅ |
| **[bloodcat](https://github.com/jezzerstudio/bloodcat)** | [@jezzerstudio](https://github.com/jezzerstudio) | 💻 Prints files with line numbers and syntax highlighting, a small bat clone. | ✅ |
| **[bloodChef](https://github.com/slfg/bloodChef)** | [@slfg](https://github.com/slfg) | 💻 Decodes, converts and analyzes data for reverse engineering and forensics, inspired by CyberChef. | ✅ |
| **[blooddu](https://github.com/jezzerstudio/blooddu)** | [@jezzerstudio](https://github.com/jezzerstudio) | 💻 Shows disk usage by folder with a visual bar, sorted largest first, a small dust clone. | ✅ |
| **[bloodfind](https://github.com/jezzerstudio/bloodfind)** | [@jezzerstudio](https://github.com/jezzerstudio) | 💻 Finds files by name recursively, a small fd clone that skips .git and filters by extension and type. | ✅ |
| **[bloodgrep](https://github.com/jezzerstudio/bloodgrep)** | [@jezzerstudio](https://github.com/jezzerstudio) | 💻 Searches files for a pattern recursively, a small ripgrep clone with SIMD literal search and a regex subset. | ✅ |
| **[bloodground](https://github.com/praveenperera/bloodground)** | [@praveenperera](https://github.com/praveenperera) | 💻 Five small programs, including a graph auditor, a speaker diff for RTTM files and a Markdown indexer. | ✅ |
| **[bloodjq](https://github.com/jezzerstudio/bloodjq)** | [@jezzerstudio](https://github.com/jezzerstudio) | 💻 Queries and pretty-prints JSON from the terminal, a small jq clone. | ✅ |
| **[bloodkit](https://github.com/ilyasakin/bloodkit)** | [@ilyasakin](https://github.com/ilyasakin) | 💻 Sandboxed virtual Bash shell and in-memory VFS in pure Blood with native CLI, C ABI and zero-import WebAssembly. | ✅ |
| **[BloodLog](https://github.com/0xkernveil/BloodLog)** | [@0xkernveil](https://github.com/0xkernveil) | 💻 Detects and correlates events in local logs of many formats, with Sigma rules. | ✅ |
| **[bloodpdf](https://github.com/ilyasakin/bloodpdf)** | [@ilyasakin](https://github.com/ilyasakin) | 💻 HTML5 and CSS3 Paged Media to PDF 1.7 engine with TrueType UTF-8 subsetting, inline SVG, native CLI, zero-import WebAssembly, and npm, PyPI, NuGet, and Homebrew packages. | ✅ |
| **[bloodrun](https://github.com/nashgc/bloodrun)** | [@nashgc](https://github.com/nashgc) | 💻 Shows every Linux autostart entry in one table, from desktop apps and systemd to cron and Docker. | ✅ |
| **[bloodwc](https://github.com/jezzerstudio/bloodwc)** | [@jezzerstudio](https://github.com/jezzerstudio) | 💻 Counts code, comment and blank lines by language, a small tokei clone. | ✅ |
| **[boodle](https://github.com/crqch/boodle)** | [@crqch](https://github.com/crqch) | 💻 Client for the Moodle learning platform, ported from Noodle. | ✅ |
| **[bport](https://github.com/gonzalogjuka/bport)** | [@gonzalogjuka](https://github.com/gonzalogjuka) | 💻 Shows which program is using a port on Windows, and closes it after asking. | ➖ |
| **[brsync](https://github.com/isturiz/brsync)** | [@isturiz](https://github.com/isturiz) | 💻 Early port of rsync that speaks its wire protocol, so the other end can be stock rsync. | ✅ |
| **[bshrink](https://github.com/gonzalogjuka/bshrink)** | [@gonzalogjuka](https://github.com/gonzalogjuka) | 💻 Makes a folder of JPEG photos take less space on Windows, without touching the originals. | ➖ |
| **[bsort](https://github.com/smrdotgg/bsort)** | [@smrdotgg](https://github.com/smrdotgg) | 💻 Rewrite of GNU sort with the same options and output. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/83) |
| **[bsv](https://github.com/smrdotgg/bsv)** | [@smrdotgg](https://github.com/smrdotgg) | 💻 Rewrite of xsv, to query and transform CSV files, with the same commands and output. | ✅ |
| **[btree](https://github.com/ishaan-jindal/btree)** | [@ishaan-jindal](https://github.com/ishaan-jindal) | 💻 Prints directory trees, a rewrite of GNU tree in pure Blood. | ✅ |
| **[bwho](https://github.com/gonzalogjuka/bwho)** | [@gonzalogjuka](https://github.com/gonzalogjuka) | 💻 Shows which program is using a file or folder on Windows, and closes it after asking. | ➖ |
| **[cadaver](https://github.com/Archee-Studio/cadaver)** | [@Archee-Studio](https://github.com/Archee-Studio) | 💻 Headless CAD CLI for agents that reads, edits, converts and renders DWG and DXF files. | ✅ |
| **[ccsync](https://github.com/aoprisan/ccsync)** | [@aoprisan](https://github.com/aoprisan) | 💻 Syncs and backs up Claude Code state across machines, with git sync, profiles, a TUI and archives that use unaudited cryptography. | ✅ |
| **[clotwall](https://github.com/tedin7/clotwall)** | [@tedin7](https://github.com/tedin7) | 💻 Linux intrusion-prevention daemon with a linear-time DFA matcher and atomic kernel nftables sets. | ✅ |
| **[coldblood](https://github.com/0motionguy/coldblood)** | [@0motionguy](https://github.com/0motionguy) | 💻 Turns web pages, PDFs and Office files into Markdown and crawls websites; its engines are Blood, built to WebAssembly. | ✅ |
| **[eda](https://github.com/ashaney/eda)** | [@ashaney](https://github.com/ashaney) | 💻 Three-pane file manager with previews and Git support. | ✅ |
| **[envbro](https://github.com/nicolasLuduena/envbro)** | [@nicolasLuduena](https://github.com/nicolasLuduena) | 💻 Encrypted local vault for development keys that can inject them into commands, with unaudited cryptography. | ✅ |
| **[FelineStateMachine/bsed](https://github.com/FelineStateMachine/bsed)** | [@FelineStateMachine](https://github.com/FelineStateMachine) | 💻 Streaming sed that follows POSIX, with modes for GNU and macOS scripts. | ✅ |
| **[hemo](https://github.com/G9Pedro/hemo)** | [@G9Pedro](https://github.com/G9Pedro) | 💻 Small Windows tools to edit files, take screenshots and inspect processes. | ✅ |
| **[pdfblood](https://github.com/ohernandezdev/pdfblood)** | [@ohernandezdev](https://github.com/ohernandezdev) | 💻 Reads, edits and fills PDFs from the command line or Python: Markdown with tables, CSV and JSON, merge, split, rotate, images and forms. | ✅ |
| **[polso](https://github.com/tedin7/polso)** | [@tedin7](https://github.com/tedin7) | 💻 Interactive Linux process viewer in the spirit of htop, built on Blood's terminal package. | ✅ |
| **[Pulse](https://github.com/ANSHSINGH050404/Pulse)** | [@ANSHSINGH050404](https://github.com/ANSHSINGH050404) | 💻 System monitor for Linux, with CPU, memory, network, GPU and processes. | ✅ |
| **[sennctl](https://github.com/binoverfl0w/sennctl)** | [@binoverfl0w](https://github.com/binoverfl0w) | 💻 Unofficial Linux control of Sennheiser MOMENTUM 5 headphones, from noise control to equalizer. | ✅ |
| **[sheepit-cli](https://github.com/Microck/sheepit-cli)** | [@Microck](https://github.com/Microck) | 💻 Unofficial client for the SheepIt render farm, to render Blender frames and submit projects. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/84) |
| **[smrdotgg/bdiff](https://github.com/smrdotgg/bdiff)** | [@smrdotgg](https://github.com/smrdotgg) | 💻 Rewrite of GNU diff with the same options and output formats. | ✅ |
| **[smrdotgg/bsed](https://github.com/smrdotgg/bsed)** | [@smrdotgg](https://github.com/smrdotgg) | 💻 Rewrite of GNU sed 4.9 with the same options and output. | ✅ |
| **[sonda](https://github.com/tedin7/sonda)** | [@tedin7](https://github.com/tedin7) | 💻 Multi-protocol healthcheck prober CLI and daemon for HTTP, TCP, Redis, PostgreSQL, and MongoDB. | ✅ |
| **[ttb59](https://github.com/nathabonfim59/ttb59)** | [@nathabonfim59](https://github.com/nathabonfim59) | 💻 Early terminal workbench whose shells keep running when its window closes. | ✅ |
| **[undermind](https://github.com/eznix86/undermind)** | [@eznix86](https://github.com/eznix86) | 💻 Process manager that runs a Procfile and cron jobs, and reaps zombies as PID 1 in containers. | ✅ |
| **[zoxblood](https://github.com/isturiz/zoxblood)** | [@isturiz](https://github.com/isturiz) | 💻 Jumps to the directories you use most, a port of zoxide that shares its database and understands typos. | ✅ |

### 💾 Databases

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[blood-mssql](https://github.com/culpritsql/blood-mssql)** | [@culpritsql](https://github.com/culpritsql) | 📦 SQL Server driver with streaming queries and bulk copy over TDS 8.0 using Blood’s unaudited TLS library. | ✅ |
| **[BloodDB](https://github.com/0xkernveil/BloodDB)** | [@0xkernveil](https://github.com/0xkernveil) | 💻 Embedded single-file database with versions, branches, diffs and merges. | ✅ |
| **[bson](https://github.com/infinitytmbots/bson.blood)** | [@infinitytmbots](https://github.com/infinitytmbots) | 📦 BSON and MongoDB Extended JSON. | ✅ |
| **[clot](https://github.com/elcoosp/clot)** | [@elcoosp](https://github.com/elcoosp) | 📦 Struct-first ORM for Blood with typed SQLite entities, batched relations and never-drop migrations. | ✅ |
| **[iceblood](https://github.com/nicosuave/iceblood)** | [@nicosuave](https://github.com/nicosuave) | 💻 An analytical SQL query engine for Apache Iceberg tables on object storage, written in pure Blood. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/198) |
| **[linq](https://github.com/dzmitrys-dev/linq-blood-lang)** | [@dzmitrys-dev](https://github.com/dzmitrys-dev) | 📦 Pre-alpha query library with C# LINQ-style operators over lists and streams, and a typed SQL builder for SQLite and PostgreSQL. | ✅ |
| **[mongo](https://github.com/infinitytmbots/mongo.blood)** | [@infinitytmbots](https://github.com/infinitytmbots) | 📦 A MongoDB client for Blood Lang. | ✅ |
| **[pgcblock](https://github.com/tedin7/pgcblock)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood columnar ZSTD micro-block codec (BCBLK2) for PostgreSQL STORAGE EXTERNAL slicing and 128-bit BLAKE3 multiset hashing. | ✅ |
| **[slaughter](https://github.com/oorestisime/slaughterhouse)** | [@oorestisime](https://github.com/oorestisime) | 💻 ClickHouse client for the terminal, with live server monitoring and query diagnosis, built on a native-protocol library in the same repository. | ✅ |
| **[tardigrade](https://github.com/tedin7/tardigrade)** | [@tedin7](https://github.com/tedin7) | 💻 Read-only SSH slow-query and slow-page monitor for PostgreSQL, ClickHouse, MongoDB, and Redis. | ✅ |

### 🧪 Demos and experiments

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[25-states](https://github.com/RVYNP/25-states)** | [@RVYNP](https://github.com/RVYNP) | 💻 Interactive view of US election results, with states as stickers that you can throw. | ✅ |
| **[blood-clot](https://github.com/ChandlerBaskins/blood-clot)** | [@ChandlerBaskins](https://github.com/ChandlerBaskins) | 💻 Proof of an Angular-like component model with signals, compiled to WebAssembly. | ✅ |
| **[blood-gpu-lexer](https://github.com/celeroncoder/blood-gpu-lexer)** | [@celeroncoder](https://github.com/celeroncoder) | 💻 Experimental port of the gpu-lexer WebGPU syntax lexer. | ✅ |
| **[blood-os](https://github.com/jrcichra/blood-os)** | [@jrcichra](https://github.com/jrcichra) | 💻 Small operating system for QEMU, with a shell, a desktop and its own network stack. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/52) |
| **[claude-clot-engine](https://github.com/TeodorVecerdi/claude-clot-engine)** | [@TeodorVecerdi](https://github.com/TeodorVecerdi) | 💻 Small 3D engine and scene editor that run in the browser without a GPU. | ✅ |
| **[first-blood](https://github.com/southpolesteve/first-blood)** | [@southpolesteve](https://github.com/southpolesteve) | 💻 Example of Blood compiled to WebAssembly and running on Cloudflare Workers, with a live demo. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/25) |
| **[hemocharts](https://github.com/fcaravaca/hemocharts)** | [@fcaravaca](https://github.com/fcaravaca) | 📦 Experimental zero-dependency charting library with 28 chart types, spatial hit-testing, themes, SVG output and a WebAssembly playground. | ✅ |
| **[mandelblood](https://github.com/fbehrens/mandelblood)** | [@fbehrens](https://github.com/fbehrens) | 💻 Deep-zoom Mandelbrot explorer for the browser, with arbitrary-precision math in WebAssembly. | ✅ |
| **[php-blood](https://github.com/artisan-build/php-blood)** | [@artisan-build](https://github.com/artisan-build) | 💻 Experiment that reproduces the PHP 8.5 value model and runs a small subset of PHP. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/119) |

### 🎨 Desktop apps

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[blood-calculator](https://github.com/pedrohvsouza/blood-calculator)** | [@pedrohvsouza](https://github.com/pedrohvsouza) | 💻 Rewrite of GNOME Calculator for Wayland, with the same modes and shortcuts. | ➖ |
| **[blood-menubar](https://github.com/lucilu1320/blood-menubar)** | [@lucilu1320](https://github.com/lucilu1320) | 📦 Makes menu bar and tray apps for macOS, Windows and Linux, with menus, notifications and windows. | ✅ |
| **[bloodfin](https://github.com/yannkb/bloodfin)** | [@yannkb](https://github.com/yannkb) | 💻 Unofficial macOS client for Jellyfin media servers. | ➖ |
| **[bloodliner](https://github.com/saiashirwad/bloodliner)** | [@saiashirwad](https://github.com/saiashirwad) | 💻 Outliner for Mac that keeps notes as Markdown files. | ➖ |
| **[bloodshell](https://github.com/0x7C2f/bloodshell)** | [@0x7C2f](https://github.com/0x7C2f) | 💻 Native terminal emulator for Wayland and Xorg with toggleable wgpu and wl_shm backends. | ➖ |
| **[Bloodsnap](https://github.com/navinor/bloodsnap)** | [@navinor](https://github.com/navinor) | 💻 Takes and marks up screenshots and records the screen on Windows, with experimental macOS and Linux builds. | ➖ |
| **[BloodTray](https://github.com/PranshuBasak/BloodTray)** | [@PranshuBasak](https://github.com/PranshuBasak) | 💻 103 small tools for images, video, audio, text, the screen and the phone behind one icon in the Windows tray, rewritten from QUANT. | ➖ |
| **[BloodyRAR](https://github.com/t12lve/BloodyRAR)** | [@t12lve](https://github.com/t12lve) | 💻 Archive manager for Windows that opens and extracts ZIP, RAR, 7Z and TAR files. | ✅ |
| **[bwl](https://github.com/ribelo/bwl)** | [@ribelo](https://github.com/ribelo) | 📦 Wayland wire protocol, XML code generator, compositor core and client library in Blood without libwayland. | ➖ |
| **[cartan](https://github.com/adokce/cartan)** | [@adokce](https://github.com/adokce) | 💻 Shows how a driver of your size fits in a car, in 3D in the browser. | ✅ |
| **[CatsCompagnon](https://github.com/zHaytam/CatsCompagnon)** | [@zHaytam](https://github.com/zHaytam) | 💻 Two pixel-art cats that live on the Windows 11 taskbar. | ✅ |
| **[Chum](https://github.com/xxxoooxoxo/Chum)** | [@xxxoooxoxo](https://github.com/xxxoooxoxo) | 💻 Small Markdown notes window that floats over other macOS apps. | ➖ |
| **[diskpulse](https://github.com/ngutman/diskpulse)** | [@ngutman](https://github.com/ngutman) | 💻 Shows what is filling the disk of a Mac, in real time. | ➖ |
| **[drip](https://github.com/kriai/drip)** | [@kriai](https://github.com/kriai) | 💻 Push-to-talk dictation for macOS that types what you say at the cursor. | ➖ |
| **[duxkie](https://tangled.org/gvolpe.com/duxkie)** | [Gabriel Volpe](https://gvolpe.com) | 💻 Dux Shell plugin that mounts, unlocks and ejects removable drives, with a daemon written in Blood. | ➖ |
| **[Glimpse](https://github.com/ExtraBinoss/Glimpse)** | [@ExtraBinoss](https://github.com/ExtraBinoss) | 💻 File previewer for GNOME Files, for documents, videos and 3D models. | ➖ |
| **[Mochi](https://github.com/hatif03/mochi)** | [@hatif03](https://github.com/hatif03) | 💻 Free, offline push-to-talk dictation app for Windows, macOS and Linux, written in Blood on Telegram's TinyASR speech models. | ➖ |
| **[napkin](https://github.com/inxilpro/napkin)** | [@inxilpro](https://github.com/inxilpro) | 💻 Notepad calculator for macOS that answers math typed in plain words. | ✅ |
| **[omashop](https://github.com/ferdousbhai/omashop)** | [@ferdousbhai](https://github.com/ferdousbhai) | 💻 Native shopping app and CLI for Linux (Vulkan) and macOS (Metal) with curated animal-free picks, clipboard visual search across Shopify Global Catalog, and local price-drop alerts. | ➖ |
| **[opah](https://github.com/regueiroangel/opah)** | [@regueiroangel](https://github.com/regueiroangel) | 💻 File manager with previews and tags, ported from rustyfiles. | ✅ |
| **[pake-blood](https://github.com/AkashPriyadarshii/pake-blood)** | [@AkashPriyadarshii](https://github.com/AkashPriyadarshii) | 💻 Turns a web page into a small Windows 11 desktop app that uses WebView2 and can be suspended in the tray. | ➖ |
| **[pdfeditor-macos](https://github.com/danxvv/pdfeditor-macos)** | [@danxvv](https://github.com/danxvv) | 💻 Edits, adds, moves and deletes the text of PDF files on a Mac. | ➖ |
| **[pipedown](https://github.com/saeedvaziry/pipedown)** | [@saeedvaziry](https://github.com/saeedvaziry) | 💻 Mutes every microphone of a Mac when you squeeze the stem of your AirPods. | ✅ |
| **[Platelet](https://github.com/markshenouda/Platelet)** | [@markshenouda](https://github.com/markshenouda) | 💻 Controls a Mac by voice, with local speech recognition and planning. | ➖ |
| **[transfuse](https://github.com/atlesque/transfuse)** | [@atlesque](https://github.com/atlesque) | 💻 Converts images, data and other files locally, in the browser, as an app or on the command line. | ✅ |
| **[vamprland](https://github.com/lutvzn/vamprland)** | [@lutvzn](https://github.com/lutvzn) | 💻 Wayland compositor that places windows in columns on a scrolling strip. | ✅ |
| **[vixen](https://github.com/adonm/vixen)** | [@adonm](https://github.com/adonm) | 💻 Minimal web browser with its own HTML, CSS and JavaScript engines. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/265) |
| **[whats-filling-my-mac](https://github.com/shivkodam/whats-filling-my-mac)** | [@shivkodam](https://github.com/shivkodam) | 💻 Shows what's filling up your Mac, explained in plain words, and can't delete anything. | ➖ |

### 🔧 Developer tools

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[bleet](https://github.com/maria-rcks/bleet)** | [@maria-rcks](https://github.com/maria-rcks) | 💻 Early tool that runs a job on whichever of your machines has room. | ✅ |
| **[Bloath](https://github.com/komplexkonjugat/bloath)** | [@komplexkonjugat](https://github.com/komplexkonjugat) | 💻 Formal contract and equivalence verifier for Blood with a 620-line pure-Blood proof kernel, pure-Blood machine-code validation, and independent Lean 4 soundness proofs. | ➖ |
| **[blood-actionlint](https://github.com/yuseferi/blood-actionlint)** | [@yuseferi](https://github.com/yuseferi) | 💻 Checks GitHub Actions workflow files, with actionlint's messages. | ✅ |
| **[blood-flake](https://github.com/itsethandev/blood-flake)** | [@itsethandev](https://github.com/itsethandev) | 💻 Nix flake that packages the Blood compiler and standard library for x86-64 Linux. | ➖ |
| **[blood-hadolint](https://github.com/yuseferi/blood-hadolint)** | [@yuseferi](https://github.com/yuseferi) | 💻 Finds common mistakes in Dockerfiles, using hadolint's rule codes. | ✅ |
| **[blood-jmeter-poc](https://github.com/QAInsights/blood-jmeter-poc)** | [@QAInsights](https://github.com/QAInsights) | 💻 Proof of concept that runs Apache JMeter load-test plans and writes JTL results. | ✅ |
| **[blood-load](https://github.com/yuseferi/blood-load)** | [@yuseferi](https://github.com/yuseferi) | 💻 Load-tests an HTTP server and reports requests per second, latency percentiles and errors. | ✅ |
| **[blood-repl](https://github.com/MoviaQ/blood-repl)** | [@MoviaQ](https://github.com/MoviaQ) | 💻 Interactive REPL for Blood that evaluates expressions, lets and top-level items through `blood run`. | ➖ |
| **[blood-repocheck](https://github.com/yuseferi/blood-repocheck)** | [@yuseferi](https://github.com/yuseferi) | 💻 Checks workflows, Dockerfiles and Markdown links of a repository in one run. | ✅ |
| **[blood-testcontainers](https://github.com/jamesward/blood-testcontainers)** | [@jamesward](https://github.com/jamesward) | 📦 Starts Docker containers for tests, waits until they are ready and removes them afterwards. | ✅ |
| **[blood-touch-id](https://github.com/burakbuilds/blood-touch-id)** | [@burakbuilds](https://github.com/burakbuilds) | 📦 Asks for Touch ID in macOS programs. | ➖ |
| **[blood-views](https://github.com/ericfode/blood-views)** | [@ericfode](https://github.com/ericfode) | 📦 Keeps views over changing data up to date, by updating only the rows that depend on a change. | ✅ |
| **[blood-watchexec](https://github.com/yuseferi/blood-watchexec)** | [@yuseferi](https://github.com/yuseferi) | 💻 Runs a command again whenever files change, and restarts servers. | ✅ |
| **[bloodbank](https://github.com/consolelabs/bloodbank)** | [@consolelabs](https://github.com/consolelabs) | 💻 Finds Blood libraries on GitHub, and checks that they install and compile. | ✅ |
| **[bloodver](https://github.com/wezter96/bloodver)** | [@wezter96](https://github.com/wezter96) | 💻 Alpha npm-style semantic versions and ranges for Node.js, with a WebAssembly core. | ✅ |
| **[bloodywasm](https://github.com/ilyasakin/bloodywasm)** | [@ilyasakin](https://github.com/ilyasakin) | 📦 Pure-Blood WebAssembly 1.0 and WASI Preview 1 runtime with native CLI, C ABI and zero-import Wasm-in-Wasm. | ✅ |
| **[bloodywasm-optimizer](https://github.com/ilyasakin/bloodywasm-optimizer)** | [@ilyasakin](https://github.com/ilyasakin) | 💻 Pure-Blood WebAssembly binary optimizer with a wasm-opt-compatible native CLI, self-hosting zero-import WebAssembly build, and npm, PyPI, NuGet, and Homebrew packages. | ✅ |
| **[blu](https://github.com/cortesi/blu)** | [@cortesi](https://github.com/cortesi) | 📦 An embeddable Luau runtime written in Blood, with a type checker, bytecode compiler and virtual machine. | ➖ |
| **[blud](https://github.com/2na3k/blud)** | [@2na3k](https://github.com/2na3k) | 💻 Language server for Blood, with clients for VS Code, Zed and Neovim. | ✅ |
| **[bpip](https://github.com/tryalan-ai/bpip)** | [@tryalan-ai](https://github.com/tryalan-ai) | 💻 Reimplementation of pip that installs Python packages. | ➖ |
| **[BReview](https://github.com/raheelriax/breview)** | [@raheelriax](https://github.com/raheelriax) | 💻 Mac app for reviewing GitHub pull requests, with notes from your own coding agent on the lines of the diff. | ➖ |
| **[buildpack-blood](https://github.com/jamesward/buildpack-blood)** | [@jamesward](https://github.com/jamesward) | 💻 Heroku buildpack that compiles Blood apps and deploys only the executable. | ➖ |
| **[capsula](https://github.com/tedin7/capsula)** | [@tedin7](https://github.com/tedin7) | 📦 Linux mount-namespace enclosures, irreversible capability drop, privilege switching, and clean execve bindings. | ✅ |
| **[carapace](https://github.com/tedin7/carapace)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood static inspector for Android APK, Binary XML (AXML), and DEX headers with zero FFI. | ✅ |
| **[cicatrix](https://github.com/elcoosp/cicatrix)** | [@elcoosp](https://github.com/elcoosp) | 📦 Incremental computation engine for Blood: memoized queries, dependency scars, red-green validation and early cutoff. | ✅ |
| **[coag](https://github.com/elcoosp/coag)** | [@elcoosp](https://github.com/elcoosp) | 📦 Campaign engine for Blood's property-testing and fuzzing stack: persistent corpus, parallel coverage-guided runs and replayable witnesses. | ✅ |
| **[curdle](https://github.com/RefuseOdd/curdle)** | [@RefuseOdd](https://github.com/RefuseOdd) | 💻 Release obfuscator and LLVM IR bytecode VM for Blood that hides private names, strings, control flow, and source paths without editing original `.blood` files. | ✅ |
| **[dockerfile](https://github.com/yuseferi/blood-contrib)** | [@yuseferi](https://github.com/yuseferi) | 📦 Reads Dockerfiles into their instructions. | ✅ |
| **[fleam](https://github.com/regueiroangel/fleam)** | [@regueiroangel](https://github.com/regueiroangel) | 💻 Makes SVG files smaller, as a port of the default preset of SVGO. | ✅ |
| **[hemadoc](https://github.com/rbobillot/hemadoc)** | [@rbobillot](https://github.com/rbobillot) | 💻 Makes documentation sites from READMEs and code, with snippets linked to their source. | ✅ |
| **[midollo](https://github.com/tedin7/midollo)** | [@tedin7](https://github.com/tedin7) | 💻 Freestanding AArch64 Blood subsystems for Linux vmlinux and a compile-time kernel verification SDK. | ➖ |
| **[Onik97/blood-transfusion](https://github.com/Onik97/blood-transfusion)** | [@Onik97](https://github.com/Onik97) | 💻 Experiment that builds Blood programs for Windows and macOS from Linux, with Zig as the linker. | ✅ |
| **[parity](https://github.com/tedin7/parity)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood component-by-component visual and design-token parity comparator with contact sheets and audit reports. | ✅ |
| **[pharos](https://github.com/tedin7/pharos)** | [@tedin7](https://github.com/tedin7) | 💻 Single-binary web performance, accessibility, and SEO auditor with a Lantern DAG simulator and WebAssembly core. | ✅ |
| **[snippets](https://github.com/lamg/snippets)** | [@lamg](https://github.com/lamg) | 💻 Language server that completes code snippets, made for Helix. | ✅ |
| **[stagehand](https://github.com/dass-blood/stagehand)** | [@dass-blood](https://github.com/dass-blood) | 💻 Headless semantic UI automation library and replay CLI for Blood pkg/ui apps through the accessibility tree. | ✅ |
| **[stark-blood](https://github.com/starkwm/stark-blood)** | [@starkwm](https://github.com/starkwm) | 📦 Libraries for macOS system services, such as global hotkeys and application changes. | ➖ |
| **[tfscan](https://github.com/shramanb113/tfscan-blood)** | [@shramanb113](https://github.com/shramanb113) | 💻 Scans AWS Terraform with 375 checks ported from checkov, and cannot use the network. | ✅ |
| **[thrombin](https://github.com/elcoosp/thrombin)** | [@elcoosp](https://github.com/elcoosp) | 📦 Typed errors and diagnostics for Blood: derive once, render terminal, JSON, logs and CI. | ✅ |
| **[valet](https://github.com/tedin7/valet)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood Google Colab GPU/TPU runtime allocator and assignment-reconciliation state machine. | ✅ |
| **[violet-blood](https://github.com/third774/violet-blood)** | [@third774](https://github.com/third774) | 📦 Experimental SDK for writing small native VioletOS apps. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/26) |
| **[wes/bloodbank](https://github.com/wes/bloodbank)** | [@wes](https://github.com/wes) | 💻 Indexes every public package manifest on GitHub, and serves a site with capability badges and generated API docs. | ✅ |

### 🎮 Games

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[birds-rally](https://github.com/TimothyMeadows/birds-rally)** | [@TimothyMeadows](https://github.com/TimothyMeadows) | 💻 Top-down combat racing game for one to six players, for Windows and Linux. | ➖ |
| **[blood-of-duty](https://github.com/nearbycoder/blood-of-duty)** | [@nearbycoder](https://github.com/nearbycoder) | 💻 Five-a-side first-person shooter for the browser, drawn with WebGPU. | ✅ |
| **[blood-patch-six](https://github.com/zhabinskiy/blood-patch-six)** | [@zhabinskiy](https://github.com/zhabinskiy) | 💻 Small 3D browser game where you plug cables to build up music. | ✅ |
| **[blood2d](https://github.com/sapatevaibhav/blood2D)** | [@sapatevaibhav](https://github.com/sapatevaibhav) | 📦 Code-first 2D game framework for Android with Aseprite decoding, sprite batching, SDF text, saves, Vulkan/GLES 3.0 rendering, and AAudio sound. | ✅ |
| **[bloodcraft](https://github.com/nearbycoder/bloodcraft)** | [@nearbycoder](https://github.com/nearbycoder) | 💻 Sandbox game made of blocks, alone or with friends, with plugins. | ➖ |
| **[blooddoom](https://github.com/ilyasakin/blooddoom)** | [@ilyasakin](https://github.com/ilyasakin) | 💻 DOOM .wad engine in pure Blood targeting native ANSI terminals and 294 KB zero-import WebAssembly. | ✅ |
| **[bloodengine](https://github.com/4cecoder/bloodengine)** | [@4cecoder](https://github.com/4cecoder) | 💻 3D game engine with rollback netcode, physics, cloth and crowds of animated people, and a seaside Rio town to walk around in. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/267) |
| **[bloodopolis](https://github.com/SuarezPM/bloodopolis)** | [@SuarezPM](https://github.com/SuarezPM) | 💻 City simulation ported from Micropolis, with a country of 1,000 live cities in one browser tab. | ✅ |
| **[bloodquake](https://github.com/ilyasakin/bloodquake)** | [@ilyasakin](https://github.com/ilyasakin) | 💻 Quake 1 BSP29 and MDL software renderer and engine in pure Blood targeting native ANSI terminals and zero-import WebAssembly. | ✅ |
| **[bloodsweeper](https://github.com/luiscleto/bloodsweeper)** | [@luiscleto](https://github.com/luiscleto) | 💻 Minesweeper with a no-guess assist, playable in the browser. | ✅ |
| **[bloody](https://github.com/devteapot/bloody)** | [@devteapot](https://github.com/devteapot) | 💻 Game engine for 2D, 3D, servers and the web, built on an entity component system. | ➖ |
| **[boom](https://github.com/pank-su/boom)** | [@pank-su](https://github.com/pank-su) | 💻 Alpha port of DOOM that runs the Freedoom campaigns, natively and in the browser. | ✅ |
| **[corpuscle](https://github.com/DECRUX9812/corpuscle)** | [@DECRUX9812](https://github.com/DECRUX9812) | 💻 3D action game in a capillary, and the blood drop toy that it comes from. | ✅ |
| **[gdblood](https://github.com/Den1zzDev/gdblood)** | [@Den1zzDev](https://github.com/Den1zzDev) | 📦 Proof-of-concept GDExtension bindings that connect Blood to Godot 4.8. | ✅ |
| **[hell-house](https://github.com/nearbycoder/hell-house)** | [@nearbycoder](https://github.com/nearbycoder) | 💻 First-person horror game for the browser, with flashing lights and loud noises. | ✅ |
| **[marrow](https://github.com/MarrowMC/marrow)** | [@MarrowMC](https://github.com/MarrowMC) | 💻 Minecraft mod loader that attaches to the unmodified game and runs sandboxed mods. | ➖ |
| **[only-blood](https://github.com/nearbycoder/only-blood)** | [@nearbycoder](https://github.com/nearbycoder) | 💻 Climbing game in a generated body that fills with blood, for the browser. | ✅ |
| **[playdate-blood](https://github.com/kubukoz/playdate-blood)** | [@kubukoz](https://github.com/kubukoz) | 📦 Library and build script to write games for the Playdate console. | ➖ |
| **[santa-vs-everybody](https://github.com/nathanqueme/santa-vs-everybody)** | [@nathanqueme](https://github.com/nathanqueme) | 💻 3D boxing game where Santa fights elves, a reindeer and two kids, playable in the browser. | ✅ |
| **[vein](https://github.com/michaelignat/vein)** | [@michaelignat](https://github.com/michaelignat) | 💻 Game engine for large 3D scenes, on Metal and Vulkan. | ➖ |

### ⚡ GPU

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[bgpu](https://github.com/Joseluk/bgpu)** | [@Joseluk](https://github.com/Joseluk) | 📦 Port of the wgpu graphics API, with a `webgpu.h` interface for other languages, drawing with Vulkan, Direct3D 12, Metal and OpenGL. | ➖ |
| **[blood-kernels](https://github.com/atbender/blood-kernels)** | [@atbender](https://github.com/atbender) | 📦 Writes NVIDIA GPU kernels in Blood, inspects their PTX and launches them with the CUDA driver API. | ✅ |
| **[blood-metal](https://github.com/0xZKnw/blood-metal)** | [@0xZKnw](https://github.com/0xZKnw) | 📦 Apple Metal compute bindings for Apple Silicon, with profiling. | ➖ |
| **[blood-webgl](https://github.com/yusakman/blood-webgl)** | [@yusakman](https://github.com/yusakman) | 📦 WebGL2 bindings for a Blood 3D scene, with a checked constant table and an in-VM record host that tests call sequences without a browser. | ✅ |
| **[bloodmagic](https://github.com/voidfab/bloodmagic)** | [@voidfab](https://github.com/voidfab) | 💻 Visual library for Apple Silicon, with Metal compute, text, effects and interface controls. | ➖ |
| **[bnaga](https://github.com/Joseluk/bgpu/tree/HEAD/pkg/bnaga)** | [@Joseluk](https://github.com/Joseluk) | 📦 Shader compiler ported from naga, to check and translate WGSL, SPIR-V, GLSL, HLSL and Metal. | ✅ |

### 📝 Markdown

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[blood-docx](https://github.com/aloki-alok/blood-docx)** | [@aloki-alok](https://github.com/aloki-alok) | 💻 Converts Word, Excel and PowerPoint files to Markdown and HTML, from the command line, Python, Node.js or the browser. | ✅ |
| **[blood-frontmatter](https://github.com/raythurman2386/blood-frontmatter)** | [@raythurman2386](https://github.com/raythurman2386) | 📦 Reads flat YAML-style frontmatter from notes. | ✅ |
| **[blood-lychee](https://github.com/yuseferi/blood-lychee)** | [@yuseferi](https://github.com/yuseferi) | 💻 Finds broken links between files and headings in Markdown, without using the network. | ✅ |
| **[bloody-mrkdwn](https://github.com/Mvrxel/bloody-mrkdwn)** | [@Mvrxel](https://github.com/Mvrxel) | 💻 CommonMark to HTML renderer that passes all the CommonMark 0.31.2 examples. | ✅ |
| **[muninn-vault-lint](https://github.com/raythurman2386/muninn-vault-lint)** | [@raythurman2386](https://github.com/raythurman2386) | 💻 Read-only linter that finds broken wikilinks, headings and block references in a Markdown vault. | ✅ |
| **[wikilink](https://github.com/raythurman2386/blood-wikilink)** | [@raythurman2386](https://github.com/raythurman2386) | 📦 Parses Obsidian-style wikilinks, headings and block references in Markdown. | ✅ |

### 📱 Mobile

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[chiaro](https://github.com/tedin7/chiaro)** | [@tedin7](https://github.com/tedin7) | 💻 Offline 99-language voice note transcriber and translator for Android built in Blood with phonema. | ➖ |
| **[ottagono](https://github.com/tedin7/ottagono)** | [@tedin7](https://github.com/tedin7) | 💻 Zero-Java Android GitHub client built in Blood with Material 3 theming, ETag caching, and unified diffs. | ➖ |
| **[rubrica](https://github.com/caionunespn/rubrica)** | [@caionunespn](https://github.com/caionunespn) | 💻 A component catalog for Blood Native, where each state of a component is a function in Blood that opens in the browser and on the phone. | ➖ |
| **[rubro](https://github.com/caionunespn/rubro)** | [@caionunespn](https://github.com/caionunespn) | 📦 UI components for Blood Native and blood-web that a command copies into your app, so you can edit them. | ➖ |

### 🔬 Science and geometry

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[bleeding-earcut](https://github.com/lassenordahl/bleeding-earcut)** | [@lassenordahl](https://github.com/lassenordahl) | 📦 Cuts flat and 3D polygons into triangles, holes included. | ✅ |
| **[blood-gltf](https://github.com/yusakman/blood-gltf)** | [@yusakman](https://github.com/yusakman) | 📦 Reads glTF 2.0 / GLB files into meshes, materials, nodes, skins and animation clips, with a vertex stream ready for a renderer. | ✅ |
| **[blood-map](https://github.com/chungjung-d/blood-map)** | [@chungjung-d](https://github.com/chungjung-d) | 💻 Draws maps from MapLibre styles on the CPU, as pictures or in a window, with labels, 3D buildings, terrain and a globe. | ✅ |
| **[blood-math3d](https://github.com/yusakman/blood-math3d)** | [@yusakman](https://github.com/yusakman) | 📦 Column-major matrices, vectors, quaternions and a spherical camera rig for 3D math, with no dependencies. | ✅ |
| **[bloodsheds](https://github.com/raythurman2386/bloodsheds)** | [@raythurman2386](https://github.com/raythurman2386) | 📦 Computes water flow, catchments and river networks from elevation data, as a port of pysheds. | ✅ |
| **[bloodvh](https://github.com/lassenordahl/bloodvh)** | [@lassenordahl](https://github.com/lassenordahl) | 📦 Raycasts, closest points and collision tests for triangle meshes. | ✅ |
| **[gyrase](https://github.com/zaydiscold/gyrase)** | [@zaydiscold](https://github.com/zaydiscold) | 💻 Searches, aligns, translates and cleans up DNA and protein files. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/273) |
| **[hematite](https://github.com/desboisGIT/hematite)** | [@desboisGIT](https://github.com/desboisGIT) | 📦 NumPy-style f32 and f64 arrays with views, broadcasting, statistics, linear algebra and matrix products. | ✅ |
| **[lastra](https://github.com/tedin7/lastra)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood DICOM Part 10 reader, window/level RGBA renderer, and PHI anonymizer with a WebAssembly target (not a medical device). | ✅ |
| **[monocle](https://github.com/tedin7/monocle)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood client and protocol library for Left to Solve, LTS Wiki, and its rare-diseases knowledge graph. | ✅ |
| **[pinch](https://github.com/tedin7/pinch)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood exact rational interval arithmetic, polynomial enclosure evaluation, and certified claim verification. | ✅ |
| **[rhumb-tiler](https://github.com/swork1/rhumb-tiler)** | [@swork1](https://github.com/swork1) | 💻 Early vector tile builder that writes points from GeoJSON and CSV to MBTiles. | ✅ |

### 🪟 User interface

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[serumui](https://github.com/rishabhx29/serumui)** | [@rishabhx29](https://github.com/rishabhx29) | 📦 Component library for Blood's native UI package, with 151 components, six palettes, shaders, a registry and a browser showcase. | ✅ |
| **[vetro](https://github.com/tedin7/vetro)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood SSR web design system with light/dark themes, XSS-safe HTML component helpers, and GuideSpec JSON-LD rendering. | ✅ |

### 🧰 Utilities

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[accento](https://github.com/tedin7/accento)** | [@tedin7](https://github.com/tedin7) | 📦 Normalizes Unicode text to NFD, and folds it for searches that ignore case and accents. | ✅ |
| **[argine](https://github.com/tedin7/argine)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood ALTCHA-compatible SHA-256 proof-of-work challenge generator, solver, and verifier with a WebAssembly target, using unaudited cryptography. | ✅ |
| **[blood-brotli](https://github.com/arch-fan/blood-brotli)** | [@arch-fan](https://github.com/arch-fan) | 📦 Brotli encoder with levels 0 to 11, streams and dictionaries, also usable as a C library. | ✅ |
| **[blutwurst](https://github.com/fnumatic/blutwurst)** | [@fnumatic](https://github.com/fnumatic) | 📦 Parses and writes KDL v2 documents. | ✅ |
| **[calco](https://github.com/tedin7/calco)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood parser and converter toolkit for DXF, STL, OBJ, DBF, and RTF formats with a WebAssembly target. | ✅ |
| **[ceralacca](https://github.com/tedin7/ceralacca)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood ASN.1 DER/BER parser, Base64/PEM codec, CMS/PKCS#7 (.p7m) unwrapper, and X.509 v3 structural inspector with a WebAssembly target. | ✅ |
| **[columns](https://github.com/Dava96/columns)** | [@Dava96](https://github.com/Dava96) | 📦 Derives structure-of-arrays collections from ordinary structs and lets you choose storage for each field. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/188) |
| **[fibrine](https://github.com/elcoosp/fibrine)** | [@elcoosp](https://github.com/elcoosp) | 📦 CRDT library for Blood (LWW/MV registers, OR-Set, PN-counter, RGA and Fugue text, undo, Merkle range sync) whose merge laws are proven in-language. | ✅ |
| **[glotte](https://github.com/elcoosp/glotte)** | [@elcoosp](https://github.com/elcoosp) | 📦 CLDR internationalization for Blood: MessageFormat 2, UCA collation and zero runtime parsing. | ✅ |
| **[humanize](https://github.com/infinitytmbots/humanize.blood)** | [@infinitytmbots](https://github.com/infinitytmbots) | 📦 Formats and parses human-readable numbers, sizes and durations, and displays relative times. | ✅ |
| **[libphonenumber.blood](https://github.com/distortriver/libphonenumber.blood)** | [@distortriver](https://github.com/distortriver) | 📦 Port of Google's libphonenumber that parses, validates and formats phone numbers of every country. | ✅ |
| **[libretto](https://github.com/tedin7/libretto)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood EPUB 2.0 and 3.0 builder, inspector, and Markdown-to-EPUB converter. | ✅ |
| **[netexpress](https://github.com/tedin7/netexpress)** | [@tedin7](https://github.com/tedin7) | 📦 Streaming European NeTEx rail timetable reader and GTFS writer in pure Blood. | ✅ |
| **[nldate](https://github.com/JellyPork/blood-nldate)** | [@JellyPork](https://github.com/JellyPork) | 📦 Finds dates, times and ranges in English and Spanish text. | ✅ |
| **[openhours-blood](https://github.com/chneau/openhours-blood)** | [@chneau](https://github.com/chneau) | 📦 Parses and queries a subset of the OpenStreetMap opening hours format. | ✅ |
| **[parla-blood](https://github.com/parlajs/parla-blood)** | [@parlajs](https://github.com/parlajs) | 📦 Experimental localized messages that are checked when the program compiles. | ✅ |
| **[pellicola](https://github.com/tedin7/pellicola)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood EXIF, IPTC, and XMP metadata reader and lossless stripper for JPEG, PNG, and WebP with a WebAssembly target. | ✅ |
| **[refine](https://github.com/Dava96/refine)** | [@Dava96](https://github.com/Dava96) | 📦 Packs struct fields into fewer bits using refinement types, fixed-length text and string patterns. | ✅ |
| **[striscia](https://github.com/tedin7/striscia)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood 1D barcode encoder for EAN-13, EAN-8, UPC-A, Code 128, and GS1-128 with SVG and bitmap output and a WebAssembly target. | ✅ |
| **[torchio](https://github.com/tedin7/torchio)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood PDF 1.7 vector writer, lossless MediaBox cropper, metadata stripper, and ToUnicode CMap decoder with a WebAssembly target. | ✅ |
| **[uap-blood](https://github.com/Siemko/uap-blood)** | [@Siemko](https://github.com/Siemko) | 📦 Detects browsers, operating systems and devices from user agent strings, as a port of uap-go. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/268) |
| **[uuid](https://github.com/superintelligenceco/uuid)** | [@superintelligenceco](https://github.com/superintelligenceco) | 📦 Zero-allocation RFC 9562 UUID (v4/v5/v7), ULID, and NanoID library for Blood. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/28) |

### 🛒 Web

| Project | Author | What it does | Status |
|---|---|---|:---:|
| **[artery](https://github.com/DavideCarvalho/artery)** | [@DavideCarvalho](https://github.com/DavideCarvalho) | 📦 Web framework with an ORM, sessions, permissions, payments, workflows and a CMS. | ✅ |
| **[bleedability](https://github.com/v2nt/bleedability)** | [@v2nt](https://github.com/v2nt) | 💻 Extracts the main article from an HTML page as Markdown, text, HTML or JSON, ported from Mozilla Readability. | ✅ |
| **[blood-erp](https://github.com/JellyPork/blood-erp)** | [@JellyPork](https://github.com/JellyPork) | 💻 Experimental ERP on PostgreSQL with accounting, stock, sales, purchases and modules from other repositories. | ✅ |
| **[blood-feed](https://github.com/jamesward/blood-feed)** | [@jamesward](https://github.com/jamesward) | 📦 Reads RSS and Atom feeds into items with plain-text fields and parsed dates. | ✅ |
| **[blood-html](https://github.com/jamesward/blood-html)** | [@jamesward](https://github.com/jamesward) | 📦 Turns HTML into the text a reader sees, decodes character references and reads start tags. | ✅ |
| **[blood-shop](https://github.com/mattstyles333/blood-shop)** | [@mattstyles333](https://github.com/mattstyles333) | 💻 Beta headless ecommerce server on Postgres, with test payments only. | ✅ |
| **[bloodboard](https://github.com/dennist12/bloodboard)** | [@dennist12](https://github.com/dennist12) | 💻 Small kanban board with server-rendered pages and SQLite. | ✅ |
| **[bloodleaf](https://github.com/imsus/bloodleaf)** | [@imsus](https://github.com/imsus) | 💻 Static site generator for Markdown and HTML templates that compares the finished site before and after a change. | ✅ |
| **[bloodmark](https://github.com/farhanmansurii/bloodmark)** | [@farhanmansurii](https://github.com/farhanmansurii) | 💻 Page editor SDK that draws JSON documents to PDF and to an HTML canvas. | ✅ |
| **[BloodMesh](https://github.com/saahiyo/BloodMesh)** | [@saahiyo](https://github.com/saahiyo) | 💻 Rebuilds photos from geometric shapes in the browser and exports the result as SVG. | ✅ |
| **[bloodseo](https://github.com/ogentoai/bloodseo)** | [@ogentoai](https://github.com/ogentoai) | 💻 Keyword research, rank tracking, backlinks and site audits in the browser or over MCP, with paid data from treg.to. | ✅ |
| **[bloodstat](https://github.com/ogentoai/bloodstat)** | [@ogentoai](https://github.com/ogentoai) | 💻 Product analytics server that takes events from PostHog's own SDKs, with funnels, session replays and feature flags. | ✅ |
| **[bloodyapi](https://github.com/onurceri/bloodyapi)** | [@onurceri](https://github.com/onurceri) | 📦 Early API framework where the signature of a function defines its route and its checks. | [⚠️](https://github.com/rbobillot/awesome-blood/issues/274) |
| **[bsoup](https://github.com/dallas-ng/bsoup)** | [@dallas-ng](https://github.com/dallas-ng) | 📦 Port of Python's Beautiful Soup that parses, searches, edits and prints HTML and XML. | ✅ |
| **[dreyri](https://github.com/aoprisan/dreyri)** | [@aoprisan](https://github.com/aoprisan) | 📦 Experimental framework for live web apps in the style of Elm, run on the server and kept in sync in every open tab. | ✅ |
| **[hemog](https://github.com/B0redDev/hemog)** | [@B0redDev](https://github.com/B0redDev) | 💻 Draws social cards from a title and photos, for sites in PHP, Python or JavaScript. | ✅ |
| **[html-sanitizer.blood](https://github.com/distortriver/html-sanitizer.blood)** | [@distortriver](https://github.com/distortriver) | 📦 Cleans untrusted HTML against an allowlist to prevent XSS. | ✅ |
| **[kardio](https://github.com/dzmitrys-dev/kardio)** | [@dzmitrys-dev](https://github.com/dzmitrys-dev) | 💻 Pre-alpha web framework with an HTTP server, app scaffolding, code generators and contract checks that suggest patches. | ✅ |
| **[keel](https://github.com/404khai/keel)** | [@404khai](https://github.com/404khai) | 💻 Platform for back-office web apps that compile to one program, with SQLite and PDF included. | ✅ |
| **[setaccio-html](https://github.com/tedin7/setaccio-html)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood deterministic HTML-to-Markdown, main-content, table, and metadata extractor with zero dependencies. | ✅ |
| **[tratto](https://github.com/tedin7/tratto)** | [@tedin7](https://github.com/tedin7) | 📦 Pure-Blood raster-to-SVG and ASCII DXF contour vectorizer with quantization, simplification, and Bezier smoothing. | ✅ |

<!-- end of community projects -->

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

The list is released under [CC0 1.0](LICENSE). Linked projects keep their own licenses.
