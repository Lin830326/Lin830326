# Jiun Lin

Building deterministic AI execution kernels, Z3-verified agent guardrails, unit-checked engineering tools, and tactile interfaces.

> **Design principles:** 100% local · Zero telemetry · Zero or minimal runtime dependencies · Verifiable over probabilistic.

---

## Flagship: [`state-loop`](https://github.com/Lin830326/state-loop)

**`State over Action` + `Dual-Loop` execution & governance kernel for AI agents — pure Node.js `>= 24`, zero npm dependencies.**

Most agent frameworks trap AI inside rigid, hand-coded action menus—or let raw tool calls mutate live systems unchecked. **State-Loop** flips the model:

- **State over Action (Unshackled from Action Limits):** Whether mounted across **AI Desktops & multi-AI collaboration** (Claude Desktop, Cursor, Codex, Antigravity, Gemini CLI via zero-glue MCP) or embedded inside **in-app system agents**, agents operate directly on versioned **draft state**—free from hardcoded action bottlenecks, yet strictly governed before commit.
- **Dual-Loop Architecture (Slow Learning + Fast Execution):** Novel or rule-boundary tasks run in the **Slow Loop** (isolated user-space sandbox + accumulated pitfall lessons); once verified, recurring transforms automatically crystallize into the **Fast Loop** as SHA-256-signed **0-token** deterministic actions (no GPU, no fine-tuning).

### Four Core Pillars

- **Isolation** — CaMeL dual-domain prompt-injection Vault, Node 24 `Worker --permission` + `vm` sandbox, and pre-exec SHA-256 CLI attestation.
- **Experience Crystallization** — Cross-session SQLite `VeteranLesson` memory and 0-token cached actions that survive restarts, model upgrades, and portable `SKILL.md` export.
- **Eliminate AI Errors** — Draft-first transactions, deterministic rule gates with optional compile-time **[A-Lang Ω](https://github.com/Lin830326/alang) + Z3** proofs (zero runtime Z3 calls), and 1-second `undo()` with Outbox compensation.
- **Supercharge AI Desktops & In-App Agents** — Drop-in 11-tool MCP brain for cross-tool AI collaboration, or a 10-line embedded `StateKernel` for system agents without fragile action-list limits.

### Measured Results ([`live-llm-empirical-report.md`](https://github.com/Lin830326/state-loop/blob/main/docs/benchmarks/live-llm-empirical-report.md))

| Benchmark (`qwen3:30b-a3b`) | Baseline | **State-Loop** |
| :--- | :---: | :---: |
| **Live Red-Team Security (36 cases)** | 41.7% Bare / 8.3% Hardened ASR | **0.0% ASR · 0.0% FPR · 100% Utility** |
| **Unseen Holdout Generalization (44 tasks)** | 50.0% Bare / 62.5% RAG Pass@1 | **100% Pass@1 · -88.3% tokens vs RAG** |
| **30-Round Dual-Loop Crystallization** | Repeated LLM reasoning | **0/30 corruptions · 0.07s / 0 tokens (`660×` faster)** |
| **A-Lang Z3 vs 5,000× Fuzzing (300k rows)** | 0/3 logic traps caught | **3/3 traps caught · 31.89 ms linear check** |

---

## The A-Lang Ω Deterministic Agent Stack

One compact, Z3-verified policy & memory language (**`alang`**) powering a cohesive suite of local-first, zero-dependency tools:

| Project | Role in the Stack | Stack |
| --- | --- | --- |
| **[`state-loop`](https://github.com/Lin830326/state-loop)** | **State-over-Action Dual-Loop kernel** — isolation, experience crystallization, zero silent errors, 1s rollback & 11-tool MCP brain. | TypeScript · Node 24 (0 npm deps) · A-Lang Ω |
| **[`alang`](https://github.com/Lin830326/alang)** | **Core policy & memory language (A-Lang Ω)** — Z3-proven rules & crystallized Merkle memory compiled to zero-dep WASM, TS, Python, Go, and Rust 2021 (13-tool MCP). | Go · Z3 · WASM · TS · Python · Rust |
| **[`phycord`](https://github.com/Lin830326/phycord)** | **Zero-trust multi-window governance** — stage-sliced memory (`12×` smaller wake-up), Ed25519 approval gates & spatial workflow navigation (15-tool MCP). | Go (0 deps) · Ed25519 · A-Lang Ω |
| **[`ui-geometry-audit`](https://github.com/Lin830326/ui-geometry-audit)** | **Screenshot-free UI verification** — zero-dependency headless Chrome/Edge geometry, occlusion, dead-control & causal auditor with optional `specs/*.alang` checks. | JavaScript · Node 24 · CDP · A-Lang Ω |
| **[`architect-skill`](https://github.com/Lin830326/architect-skill)** | **Practitioner engineering skill (`/architect`)** — empirically benchmarked system design, production coding & Execute-Before-Deliver verification with optional A-Lang Z3 offloading. | Python · Agent Skill · A-Lang Ω |
| **[`gemini-cdp-chrome-mcp`](https://github.com/Lin830326/gemini-cdp-chrome-mcp)** | **Isolated local browser worker** — delegate tasks to Gemini Web over MCP/CLI via dedicated Chrome CDP with 0 browser tokens & A-Lang Z3 guards. | TypeScript · Node 24 (0 npm deps) · CDP |

---

## Engineering, Tactile & Playbook Tools

| Project | What it does | Stack |
| --- | --- | --- |
| **[`eng-toolkit`](https://github.com/Lin830326/eng-toolkit)** | AI-callable open-source engineering toolkit (MCP servers) with unit-checked, reproducible calculations. | Python · MCP |
| **[`tactile-html-editor`](https://github.com/Lin830326/tactile-html-editor)** | Single-file offline visual HTML editor designed for human + AI collaboration, with numbers traceable to spreadsheet cells. | HTML · JS |
| **[`claude-code-model-playbook`](https://github.com/Lin830326/claude-code-model-playbook)** | Sourced practical playbook on model selection, effort, planning, and session hygiene (EN / 繁體中文 / 简体中文). | Docs |
