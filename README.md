<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-banner-light.svg">
    <img alt="Awesome AI Engineering Stack" src="assets/hero-banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/Awesome-list-2563eb?style=flat-square" alt="Awesome list"></a>
  <a href="https://github.com/mdanikhasan-me/awesome-ai-engineering-stack/releases"><img src="https://img.shields.io/badge/release-v1.0.0-1e293b?style=flat-square" alt="Release v1.0.0"></a>
  <a href="#contents"><img src="https://img.shields.io/badge/catalog-375%20repos%20%C2%B7%2022%20areas-1e293b?style=flat-square" alt="375 repos across 22 areas"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-1e293b?style=flat-square" alt="CC0 1.0 license"></a>
</p>

<p align="center">
  <a href="#how-the-stack-fits-together">Architecture</a> &nbsp;&middot;&nbsp;
  <a href="#starter-stacks">Starter Stacks</a> &nbsp;&middot;&nbsp;
  <a href="#contents">All 22 Areas</a> &nbsp;&middot;&nbsp;
  <a href="#selection-rules">Rules</a> &nbsp;&middot;&nbsp;
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<br>

Open-source tools for building, testing, serving, and running AI systems. Every link here was checked on **December 30, 2026**. Archived, abandoned, and closed-source projects stay out. If a project uses AGPL, GPL, SSPL, BSL, or paid enterprise folders, the note beside its link says so.

## How the Stack Fits Together

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-architecture-light.svg">
    <img alt="End-to-End Open-Source AI Engineering Stack Architecture" src="assets/stack-architecture-dark.svg" width="100%">
  </picture>
</p>

<details>
<summary><strong>Quick lookup: find the right layer for your task</strong></summary>

<br>

| What you want to do | Go to |
| --- | --- |
| Connect models to tools, UIs, or other agents | [MCP](#model-context-protocol-mcp) · [Agent Protocols & Skills](#agent-protocols-skills-and-interoperability) |
| Build tool-using or multi-agent apps | [AI Agents](#ai-agents-and-orchestration) · [Durable Execution](#durable-execution-and-agent-workflows) · [Agent Memory](#agent-memory-and-context-engineering) |
| Run coding agents or isolate untrusted code | [AI Coding Agents](#ai-coding-agents-and-harnesses) · [Agent Sandboxes](#agent-sandboxes-and-secure-code-execution) |
| Automate browsers or enforce JSON outputs | [Browser & GUI Agents](#browser-gui-and-computer-use-agents) · [Structured Outputs](#structured-outputs-and-constrained-generation) |
| Parse PDFs and web pages or build RAG search | [RAG & Vector DBs](#rag-hybrid-search-and-vector-databases) · [Document AI & Web Ingestion](#document-ai-ocr-and-web-ingestion) |
| Prepare datasets, fine-tune, or run RL training | [AI & Synthetic Data](#ai-data-synthetic-data-and-dataset-engineering) · [Training & RL](#model-training-fine-tuning-and-post-training-rl) · [Kernels & Quantization](#kernels-quantization-and-model-optimization) |
| Serve models locally, on GPUs, or behind a gateway | [Inference & Serving](#llm-inference-model-serving-and-gpu-orchestration) · [AI Gateways & Routing](#ai-gateways-routing-and-caching) |
| Test quality, run red-teaming, or trace live runs | [Evaluation & Benchmarks](#llm-evaluation-and-benchmarks) · [Safety & Guardrails](#ai-safety-red-teaming-and-guardrails) · [LLMOps & Observability](#llmops-observability-and-tracing) |
| Build voice agents, media pipelines, or chat UIs | [Voice & Multimodal AI](#voice-audio-and-multimodal-ai) · [AI App Platforms](#ai-app-platforms-frontends-and-workbenches) · [ML Lifecycle](#ml-lifecycle-and-experiment-tracking) |

</details>

## Starter Stacks

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/starter-blueprints-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/starter-blueprints-light.svg">
    <img alt="Four Proven Open-Source AI Starter Stacks" src="assets/starter-blueprints-dark.svg" width="100%">
  </picture>
</p>

<details>
<summary><strong>Read plain notes on how these four stacks work</strong></summary>

<br>

1. **Production RAG & Search:** Parse PDFs and web pages with Docling or Firecrawl. Store hybrid indexes in Qdrant or PostgreSQL with pgvector. Wire retrieval with LlamaIndex or Haystack. Check answer quality with Ragas and trace calls in Langfuse.
2. **Tool & Coding Agents:** Build the agent loop in LangGraph or Pydantic AI. Connect tools over MCP or A2A. Run generated code inside OpenSandbox or E2B. Keep long-term memory in Mem0 or Graphiti. Wrap long jobs in Temporal and trace runs in Opik.
3. **Private & Local-First AI:** Run open-weight models on your own machines with Ollama, llama.cpp, or vLLM. Put LiteLLM or Bifrost in front for API keys and rate limits. Give your team Open WebUI or LibreChat and scrub PII with Presidio.
4. **Fine-Tuning & RL Post-Training:** Clean datasets with Hugging Face Datasets and DataTrove. Train with LoRA or GRPO using Unsloth, TRL, or verl. Test checkpoints with Inspect AI or Harbor, serve with vLLM or SGLang, and track runs in MLflow.

</details>

## Contents

<table>
<tr>
<td width="50%" valign="top">

**1. Protocols, Skills & Tooling** (25)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp) (15)
- [Agent Protocols, Skills and Interoperability](#agent-protocols-skills-and-interoperability) (10)

**2. Agents, Coding & Execution** (99)
- [AI Agents and Orchestration](#ai-agents-and-orchestration) (31)
- [Durable Execution and Agent Workflows](#durable-execution-and-agent-workflows) (6)
- [AI Coding Agents and Harnesses](#ai-coding-agents-and-harnesses) (18)
- [Agent Sandboxes and Secure Code Execution](#agent-sandboxes-and-secure-code-execution) (13)
- [Agent Memory and Context Engineering](#agent-memory-and-context-engineering) (13)
- [Browser, GUI and Computer-Use Agents](#browser-gui-and-computer-use-agents) (11)
- [Structured Outputs and Constrained Generation](#structured-outputs-and-constrained-generation) (7)

**3. Knowledge, Documents & Data** (66)
- [RAG, Hybrid Search and Vector Databases](#rag-hybrid-search-and-vector-databases) (28)
- [Document AI, OCR and Web Ingestion](#document-ai-ocr-and-web-ingestion) (24)
- [AI Data, Synthetic Data and Dataset Engineering](#ai-data-synthetic-data-and-dataset-engineering) (14)

</td>
<td width="50%" valign="top">

**4. Training, RL & ML Lifecycle** (54)
- [ML Lifecycle and Experiment Tracking](#ml-lifecycle-and-experiment-tracking) (12)
- [Model Training, Fine-Tuning and Post-Training (RL)](#model-training-fine-tuning-and-post-training-rl) (30)
- [Kernels, Quantization and Model Optimization](#kernels-quantization-and-model-optimization) (12)

**5. Inference, Serving & Gateways** (52)
- [LLM Inference, Model Serving and GPU Orchestration](#llm-inference-model-serving-and-gpu-orchestration) (35)
- [AI Gateways, Routing and Caching](#ai-gateways-routing-and-caching) (17)

**6. Evaluation, Safety & Observability** (44)
- [LLM Evaluation and Benchmarks](#llm-evaluation-and-benchmarks) (17)
- [AI Safety, Red Teaming and Guardrails](#ai-safety-red-teaming-and-guardrails) (12)
- [LLMOps, Observability and Tracing](#llmops-observability-and-tracing) (15)

**7. Voice, Multimodal & App Platforms** (35)
- [Voice, Audio and Multimodal AI](#voice-audio-and-multimodal-ai) (21)
- [AI App Platforms, Frontends and Workbenches](#ai-app-platforms-frontends-and-workbenches) (14)

</td>
</tr>
</table>

## Model Context Protocol (MCP)

*15 projects · Specs, official SDKs, debuggers, and gateways for connecting AI models to external tools and data.*

- [Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol) - Official MCP specification and documentation.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Official Python SDK for building MCP clients and servers.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Official TypeScript SDK for building MCP clients and servers.
- [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) - Official Go SDK for MCP clients and servers.
- [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) - Official C# and .NET SDK for MCP clients and servers.
- [MCP Rust SDK](https://github.com/modelcontextprotocol/rust-sdk) - Official Rust SDK for MCP clients and servers.
- [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) - Official Java SDK for MCP clients and servers.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Official browser and CLI tool for testing MCP servers and inspecting protocol traffic.
- [MCP Registry](https://github.com/modelcontextprotocol/registry) - Official directory service for publishing and finding MCP servers.
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers) - Official starter MCP servers for common tools and workflows.
- [MCP Apps (ext-apps)](https://github.com/modelcontextprotocol/ext-apps) - Official spec and SDK for interactive UIs embedded inside MCP chat hosts.
- [FastMCP](https://github.com/PrefectHQ/fastmcp) - High-level Python framework for writing MCP servers and clients quickly.
- [mcp-use](https://github.com/mcp-use/mcp-use) - Full-stack TypeScript framework for building MCP servers and MCP Apps.
- [mcp-go](https://github.com/mark3labs/mcp-go) - Community Go library for building MCP servers and clients.
- [MCP Context Forge](https://github.com/IBM/mcp-context-forge) - Apache-2.0 gateway and registry that proxies MCP, A2A, and REST or gRPC tools.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Agent Protocols, Skills and Interoperability

*10 projects · Open standards for agent-to-agent tasks, frontend streaming, portable skill files, and shared tool auth.*

- [Agent2Agent (A2A)](https://github.com/a2aproject/A2A) - Open protocol letting agents discover each other and delegate tasks across systems.
- [A2A Python SDK](https://github.com/a2aproject/a2a-python) - Official Python SDK for building A2A clients and servers.
- [A2A JavaScript SDK](https://github.com/a2aproject/a2a-js) - Official TypeScript and JavaScript SDK for the A2A protocol.
- [A2A Go SDK](https://github.com/a2aproject/a2a-go) - Official Go SDK for the A2A protocol.
- [AG-UI](https://github.com/ag-ui-protocol/ag-ui) - Open protocol for streaming agent events, state, and tool updates to web frontends.
- [Agent Skills Spec](https://github.com/agentskills/agentskills) - Open specification for packaging reusable agent instructions in `SKILL.md` folders.
- [AGENTS.md](https://github.com/agentsmd/agents.md) - Simple open file format for giving coding agents project rules and build steps.
- [skills CLI](https://github.com/vercel-labs/skills) - Command-line tool (`npx skills`) for installing and updating agent skills across editors.
- [Anthropic Skills](https://github.com/anthropics/skills) - Public collection of reference agent skills maintained by Anthropic.
- [Composio](https://github.com/ComposioHQ/composio) - Tool integration and authentication layer connecting agents to third-party apps.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## AI Agents and Orchestration

*31 projects · Libraries and frameworks for tool calling, state management, and multi-agent coordination across Python, TypeScript, Go, Rust, and Java.*

- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful Python graph runtime for long-running agents with checkpoints and human review.
- [LangGraph.js](https://github.com/langchain-ai/langgraphjs) - TypeScript and JavaScript version of LangGraph for stateful agent workflows.
- [Deep Agents](https://github.com/langchain-ai/deepagents) - Agent harness with built-in planning, file tools, and subagent delegation.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Typed Python agent framework built around Pydantic validation and dependency injection.
- [OpenAI Agents SDK (Python)](https://github.com/openai/openai-agents-python) - Lightweight Python SDK for agents, handoffs, guardrails, and tracing.
- [OpenAI Agents SDK (JS)](https://github.com/openai/openai-agents-js) - TypeScript SDK for multi-agent and voice workflows.
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) - Official Python SDK for building custom agents on top of Claude Code's agent loop.
- [Google ADK (Python)](https://github.com/google/adk-python) - Google's code-first Python toolkit for building, testing, and deploying agents.
- [Google ADK (Go)](https://github.com/google/adk-go) - Google's code-first Go toolkit for building and evaluating AI agents.
- [Strands Agents](https://github.com/strands-agents/harness-sdk) - AWS open-source SDK and harness for model-driven agents.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Microsoft's MIT framework for tool-using and multi-agent apps, replacing AutoGen.
- [AG2](https://github.com/ag2ai/ag2) - Community-maintained continuation of AutoGen for multi-agent workflows.
- [smolagents](https://github.com/huggingface/smolagents) - Minimal Hugging Face Python library for agents that act by writing and running code.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent orchestration framework with workflow controls.
- [DSPy](https://github.com/stanfordnlp/dspy) - Framework for writing and automatically optimizing modular LM programs in Python.
- [LangChain](https://github.com/langchain-ai/langchain) - General LLM framework with broad model, retriever, and tool integrations.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data, retrieval, and agent framework focused on document-heavy applications.
- [Haystack](https://github.com/deepset-ai/haystack) - Pipeline and agent framework for production search and RAG apps.
- [Vercel AI SDK](https://github.com/vercel/ai) - TypeScript toolkit for streaming text, structured output, tool calls, and agents.
- [Mastra](https://github.com/mastra-ai/mastra) - TypeScript agent framework with workflows, memory, RAG, and evals; Apache-2.0 core with separate enterprise directories.
- [Agno](https://github.com/agno-agi/agno) - Python framework for building fast multi-agent systems with memory and knowledge.
- [VoltAgent](https://github.com/VoltAgent/voltagent) - TypeScript agent framework with a visual debugging console.
- [Rig](https://github.com/0xPlaygrounds/rig) - Modular Rust library for building LLM workflows and agents.
- [Eino](https://github.com/cloudwego/eino) - Go framework for composing LLM pipelines and agent orchestration.
- [LangChain4j](https://github.com/langchain4j/langchain4j) - Java library for LLM apps, RAG pipelines, and tool-calling agents.
- [Spring AI](https://github.com/spring-projects/spring-ai) - Spring framework module for adding models, vector stores, and MCP to Java apps.
- [Koog](https://github.com/JetBrains/koog) - JetBrains Kotlin and JVM framework for fault-tolerant AI agents.
- [Genkit](https://github.com/genkit-ai/genkit) - Google's open-source framework for building AI apps in TypeScript, Go, and Python.
- [Cloudflare Agents](https://github.com/cloudflare/agents) - Framework for stateful, long-lived AI agents on Cloudflare Workers and Durable Objects.
- [DeerFlow](https://github.com/bytedance/deer-flow) - Long-horizon multi-agent harness for research, coding, and sandboxed tasks.
- [Langroid](https://github.com/langroid/langroid) - MIT Python framework for multi-agent systems built around message passing.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Durable Execution and Agent Workflows

*6 projects · Workflow engines that keep long-running agents reliable across crashes, timeouts, retries, and human approvals.*

- [Temporal](https://github.com/temporalio/temporal) - Durable execution platform that checkpoints agent steps and resumes safely after failures.
- [Restate](https://github.com/restatedev/restate) - Rust durable execution runtime for resilient agent workflows and state; BSL-1.1 server with MIT SDKs.
- [Hatchet](https://github.com/hatchet-dev/hatchet) - Distributed task queue and durable workflow engine for background AI jobs.
- [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) - TypeScript platform for running long background AI workflows with retries.
- [Inngest](https://github.com/inngest/inngest) - Event-driven workflow engine for stateful agent steps and queuing; SSPL-1.0.
- [DBOS Transact](https://github.com/dbos-inc/dbos-transact-py) - MIT Python library adding Postgres-backed durable execution without a separate cluster.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## AI Coding Agents and Harnesses

*18 projects · Open coding tools and terminal harnesses that read codebases, edit files, run tests, and manage git workflows.*

- [OpenCode](https://github.com/anomalyco/opencode) - MIT coding agent for terminal and desktop with multi-provider model support.
- [OpenAI Codex CLI](https://github.com/openai/codex) - Apache-2.0 terminal coding agent written in Rust.
- [Pi](https://github.com/earendil-works/pi) - Minimal TypeScript agent toolkit with a unified LLM API, TUI, and extensible coding CLI.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Apache-2.0 terminal coding agent with built-in tool use and MCP support.
- [OpenHands](https://github.com/OpenHands/OpenHands) - Software-development agent platform; MIT core with separate enterprise terms.
- [Cline](https://github.com/cline/cline) - Apache-2.0 coding agent for IDE extensions, CLI sessions, and custom SDK workflows.
- [Goose](https://github.com/aaif-goose/goose) - Local coding agent with desktop and CLI interfaces plus MCP extensions.
- [Aider](https://github.com/Aider-AI/aider) - Terminal AI pair programmer with git-native diffs, repo maps, and test loops.
- [Continue](https://github.com/continuedev/continue) - Apache-2.0 IDE coding agent and autocomplete extension.
- [Qwen Code](https://github.com/QwenLM/qwen-code) - Apache-2.0 coding agent for terminal and editors with subagents and MCP.
- [Kilo Code](https://github.com/Kilo-Org/kilocode) - MIT coding agent for editors and CLI with multi-mode editing.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Autonomous agent harness for diagnosing and patching GitHub issues.
- [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) - Compact 100-line Python coding agent built for clean evaluation and CLI use.
- [Open SWE](https://github.com/langchain-ai/open-swe) - MIT asynchronous coding agent built on LangGraph for background repo tasks.
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe) - Apache-2.0 minimal CLI coding agent from Mistral.
- [Letta Code](https://github.com/letta-ai/letta-code) - Memory-first coding agent that keeps learned context across repository sessions.
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) - MIT plugin-first TypeScript harness for building and running coding agents.
- [RTK](https://github.com/rtk-ai/rtk) - Apache-2.0 Rust CLI proxy that trims verbose terminal output to save tokens.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Agent Sandboxes and Secure Code Execution

*13 projects · MicroVMs, kernels, and sandbox runtimes for safely running untrusted code and shell commands written by AI agents.*

- [Firecracker](https://github.com/firecracker-microvm/firecracker) - Lightweight Linux microVMs used as the isolation layer behind cloud agent sandboxes.
- [gVisor](https://github.com/gvisor/gvisor) - User-space application kernel that isolates container workloads from the host OS.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Apache-2.0 sandbox runtime for code interpreters, shells, and browser agents on Docker or Kubernetes.
- [Dagger](https://github.com/dagger/dagger) - Programmable container engine for running agent build and test pipelines reproducibly.
- [E2B](https://github.com/e2b-dev/E2B) - Apache-2.0 Firecracker sandbox runtime and SDKs for isolated AI code execution.
- [Monty](https://github.com/pydantic/monty) - MIT Rust-based Python sandbox built to execute AI-generated code safely in milliseconds.
- [Microsandbox](https://github.com/superradcompany/microsandbox) - Apache-2.0 local-first and cloud microVMs for isolating agent execution.
- [Kata Containers](https://github.com/kata-containers/kata-containers) - OCI-compatible lightweight VM containers for hardware-enforced isolation.
- [smolvm](https://github.com/smol-machines/smolvm) - Apache-2.0 embeddable, branchable local virtual machines for running agents safely.
- [Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) - Kubernetes SIG controller for managing isolated, stateful agent sandboxes.
- [AgentOS (Rivet)](https://github.com/rivet-dev/agentos) - Apache-2.0 Linux-compatible micro-sandboxes powered by WebAssembly.
- [BoxLite](https://github.com/boxlite-ai/boxlite) - Apache-2.0 microVM sandbox runtime for isolated agent environments.
- [Cloudflare Sandbox SDK](https://github.com/cloudflare/sandbox-sdk) - SDK for running isolated code execution sandboxes on Cloudflare's edge.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Agent Memory and Context Engineering

*13 projects · Persistent state, temporal knowledge graphs, and prompt compression tools for long-lived agents.*

- [claude-mem](https://github.com/thedotmack/claude-mem) - Apache-2.0 persistent context engine that captures and compresses coding agent sessions.
- [Headroom](https://github.com/headroomlabs-ai/headroom) - Apache-2.0 proxy that compresses tool outputs, logs, and RAG chunks before they hit the model.
- [Hindsight](https://github.com/hindsightai/hindsight) - MIT agent memory layer designed to retain and refine knowledge over time.
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer for agents and assistants; Apache-2.0 core plus hosted service features.
- [MemPalace](https://github.com/MemPalace/mempalace) - MIT local open-source memory and retrieval system for AI agents.
- [OpenViking](https://github.com/volcengine/OpenViking) - AGPL-3.0 context database combining agent memory, knowledge RAG, and skills.
- [Cognee](https://github.com/topoteretes/cognee) - Apache-2.0 memory engine turning documents and conversations into searchable graphs and vectors.
- [Graphiti](https://github.com/getzep/graphiti) - Apache-2.0 temporal knowledge-graph memory built for facts that change over time.
- [Supermemory](https://github.com/supermemoryai/supermemory) - MIT local-capable memory and context engine for agents and apps.
- [Letta](https://github.com/letta-ai/letta) - Apache-2.0 server and runtime for stateful agents that edit their own long-term memory.
- [Letta Agent SDK](https://github.com/letta-ai/letta-agent-sdk) - TypeScript and Python SDK for building and running stateful Letta agents.
- [MemOS](https://github.com/MemTensor/MemOS) - Apache-2.0 memory operating system with hybrid retrieval for persistent agents.
- [LLMLingua](https://github.com/microsoft/LLMLingua) - MIT prompt compression library that cuts input tokens while keeping key facts.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Browser, GUI and Computer-Use Agents

*11 projects · Tools for agents that drive web browsers, desktop apps, and mobile interfaces.*

- [Browser Use](https://github.com/browser-use/browser-use) - MIT framework and stealth browser layer for web-navigating AI agents.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Official Chrome DevTools MCP server letting agents inspect and control live browser tabs.
- [agent-browser](https://github.com/vercel-labs/agent-browser) - Apache-2.0 Rust browser automation CLI built for AI agents.
- [Lightpanda](https://github.com/lightpanda-io/browser) - AGPL-3.0 headless browser written in Zig for fast, low-memory AI automation.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Official Playwright MCP server driving browsers through structured accessibility trees.
- [Cua](https://github.com/trycua/cua) - MIT open-source drivers, cross-OS sandboxes, and evals for computer-use agents.
- [Stagehand](https://github.com/browserbase/stagehand) - MIT TypeScript SDK combining deterministic browser scripts with AI actions and extraction.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) - AGPL-3.0 vision-and-LLM browser automation engine for complex web forms and workflows.
- [Midscene.js](https://github.com/web-infra-dev/midscene) - MIT vision-driven UI automation and testing SDK for web and mobile apps.
- [Agent S](https://github.com/simular-ai/Agent-S) - Apache-2.0 computer-use agent framework for operating desktop GUIs.
- [Steel Browser](https://github.com/steel-dev/steel-browser) - Apache-2.0 self-hosted browser API with session management for AI agents.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Structured Outputs and Constrained Generation

*7 projects · Libraries and grammar engines that force LLM outputs to match JSON schemas, types, or regex rules.*

- [Outlines](https://github.com/dottxt-ai/outlines) - Apache-2.0 library for schema-, regex-, and grammar-constrained model generation.
- [Instructor](https://github.com/567-labs/instructor) - MIT Pydantic extraction, validation, and automatic retry layer across LLM providers.
- [BAML](https://github.com/BoundaryML/baml) - Apache-2.0 typed domain language and runtime for reliable structured outputs and tool calls.
- [XGrammar](https://github.com/mlc-ai/xgrammar) - Apache-2.0 fast grammar-constrained decoding engine used inside inference servers.
- [LM Format Enforcer](https://github.com/noamgat/lm-format-enforcer) - MIT library enforcing JSON Schema and regex rules on local language models.
- [Mirascope](https://github.com/Mirascope/mirascope) - MIT lightweight Python toolkit for typed LLM calls and structured responses.
- [LLGuidance](https://github.com/guidance-ai/llguidance) - MIT Rust-backed structured decoding engine, the fast successor to Guidance.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## RAG, Hybrid Search and Vector Databases

*28 projects · Retrieval engines, vector and graph stores, and embedding or reranking libraries for grounded search.*

- [RAGFlow](https://github.com/infiniflow/ragflow) - Apache-2.0 end-to-end RAG engine with layout-aware parsing and grounded citations.
- [LightRAG](https://github.com/HKUDS/LightRAG) - MIT graph-and-vector RAG system designed for fast incremental indexing.
- [PageIndex](https://github.com/VectifyAI/PageIndex) - MIT vectorless, tree-structured index for reasoning-based document retrieval.
- [Microsoft GraphRAG](https://github.com/microsoft/graphrag) - MIT modular graph-based RAG pipeline for global questions across large corpora.
- [Onyx](https://github.com/onyx-dot-app/onyx) - Self-hosted enterprise search and RAG platform with connectors; MIT core with paid enterprise features.
- [Kotaemon](https://github.com/Cinnamon/kotaemon) - Apache-2.0 open-source UI and pipeline for hybrid document RAG.
- [txtai](https://github.com/neuml/txtai) - Apache-2.0 all-in-one embeddings database, semantic search, and RAG library.
- [LEANN](https://github.com/StarTrail-org/LEANN) - MIT compact graph-based vector index built for low-footprint local RAG.
- [Qdrant](https://github.com/qdrant/qdrant) - Apache-2.0 Rust vector database for dense, sparse, hybrid, and multi-vector search.
- [pgvector](https://github.com/pgvector/pgvector) - Open-source vector similarity search extension for PostgreSQL.
- [ParadeDB](https://github.com/paradedb/paradedb) - AGPL-3.0 PostgreSQL extension pairing BM25 full-text search with pgvector.
- [Milvus](https://github.com/milvus-io/milvus) - Apache-2.0 distributed vector database built for billion-scale similarity search.
- [Weaviate](https://github.com/weaviate/weaviate) - Vector database with hybrid search, filtering, and multi-tenancy; BSD-3-Clause core with enterprise license.
- [Chroma](https://github.com/chroma-core/chroma) - Apache-2.0 vector store and search engine for embeddings and app memory.
- [LanceDB](https://github.com/lancedb/lancedb) - Apache-2.0 multimodal vector database built on the Lance columnar format.
- [zvec](https://github.com/alibaba/zvec) - Apache-2.0 lightweight C++ in-process vector database.
- [FAISS](https://github.com/facebookresearch/faiss) - MIT CPU and GPU library for fast dense vector indexing and clustering.
- [Meilisearch](https://github.com/meilisearch/meilisearch) - Rust search engine combining typo-tolerant keyword search with vector search; MIT core with enterprise modules.
- [Typesense](https://github.com/typesense/typesense) - GPL-3.0 fast search engine supporting full-text and vector retrieval.
- [OpenSearch](https://github.com/opensearch-project/OpenSearch) - Apache-2.0 distributed search engine with BM25 and k-NN vector search.
- [Vespa](https://github.com/vespa-engine/vespa) - Apache-2.0 production search and ranking engine for large-scale hybrid retrieval.
- [Neo4j](https://github.com/neo4j/neo4j) - Graph database widely used for knowledge graphs and GraphRAG; Community Edition is GPL-3.0.
- [FalkorDB](https://github.com/FalkorDB/FalkorDB) - GraphBLAS-backed graph database built for low-latency GraphRAG; SSPLv1 license.
- [Memgraph](https://github.com/memgraph/memgraph) - In-memory C++ graph database for real-time GraphRAG and agent memory; BSL-1.1.
- [Sentence Transformers](https://github.com/huggingface/sentence-transformers) - Apache-2.0 Python library for dense, sparse, multi-vector, and reranking models.
- [FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) - MIT BGE embedding and reranking toolkit with fine-tuning scripts.
- [FastEmbed](https://github.com/qdrant/fastembed) - Apache-2.0 CPU-first ONNX library for embeddings and reranking; model weights vary.
- [rerankers](https://github.com/AnswerDotAI/rerankers) - Apache-2.0 unified Python wrapper across local cross-encoders and reranking APIs.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Document AI, OCR and Web Ingestion

*24 projects · Parsers, OCR engines, chunkers, and web crawlers that turn messy PDFs, scans, and websites into clean text for AI.*

- [MarkItDown](https://github.com/microsoft/markitdown) - MIT Python utility converting Office docs, PDFs, HTML, and audio into Markdown.
- [Docling](https://github.com/docling-project/docling) - MIT document parser extracting tables, layout, and Markdown for RAG pipelines.
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) - Apache-2.0 multilingual OCR and document layout engine covering 100+ languages.
- [MinerU](https://github.com/opendatalab/MinerU) - Document pipeline converting complex PDFs, tables, and formulas into Markdown and JSON; Apache-2.0 with extra terms.
- [Tesseract](https://github.com/tesseract-ocr/tesseract) - Apache-2.0 classic CPU-friendly OCR engine for printed text.
- [Marker](https://github.com/datalab-to/marker) - Fast PDF-to-Markdown and JSON converter; Apache-2.0 code with separate model-weight license.
- [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) - MPL-2.0 tool that adds searchable OCR text layers to scanned PDFs.
- [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf) - Apache-2.0 PDF parser outputting Markdown, HTML, and JSON with bounding boxes.
- [DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) - MIT vision-language OCR model built for dense document extraction.
- [Surya](https://github.com/datalab-to/surya) - Multilingual OCR, reading-order, layout, and table detection toolkit.
- [olmOCR](https://github.com/allenai/olmocr) - Apache-2.0 VLM pipeline for turning complex PDFs into clean Markdown for training.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Apache-2.0 document partitioning and preprocessing library for many file formats.
- [LiteParse](https://github.com/run-llama/liteparse) - Apache-2.0 fast, lightweight open-source document parser from LlamaIndex.
- [Chandra](https://github.com/datalab-to/chandra) - Apache-2.0 OCR model built for complex tables, forms, and handwriting.
- [PyMuPDF](https://github.com/pymupdf/PyMuPDF) - High-speed PDF extraction library; AGPL-3.0 or commercial license.
- [Xberg](https://github.com/xberg-io/xberg) - MIT Rust-core document parser extracting text, tables, and metadata across many languages.
- [GROBID](https://github.com/grobidOrg/grobid) - Apache-2.0 machine-learning parser for academic PDFs, citations, and metadata.
- [Chonkie](https://github.com/feyninc/chonkie) - MIT lightweight text chunking library built for RAG ingestion.
- [Apache Tika](https://github.com/apache/tika) - Apache-2.0 file-type detector and text extractor covering 1,000+ formats.
- [Firecrawl](https://github.com/firecrawl/firecrawl) - AGPL-3.0 web crawling and scraping engine producing clean Markdown and JSON for AI.
- [Scrapling](https://github.com/D4Vinci/Scrapling) - BSD-3-Clause adaptive Python web scraping framework with MCP support.
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Apache-2.0 web crawler and Markdown extractor built for LLMs and RAG.
- [Jina Reader](https://github.com/jina-ai/reader) - Apache-2.0 converter turning web URLs and PDFs into clean LLM-friendly Markdown.
- [Trafilatura](https://github.com/adbar/trafilatura) - Apache-2.0 Python CLI and library for clean web article and metadata extraction.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## AI Data, Synthetic Data and Dataset Engineering

*14 projects · Tools for loading, filtering, labeling, and generating high-quality training and evaluation datasets.*

- [DuckDB](https://github.com/duckdb/duckdb) - MIT embedded analytical SQL database for fast local data pipelines.
- [Polars](https://github.com/pola-rs/polars) - MIT Rust-backed DataFrame engine for high-speed tabular preprocessing.
- [Label Studio](https://github.com/HumanSignal/label-studio) - Apache-2.0 annotation platform for text, images, audio, video, and RLHF labeling.
- [Hugging Face Datasets](https://github.com/huggingface/datasets) - Apache-2.0 library for loading, streaming, and sharing training and eval datasets.
- [Apache Arrow](https://github.com/apache/arrow) - Apache-2.0 in-memory columnar format shared across Python, Rust, and C++ tools.
- [Lance](https://github.com/lance-format/lance) - Apache-2.0 columnar lakehouse format built for multimodal AI data and fast random access.
- [dlt](https://github.com/dlt-hub/dlt) - Apache-2.0 Python data-loading library; separate from commercial dltHub services.
- [Daft](https://github.com/Eventual-Inc/Daft) - Apache-2.0 Rust-powered distributed data engine for images, audio, video, and text.
- [Argilla](https://github.com/argilla-io/argilla) - Apache-2.0 collaboration tool for curating fine-tuning datasets and human feedback.
- [Distilabel](https://github.com/argilla-io/distilabel) - Apache-2.0 framework for building synthetic data and AI-feedback pipelines.
- [DataTrove](https://github.com/huggingface/datatrove) - Apache-2.0 composable pipelines for filtering and deduplicating large training corpora.
- [NeMo Data Designer](https://github.com/NVIDIA-NeMo/DataDesigner) - Apache-2.0 toolkit for generating structured synthetic datasets from scratch or seeds.
- [NeMo Curator](https://github.com/NVIDIA-NeMo/Curator) - Apache-2.0 GPU-accelerated curation and deduplication for large-model datasets.
- [Bespoke Curator](https://github.com/bespokelabsai/curator) - Apache-2.0 Python library for LLM-powered synthetic data generation and curation.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## ML Lifecycle and Experiment Tracking

*12 projects · Experiment trackers, data versioning, feature stores, and ML workflow orchestrators.*

- [MLflow](https://github.com/mlflow/mlflow) - Apache-2.0 platform for experiment tracking, model registries, GenAI tracing, and evals.
- [Prefect](https://github.com/PrefectHQ/prefect) - Apache-2.0 Python workflow orchestrator for data and AI pipelines.
- [marimo](https://github.com/marimo-team/marimo) - Apache-2.0 reactive Python notebook stored as plain `.py` files that run as scripts or apps.
- [Dagster](https://github.com/dagster-io/dagster) - Apache-2.0 asset-centric orchestrator for data and ML pipelines.
- [DVC](https://github.com/treeverse/dvc) - Apache-2.0 Git-friendly versioning for datasets, models, and ML experiments.
- [Kubeflow](https://github.com/kubeflow/kubeflow) - Apache-2.0 Kubernetes-native suite for ML pipelines, notebooks, and training jobs.
- [Metaflow](https://github.com/Netflix/metaflow) - Apache-2.0 Python framework for moving ML workflows from local runs to cloud compute.
- [Flyte](https://github.com/flyteorg/flyte) - Apache-2.0 type-safe Kubernetes orchestrator for data, ML, and agent workflows.
- [Feast](https://github.com/feast-dev/feast) - Apache-2.0 feature store for serving consistent ML features in training and production.
- [ClearML](https://github.com/clearml/clearml) - Apache-2.0 experiment tracker, workload scheduler, and dataset manager.
- [ZenML](https://github.com/zenml-io/zenml) - Apache-2.0 MLOps and LLMOps pipeline framework for reproducible runs and artifacts.
- [lakeFS](https://github.com/treeverse/lakeFS) - Apache-2.0 Git-like branching and versioning for object-storage data lakes.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Model Training, Fine-Tuning and Post-Training (RL)

*30 projects · Frameworks for pre-training, LoRA fine-tuning, distributed compute, and GRPO or agentic reinforcement learning.*

- [Transformers](https://github.com/huggingface/transformers) - Apache-2.0 standard model library for open-weight language, vision, and audio models.
- [PyTorch](https://github.com/pytorch/pytorch) - Core tensor and deep-learning framework for research and production training.
- [Unsloth](https://github.com/unslothai/unsloth) - Memory-efficient fine-tuning and RL toolkit; Apache-2.0 core with AGPL-3.0 optional Studio.
- [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) - Apache-2.0 fine-tuning CLI and web UI supporting 100+ LLM and VLM families.
- [Ray](https://github.com/ray-project/ray) - Apache-2.0 distributed compute runtime for scaling training, RL, data prep, and serving.
- [DeepSpeed](https://github.com/deepspeedai/DeepSpeed) - Apache-2.0 distributed training and ZeRO memory optimization engine.
- [Open-R1](https://github.com/huggingface/open-r1) - Apache-2.0 open reproduction of reasoning post-training and synthetic data pipelines.
- [verl](https://github.com/verl-project/verl) - Apache-2.0 HybridFlow scalable RL post-training framework for LLMs.
- [PEFT](https://github.com/huggingface/peft) - Apache-2.0 library for LoRA, QLoRA, and other parameter-efficient fine-tuning methods.
- [TRL](https://github.com/huggingface/trl) - Apache-2.0 Hugging Face post-training library for SFT, DPO, GRPO, and async RL.
- [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) - NVIDIA's large-scale distributed transformer training stack, now consolidating Bridge.
- [ms-swift](https://github.com/modelscope/ms-swift) - Apache-2.0 fine-tuning and post-training framework covering 1,000+ LLMs and VLMs.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) - Apache-2.0 YAML-driven framework for LLM fine-tuning and post-training.
- [ART](https://github.com/OpenPipe/ART) - Apache-2.0 Agent Reinforcement Trainer for multi-step GRPO training on real tasks.
- [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) - Apache-2.0 Ray-and-DeepSpeed framework for RLHF and agentic reinforcement learning.
- [Accelerate](https://github.com/huggingface/accelerate) - Apache-2.0 portable PyTorch launcher for multi-GPU, mixed precision, FSDP, and DeepSpeed.
- [slime](https://github.com/THUDM/slime) - Apache-2.0 high-throughput RL scaling framework for post-training LLMs.
- [TorchTitan](https://github.com/pytorch/torchtitan) - BSD-3-Clause PyTorch-native platform for large-scale distributed pre-training.
- [AReaL](https://github.com/areal-project/AReaL) - Apache-2.0 asynchronous RL training framework built for reasoning and agent tasks.
- [rLLM](https://github.com/rllm-org/rllm) - Apache-2.0 framework for post-training language agents with reinforcement learning.
- [torchtune](https://github.com/meta-pytorch/torchtune) - BSD-3-Clause PyTorch-native recipes for fine-tuning and post-training LLMs.
- [Verifiers](https://github.com/PrimeIntellect-ai/verifiers) - MIT library of RL environments, reward functions, and evals for post-training.
- [Open Instruct](https://github.com/allenai/open-instruct) - Apache-2.0 AllenAI post-training codebase for SFT, DPO, and verifiable RL.
- [TorchRL](https://github.com/pytorch/rl) - MIT modular PyTorch reinforcement learning library.
- [SkyRL](https://github.com/skyrl-project/SkyRL) - Apache-2.0 modular full-stack RL framework for multi-turn LLM and agent training.
- [Tunix](https://github.com/google/tunix) - Apache-2.0 Google JAX-native post-training and RL library for TPUs and GPUs.
- [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) - Apache-2.0 async agentic RL trainer designed to pair with Verifiers.
- [NeMo RL](https://github.com/NVIDIA-NeMo/RL) - Apache-2.0 NVIDIA reinforcement learning and post-training toolkit.
- [Grad](https://github.com/Gradiated/grad) - MIT developer-focused post-training stack for training small task-specific models.
- [NeMo AutoModel](https://github.com/NVIDIA-NeMo/Automodel) - Apache-2.0 distributed PyTorch training library with native Hugging Face model support.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Kernels, Quantization and Model Optimization

*12 projects · Low-level GPU kernels, quantization toolkits, tokenizers, and safe weight formats that speed up training and serving.*

- [FlashAttention](https://github.com/Dao-AILab/flash-attention) - BSD-3-Clause fast, memory-efficient exact attention kernels for GPUs.
- [Triton](https://github.com/triton-lang/triton) - MIT open-source language and compiler for writing custom GPU kernels in Python.
- [FlashMLA](https://github.com/deepseek-ai/FlashMLA) - MIT Multi-head Latent Attention kernels optimized for modern GPUs.
- [Tokenizers](https://github.com/huggingface/tokenizers) - Apache-2.0 fast Rust tokenizer library with Python and Node.js bindings.
- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) - MIT 4-bit and 8-bit quantization and memory-saving optimizers for PyTorch.
- [FlashInfer](https://github.com/flashinfer-ai/flashinfer) - Apache-2.0 GPU kernel library for paged KV attention and high-throughput serving.
- [Liger Kernel](https://github.com/linkedin/Liger-Kernel) - BSD-2-Clause fused Triton kernels that cut memory use and speed up LLM training.
- [safetensors](https://github.com/safetensors/safetensors) - Apache-2.0 safe, zero-copy tensor weight format that avoids pickle security risks.
- [LLM Compressor](https://github.com/vllm-project/llm-compressor) - Apache-2.0 FP8, INT8, and INT4 quantization toolkit built for vLLM deployment.
- [Transformer Engine](https://github.com/NVIDIA/TransformerEngine) - Apache-2.0 FP8 and FP4 acceleration library for Transformers on NVIDIA GPUs.
- [TorchAO](https://github.com/pytorch/ao) - PyTorch-native quantization and sparsity toolkit for training and serving.
- [GPTQModel](https://github.com/ModelCloud/GPTQModel) - LLM quantization toolkit with hardware acceleration across CUDA, ROCm, and CPU.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## LLM Inference, Model Serving and GPU Orchestration

*35 projects · Serving engines, KV-cache layers, local and Apple Silicon runners, and Kubernetes GPU schedulers.*

- [vLLM](https://github.com/vllm-project/vllm) - Apache-2.0 high-throughput LLM serving engine with PagedAttention and an OpenAI API.
- [SGLang](https://github.com/sgl-project/sglang) - Apache-2.0 fast serving runtime with RadixAttention for LLMs, VLMs, and structured decoding.
- [Ollama](https://github.com/ollama/ollama) - MIT local model runner and OpenAI-compatible server for desktop and self-hosting.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - MIT portable C/C++ engine for running GGUF models on CPUs and GPUs.
- [LocalAI](https://github.com/mudler/LocalAI) - MIT drop-in self-hosted OpenAI replacement for LLMs, speech, and image models.
- [exo](https://github.com/exo-explore/exo) - Apache-2.0 distributed runner that pools everyday devices into a local inference cluster.
- [MLX](https://github.com/ml-explore/mlx) - MIT Apple array framework built for unified-memory ML on Apple Silicon.
- [llamafile](https://github.com/mozilla-ai/llamafile) - Single-file cross-platform executable format for distributing and running local LLMs.
- [oMLX](https://github.com/jundot/omlx) - Apache-2.0 Apple Silicon MLX inference server with continuous batching and SSD KV caching.
- [MLC LLM](https://github.com/mlc-ai/mlc-llm) - Apache-2.0 universal compiler and deployment runtime for mobile, desktop, and GPU LLMs.
- [Candle](https://github.com/huggingface/candle) - Apache-2.0 minimalist Rust ML framework for fast serverless and edge inference.
- [KTransformers](https://github.com/kvcache-ai/ktransformers) - Apache-2.0 heterogeneous CPU+GPU inference engine for large MoE models.
- [WebLLM](https://github.com/mlc-ai/web-llm) - Apache-2.0 in-browser WebGPU LLM inference engine with zero backend calls.
- [Transformers.js](https://github.com/huggingface/transformers.js) - Apache-2.0 library for running Hugging Face models directly in browsers via ONNX and WebGPU.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA's compiled inference stack for maximum throughput on NVIDIA GPUs.
- [LMCache](https://github.com/LMCache/LMCache) - Apache-2.0 shared KV cache layer that speeds up prefill across serving instances.
- [Triton Inference Server](https://github.com/triton-inference-server/server) - BSD-3-Clause multi-framework model server for cloud and edge deployments.
- [SkyPilot](https://github.com/skypilot-org/skypilot) - Apache-2.0 multi-cloud and cluster scheduler for AI training and serving.
- [BentoML](https://github.com/bentoml/BentoML) - Apache-2.0 Python serving framework for packaging and scaling AI APIs.
- [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) - Datacenter-scale disaggregated inference and KV-aware routing framework.
- [vLLM-Omni](https://github.com/vllm-project/vllm-omni) - Apache-2.0 multimodal serving engine extending vLLM to omni-modality models.
- [LMDeploy](https://github.com/InternLM/lmdeploy) - Apache-2.0 inference, quantization, and serving toolkit for LLMs and VLMs.
- [MLX-LM](https://github.com/ml-explore/mlx-lm) - MIT official toolkit for running and fine-tuning LLMs on Apple Silicon.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) - MIT fast Rust inference engine supporting quantized LLMs and vision models.
- [Mooncake](https://github.com/kvcache-ai/Mooncake) - Apache-2.0 KV-cache-centric disaggregated serving platform powering Kimi.
- [llama-swap](https://github.com/mostlygeek/llama-swap) - MIT lightweight Go proxy that swaps local models on demand behind one API.
- [KServe](https://github.com/kserve/kserve) - Apache-2.0 Kubernetes-native platform for serving generative and predictive models.
- [GPUStack](https://github.com/gpustack/gpustack) - Apache-2.0 multi-cluster GPU manager for vLLM, SGLang, and local inference.
- [llm-d](https://github.com/llm-d/llm-d) - Apache-2.0 Kubernetes-native distributed LLM serving stack built around vLLM.
- [AIBrix](https://github.com/vllm-project/aibrix) - Apache-2.0 control plane and autoscaling components for vLLM clusters.
- [Kubernetes Kueue](https://github.com/kubernetes-sigs/kueue) - Apache-2.0 Kubernetes job queueing and GPU quota controller.
- [RamaLama](https://github.com/containers/ramalama) - MIT container-native CLI for pulling and serving local AI models safely.
- [vLLM Production Stack](https://github.com/vllm-project/production-stack) - Apache-2.0 reference Kubernetes deployment stack for cluster-wide vLLM.
- [LeaderWorkerSet (LWS)](https://github.com/kubernetes-sigs/lws) - Apache-2.0 Kubernetes API for multi-node and disaggregated AI inference pods.
- [Gateway API Inference Extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) - Apache-2.0 Kubernetes Gateway extension for model- and KV-aware routing.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## AI Gateways, Routing and Caching

*17 projects · Provider-neutral API proxies, smart model routers, semantic caches, and MCP gateways.*

- [LiteLLM](https://github.com/BerriAI/litellm) - Rust-core and Python gateway unifying 100+ LLM APIs; MIT core with separate enterprise features.
- [New API](https://github.com/QuantumNous/new-api) - AGPL-3.0 self-hosted AI gateway supporting OpenAI, Claude, and Gemini formats.
- [Kong AI Gateway](https://github.com/Kong/kong) - Apache-2.0 API gateway with multi-provider AI routing, rate limits, and prompt controls.
- [Apache APISIX](https://github.com/apache/apisix) - Apache-2.0 cloud-native API gateway with LLM proxying, failover, and token limits.
- [Portkey Gateway](https://github.com/Portkey-AI/gateway) - MIT TypeScript AI gateway with retries, fallbacks, and guardrail hooks.
- [Tyk](https://github.com/TykTechnologies/tyk) - API and AI gateway supporting REST, GraphQL, gRPC, and MCP traffic; MPL-2.0 core with separate enterprise folder.
- [Bifrost](https://github.com/maximhq/bifrost) - Apache-2.0 Go gateway for LLM routing, failover, caching, and MCP tools.
- [Higress](https://github.com/higress-group/higress) - Apache-2.0 Envoy-based AI gateway with token rate limiting and MCP proxying.
- [GPTCache](https://github.com/zilliztech/GPTCache) - MIT semantic cache that reuses previous answers for similar prompts.
- [Manifest](https://github.com/mnfst/manifest) - MIT LLM gateway and automatic model router for AI agents and apps.
- [Plano](https://github.com/katanemo/plano) - Apache-2.0 Rust proxy and data plane for agentic routing and guardrails.
- [agentgateway](https://github.com/agentgateway/agentgateway) - Apache-2.0 Rust data plane built for AI agents, MCP servers, and A2A traffic.
- [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) - Apache-2.0 Go router that picks the right model and compute tier per query.
- [kgateway](https://github.com/kgateway-dev/kgateway) - Apache-2.0 Kubernetes-native API and AI gateway built on Envoy.
- [AxonHub](https://github.com/looplj/axonhub) - Apache-2.0 Go gateway with failover, load balancing, and SDK format translation.
- [Agent Router](https://github.com/theagentrouter/agent-router) - Apache-2.0 Envoy-powered AI traffic control plane; formerly Envoy AI Gateway.
- [GoModel](https://github.com/ENTERPILOT/GoModel) - MIT Go proxy giving agents one OpenAI, Anthropic, and Gemini endpoint.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## LLM Evaluation and Benchmarks

*17 projects · Test harnesses and benchmark suites for scoring models, RAG pipelines, and multi-step agents repeatably.*

- [DeepEval](https://github.com/confident-ai/deepeval) - Apache-2.0 pytest-style evaluation framework for LLM, RAG, and agent CI tests.
- [OpenAI Evals](https://github.com/openai/evals) - Framework and benchmark registry for testing LLMs and agent workflows.
- [Ragas](https://github.com/vibrantlabsai/ragas) - Apache-2.0 evaluation library measuring RAG faithfulness, context precision, and agent metrics.
- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) - MIT standard benchmark runner for few-shot and zero-shot language model testing.
- [Harbor](https://github.com/harbor-framework/harbor) - Apache-2.0 containerized agent evaluation and RL harness used by Terminal-Bench.
- [OpenCompass](https://github.com/open-compass/opencompass) - Apache-2.0 distributed evaluation platform across many models and benchmark suites.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - MIT benchmark suite testing how well coding agents fix real GitHub issues.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) - Apache-2.0 testing framework catching hallucinations, bias, and agent failures.
- [EvalScope](https://github.com/modelscope/evalscope) - Apache-2.0 unified evaluation harness for LLMs, VLMs, and multimodal models.
- [TruLens](https://github.com/truera/trulens) - MIT evaluation and feedback-function tracking for RAG and agent traces.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - MIT UK AI Security Institute framework for structured model and agent evaluations.
- [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) - MIT community benchmark catalog built to run on Inspect AI.
- [OSWorld](https://github.com/xlang-ai/OSWorld) - Apache-2.0 real-OS benchmark for testing multimodal computer-use agents.
- [HELM](https://github.com/stanford-crfm/helm) - Apache-2.0 Stanford framework for transparent, reproducible model evaluation.
- [tau2-bench](https://github.com/sierra-research/tau2-bench) - MIT benchmark measuring multi-turn tool-agent-user reliability.
- [Lighteval](https://github.com/huggingface/lighteval) - MIT lightweight Hugging Face harness for running evals alongside training.
- [AutoEvals](https://github.com/braintrustdata/autoevals) - MIT scoring helpers for quick offline checks of LLM outputs.
- [Evalkeeper](https://github.com/seanhudson/evalkeeper) - MIT TypeScript harness that compares models on answer keys a person confirms, with a weekly drift check.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## AI Safety, Red Teaming and Guardrails

*12 projects · Adversarial scanners, runtime guardrails, PII redactors, and security auditors for models, MCP servers, and agent skills.*

- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - Apache-2.0 security scanner that inspects AI agent skills for hidden risks and malicious code.
- [promptfoo](https://github.com/promptfoo/promptfoo) - MIT declarative CLI for prompt testing, red teaming, and CI security scans.
- [garak](https://github.com/NVIDIA/garak) - Apache-2.0 NVIDIA vulnerability scanner probing LLMs for jailbreaks and injections.
- [Presidio](https://github.com/data-privacy-stack/presidio) - MIT framework for detecting and redacting PII in text and images.
- [Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa) - Apache-2.0 policy engine used to enforce fine-grained tool and data permissions for agents.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Apache-2.0 toolkit for programmable safety, topic, RAG, and tool-use guardrails.
- [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) - MIT runtime policy enforcement, zero-trust identity, and audit trails for AI agents.
- [PyRIT](https://github.com/microsoft/PyRIT) - MIT Microsoft AI Red Team framework for automated multi-turn adversarial testing.
- [Purple Llama](https://github.com/meta-llama/PurpleLlama) - Meta's open safety suite including CyberSecEval and firewall tools.
- [Agent Scan](https://github.com/snyk/agent-scan) - Apache-2.0 scanner auditing MCP servers, agent configs, and skills for prompt injection.
- [DeepTeam](https://github.com/confident-ai/deepteam) - Apache-2.0 red-teaming framework for stress-testing LLMs and AI agents.
- [MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) - Apache-2.0 Cisco scanner checking MCP servers for supply-chain and injection threats.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## LLMOps, Observability and Tracing

*15 projects · OpenTelemetry instrumentors and self-hosted backends for tracing agent runs, token spend, latency, and quality.*

- [Langfuse](https://github.com/langfuse/langfuse) - LLM tracing, prompt management, datasets, and evals; MIT core with separate enterprise directories.
- [SigNoz](https://github.com/SigNoz/signoz) - OpenTelemetry-native observability platform for logs, metrics, and AI agent traces.
- [Opik](https://github.com/comet-ml/opik) - Apache-2.0 platform for LLM tracing, agent debugging, and automated evaluations.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Tracing, span debugging, and offline eval workbench; Elastic License 2.0.
- [Evidently](https://github.com/evidentlyai/evidently) - Apache-2.0 evaluation and drift monitoring for ML, LLM, and data pipelines.
- [Future AGI](https://github.com/future-agi/future-agi) - Apache-2.0 self-hostable platform combining tracing, evals, simulations, and guardrails.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - Apache-2.0 OpenTelemetry auto-instrumentation for LLM SDKs and vector databases.
- [Helicone](https://github.com/Helicone/helicone) - Apache-2.0 proxy-based LLM logging, cost tracking, and request analytics.
- [LangWatch](https://github.com/langwatch/langwatch) - Apache-2.0 agent observability, evaluation, and prompt testing platform.
- [Agenta](https://github.com/Agenta-AI/agenta) - Prompt management, playground, and evaluation platform; MIT core with paid enterprise features.
- [Latitude](https://github.com/latitude-dev/latitude-llm) - MIT prompt engineering and observability workbench for AI agents.
- [Pydantic Logfire](https://github.com/pydantic/logfire) - MIT OpenTelemetry observability SDK with built-in Pydantic AI instrumentation.
- [Laminar](https://github.com/lmnr-ai/lmnr) - Apache-2.0 tracing, evaluation, and debugging platform built for AI agents.
- [OpenLIT](https://github.com/openlit/openlit) - Apache-2.0 OpenTelemetry-native observability and GPU/LLM monitoring stack.
- [OpenInference](https://github.com/Arize-ai/openinference) - Apache-2.0 OpenTelemetry conventions and instrumentors for tracing AI frameworks.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Voice, Audio and Multimodal AI

*21 projects · Real-time voice agent frameworks, speech recognition, neural text-to-speech, VAD, and diffusion engines.*

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - GPL-3.0 node-based engine and API backend for image, video, and audio diffusion workflows.
- [Whisper](https://github.com/openai/whisper) - MIT multilingual speech recognition and translation models.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - MIT fast C/C++ Whisper runtime for local CPUs and Apple Silicon.
- [Diffusers](https://github.com/huggingface/diffusers) - Apache-2.0 PyTorch library for image, video, and audio diffusion models.
- [Fish Speech](https://github.com/fishaudio/fish-speech) - Open-source multilingual neural text-to-speech engine; check model weight terms.
- [Chatterbox](https://github.com/resemble-ai/chatterbox) - MIT expressive open-source text-to-speech model.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - MIT CTranslate2 Whisper runner for fast, low-memory transcription.
- [WhisperX](https://github.com/m-bain/whisperX) - BSD-2-Clause Whisper pipeline adding word-level timestamps and speaker diarization.
- [CosyVoice](https://github.com/QwenAudio/CosyVoice) - Apache-2.0 multilingual streaming voice generation and cloning stack.
- [LiveKit](https://github.com/livekit/livekit) - Apache-2.0 real-time WebRTC media server powering low-latency voice and video AI.
- [Pipecat](https://github.com/pipecat-ai/pipecat) - BSD-2-Clause Python framework for real-time voice and multimodal agent pipelines.
- [LiveKit Agents](https://github.com/livekit/agents) - Apache-2.0 Python framework for real-time voice, vision, and telephony AI agents.
- [F5-TTS](https://github.com/SWivid/F5-TTS) - MIT flow-matching text-to-speech and zero-shot voice cloning.
- [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) - Apache-2.0 streaming multilingual TTS supporting voice design and cloning.
- [Moonshine](https://github.com/moonshine-ai/moonshine) - Low-latency on-device speech recognition built for live voice assistants.
- [Moshi](https://github.com/kyutai-labs/moshi) - Apache-2.0 full-duplex speech-to-speech dialogue model and framework.
- [TEN Framework](https://github.com/TEN-framework/ten-framework) - Real-time framework for conversational voice and multimodal AI agents.
- [Kokoro](https://github.com/hexgrad/kokoro) - Apache-2.0 lightweight 82M-parameter TTS model that runs smoothly on CPUs.
- [Silero VAD](https://github.com/snakers4/silero-vad) - MIT voice activity detector used for turn-taking and barge-in in voice pipelines.
- [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) - MIT compact CPU-friendly neural text-to-speech engine.
- [SenseVoice](https://github.com/QwenAudio/SenseVoice) - MIT multilingual speech recognition with emotion and audio event detection.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## AI App Platforms, Frontends and Workbenches

*14 projects · Self-hosted chat workspaces, visual workflow builders, and frontend libraries for shipping AI interfaces.*

- [n8n](https://github.com/n8n-io/n8n) - Visual workflow automation with native AI agents and MCP; fair-code Sustainable Use License.
- [Dify](https://github.com/langgenius/dify) - Self-hosted visual platform for RAG pipelines and agent workflows; Apache-2.0 with conditions.
- [Open WebUI](https://github.com/open-webui/open-webui) - Self-hosted chat workspace supporting Ollama, OpenAI APIs, RAG, and tools; custom OSS license.
- [Langflow](https://github.com/langflow-ai/langflow) - MIT visual builder and runtime for composing agent and RAG flows.
- [LobeHub](https://github.com/lobehub/lobehub) - Self-hosted multi-agent team chat workspace with MCP support; community license.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - MIT all-in-one desktop and server app for local RAG documents and agents.
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) - MIT self-hosted multi-provider AI chat platform with MCP, memory, and agents.
- [Streamlit](https://github.com/streamlit/streamlit) - Apache-2.0 Python framework for building internal AI apps and evaluation dashboards.
- [Jan](https://github.com/janhq/jan) - Offline-first desktop AI client with a local OpenAI-compatible server.
- [Gradio](https://github.com/gradio-app/gradio) - Apache-2.0 Python UI toolkit for quick interactive model and agent demos.
- [CopilotKit](https://github.com/CopilotKit/CopilotKit) - MIT React and frontend framework for in-app AI agents and generative UI.
- [json-render](https://github.com/vercel-labs/json-render) - Apache-2.0 generative UI library turning structured LLM JSON into live components.
- [assistant-ui](https://github.com/assistant-ui/assistant-ui) - MIT React component library for streaming AI chat and tool-call interfaces.
- [HuggingChat UI](https://github.com/huggingface/chat-ui) - Apache-2.0 open-source chat frontend powering HuggingChat.

<p align="right"><sub><a href="#contents">Back to contents ↑</a></sub></p>

## Selection Rules

Projects belong in this list when they meet four rules:

- **Open source:** The repo has public code and a clear license. Notes flag AGPL, GPL, SSPL, BSL, or separate paid enterprise folders.
- **Active:** The repo is not archived and still receives updates.
- **Real tool:** The project solves a clear AI engineering task and is not a thin API wrapper.
- **Live link:** Every link points to the project's current main GitHub repo.

## Contributing

Pull requests and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before adding a project, or check [CHANGELOG.md](CHANGELOG.md) to see what changed in each release.

---

<p align="center">
  <sub>
    Maintained by <strong>MD Anik Hasan (Sawlper)</strong> &middot;
    <a href="https://mdanikhasan.com">mdanikhasan.com</a> &middot;
    Released under <a href="LICENSE">CC0 1.0 Universal</a>
  </sub>
</p>
