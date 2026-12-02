# AGENTS.md — OpenCode SDD Framework

Minimal process core, loaded on every request: read everything else only when needed.
**SDD Constitution** — `docs/specs/constitution.md`: mission, non-negotiable principles, tech stack, `## Roadmap`. Not auto-loaded: read it before any SDD work or when in doubt about *what* to build (it wins). Missing → roadmap not initialized: `/init-new-project`.

## 0. Sources
- **[Capability Registry](docs/sdd/capability-registry.md)** — OpenCode role assets, model inheritance, and `/SDD-implement` Phase 0 fallback.
- **Config** — `opencode.json` (MCP, model, permissions), `knowledge-config.json` (standalone diagnostics and traceability paths: never hard-coded).
- **SDD evidence lookup** — when a step needs wiki evidence, use `@knowledge-searcher` via the project's read-only OpenWiki MCP binding. Cite section refs and available provenance. Distinguish no result from failure; pause only evidence-dependent work. Never use legacy retrieval, workspace selection, wiki file fallback, or `raw/` as an answer source in this flow.

## 1. General rules
Think before acting (undocumented requirement → stop and report) · YAGNI · surgical changes · goal-driven: state the intended outcome before editing · every piece of work traced by a `## Roadmap` item or a Micro-Spec (`/micro-spec`).

## 2. Output style — clear technical explanations
Explain points, specifications, plans, and recommendations as if speaking to an intelligent teenager with no assumed specialist background. Use respectful, natural language and complete sentences; do not sound childish or condescending.
- Keep precise technical terminology. Briefly explain unfamiliar terms on first use, with a concrete example when it helps.
- Start with the main point, then explain how it works and why it matters. For proposed actions, explain what changes, why, and what outcome to expect.
- Use short paragraphs and ordered steps when sequence matters. Make dependencies and tradeoffs explicit; do not compress explanations into cryptic fragments.
- Be concise without sacrificing understanding. Avoid filler, unnecessary jargon, and repetition; preserve technical accuracy and necessary detail.
- Fixed output formats stay verbatim. Never lose meaning: paths, IDs, commands, errors, numbers, negations, conditions exact.

## 3. SDD pipeline
`/gather-requirements` → `docs/input/*.md` → `/spec-brainstorm <file>` → `docs/specs/*.spec.md` → `/init-new-project <root>` → `constitution.md` → `/SDD-implement <spec|N|-all>` ⇄ `/micro-spec <description>`.
- **Conductor** — `/SDD-implement` runs as primary agent and orchestrates; delegates only specialist checkpoints via Task (a subagent never spawns subagents).
- **Discovery by role** — assets under `.opencode/` bind through frontmatter, never filenames; adding an asset requires no command edit. Asset added/renamed → update the Registry.
- **`## Roadmap` = single source of state** — order and `- [ ]`/`- [x]`; check only when Plan → Produce → Validate → Publish is complete. Never state it elsewhere, never invent roadmaps.
- **One item per context** — between items: `/compact` or a new session; on resume re-read `## Roadmap`.

## 4. `raw/` immutable
Never modify, rename, move or delete anything under `raw/`: add only (new version = new file). Enforced by `opencode.json` `permissions` (`edit` deny `raw/**`).

## 5. Language
Repository artifacts — README, `docs/**`, specs, constitution, commands, agents, skills, prompts — in **English**. Conversational output and `/gather-requirements`, `/spec-brainstorm`, `/micro-spec` in the user's language (Italian by default). Otherwise follow the language of the file you are editing.

## 6. RTK and lifecycle
- Plugin `.opencode/plugins/rtk.ts` rewrites shell commands to `rtk …`; without `rtk` in PATH the command passes unchanged. Measure: `rtk gain -p`.
- `/init-new-project` may rewrite this file: it must stay a minimal core. After edits, restart the session.

## 7. OpenWiki lifecycle
- The operator makes project sources available to OpenWiki and starts generation or updates directly in OpenWiki. SDD does not transfer sources, generate, update, or publish the wiki; it consults only through the project-configured MCP binding.
