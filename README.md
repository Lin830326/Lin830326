# Wuhe Lin

Building deterministic AI execution kernels, Z3-verified agent guardrails, unit-checked engineering tools, and tactile interfaces.

> **Design principles:** 100% local · Zero telemetry · Zero or minimal runtime dependencies · Verifiable over probabilistic.

---

## Flagship: [`state-loop`](https://github.com/Lin830326/state-loop)

**Transactional execution & security kernel for AI agents — pure Node.js `>= 24`, zero npm dependencies.**

Before an autonomous agent touches files, workflows, or external tools, wrap it in a database-style transaction layer:
- **Draft transactions & 1-second rollback** — undo broken agent mutations cleanly instead of picking up the pieces by hand.
- **CaMeL dual-domain isolation** — keep untrusted web/tool outputs quarantined from control logic to block indirect prompt injection.
- **0-token crystallization** — repeated verified workflows compile into deterministic actions so the LLM stops paying tokens to re-reason solved paths.
- **Formal policy gates** — powered by **[A-Lang Ω (`alang`)](https://github.com/Lin830326/alang)** and Z3 proofs.

---

## The A-Lang Ω Deterministic Agent Stack

One compact, Z3-verified policy & memory language (**`alang`**) driving a cohesive suite of local-first, zero-dependency tools for Claude Code, Codex, Cursor, Gemini CLI, and Antigravity:

| Project | Role in the Stack | Stack |
| --- | --- | --- |
| **[`state-loop`](https://github.com/Lin830326/state-loop)** | **Execution & security kernel** — draft transactions, 0-token crystallization, CaMeL isolation, SQLite ledger & 1s rollback (MCP). | TypeScript · Node 24 (0 npm deps) · A-Lang Ω |
| **[`alang`](https://github.com/Lin830326/alang)** | **Core policy & memory language (A-Lang Ω)** — Z3-proven rules & crystallized Merkle memory compiled to WASM, TS, Python, and Go (13-tool MCP). | Go · Z3 · WASM · TS · Python |
| **[`phycord`](https://github.com/Lin830326/phycord)** | **Zero-trust multi-window governance** — stage-sliced memory (`12×` smaller wake-up), Ed25519 approval gates & spatial workflow navigation (15-tool MCP). | Go (0 deps) · Ed25519 · A-Lang Ω |
| **[`ui-geometry-audit`](https://github.com/Lin830326/ui-geometry-audit)** | **Screenshot-free UI verification** — zero-dependency headless Chrome/Edge geometry, occlusion, dead-control & causal auditor with optional `specs/*.alang` business checks. | JavaScript · Node 24 · CDP · A-Lang Ω |
| **[`architect-skill`](https://github.com/Lin830326/architect-skill)** | **Practitioner engineering skill (`/architect`)** — empirically benchmarked system design, production coding & Execute-Before-Deliver verification with optional A-Lang Z3 offloading. | Python · Agent Skill · A-Lang Ω |
| **[`gemini-cdp-chrome-mcp`](https://github.com/Lin830326/gemini-cdp-chrome-mcp)** | **Isolated local browser worker** — delegate tasks to Gemini Web over MCP/CLI via dedicated Chrome CDP with 0 browser tokens & A-Lang Z3 guards. | TypeScript · Node 24 (0 npm deps) · CDP |

---

## Engineering, Tactile & Playbook Tools

| Project | What it does | Stack |
| --- | --- | --- |
| **[`eng-toolkit`](https://github.com/Lin830326/eng-toolkit)** | AI-callable open-source engineering toolkit (MCP servers) with unit-checked, reproducible calculations. | Python · MCP |
| **[`tactile-html-editor`](https://github.com/Lin830326/tactile-html-editor)** | Single-file offline visual HTML editor designed for human + AI collaboration, with numbers traceable to spreadsheet cells. | HTML · JS |
| **[`claude-code-model-playbook`](https://github.com/Lin830326/claude-code-model-playbook)** | Sourced practical playbook on model selection, effort, planning, and session hygiene (EN / 繁體中文 / 简体中文). | Docs |
