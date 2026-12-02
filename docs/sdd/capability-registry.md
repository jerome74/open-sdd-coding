# OpenCode Capability Registry

This inventory is the fallback for `/SDD-implement` Phase 0 when OpenCode metadata is not exposed. The primary source is the current frontmatter of project agents, commands, and canonical skills. Resolve capabilities by declared role and scope, not by filename. This registry does not bind assets to a roadmap item or record delivery status.

## Model inheritance

Use the operator-selected OpenCode session model. Do not select or pin a provider or model in the fallback registry. Respect explicit project configuration when reading runtime settings. Command entries are references for human invocation, never producer bindings.

## Agents

| ID | Project path | Declared purpose and applicability |
| --- | --- | --- |
| `data-interaction-developer` | `.opencode/agents/data-interaction-developer.md` | Typed JSON configuration and safe client-side WhatsApp booking. |
| `knowledge-searcher` | `.opencode/agents/knowledge-searcher.md` | Read-only OpenWiki MCP project evidence for requirements, specifications, or project questions; no workspace selection, legacy retrieval, or wiki writes. |
| `micro-spec-author` | `.opencode/agents/micro-spec-author.md` | Author a patch spec and append one roadmap item for small fixes; no implementation or full feature specifications. |
| `planner` | `.opencode/agents/planner.md` | Read-only planning specialist for features, architecture changes, and complex refactoring; drafts plans without writing them. |
| `prd` | `.opencode/agents/prd.md` | Product requirements with user stories, acceptance, technical considerations, and metrics; GitHub issues only after explicit confirmation. |
| `sdd-governor` | `.opencode/agents/sdd-governor.md` | Read-only structure, completeness, traceability, assumptions, and consistency validation; never a producer. |
| `site-analyzer` | `.opencode/agents/site-analyzer.md` | Analyze a reference site with browser evidence and produce a UI inventory. |
| `specification` | `.opencode/agents/specification.md` | Author standalone AI-ready specifications outside the `/spec-brainstorm` discovery flow. |
| `ui-replicator` | `.opencode/agents/ui-replicator.md` | Build an accessible, responsive React/TypeScript replica from an approved inventory. |
| `visual-qa` | `.opencode/agents/visual-qa.md` | Verify fidelity, responsiveness, accessibility, and booking behavior. |

## Commands

| ID | Project path | Declared purpose and applicability |
| --- | --- | --- |
| `SDD-implement` | `.opencode/commands/SDD-implement.md` | Execute one SDD roadmap item at a time through planning, production, validation, and publication. |
| `gather-requirements` | `.opencode/commands/gather-requirements.md` | Interview a business user and produce the functional requirements document. |
| `init-new-project` | `.opencode/commands/init-new-project.md` | Initialize the constitution and `AGENTS.md` from functional specifications. |
| `micro-spec` | `.opencode/commands/micro-spec.md` | Create a patch specification and append a pending roadmap item. |
| `plan` | `.opencode/commands/plan.md` | Produce an engineering implementation plan after confirmation. |
| `prompt-engineering` | `.opencode/commands/prompt-engineering.md` | Structure a raw request into the Prompt Engineering framework using confirmed input. |
| `spec-brainstorm` | `.opencode/commands/spec-brainstorm.md` | Design implementation-ready technical specifications from functional analysis. |

## Skills

| ID | Canonical project path | Declared purpose and applicability |
| --- | --- | --- |
| `dittu` | `.opencode/skills/dittu/SKILL.md` | Recreate a website frontend in Next.js or Astro with pixel-diff validation. |
| `dittu-fidelity-debugging` | `.opencode/skills/dittu-fidelity-debugging/SKILL.md` | Diagnose clone fidelity below 95% or trace visual problems through the dittu pipeline. |
| `dittu-refactor` | `.opencode/skills/dittu-refactor/SKILL.md` | Refactor a generated Next.js or Astro clone while preserving visual fidelity. |
| `document-to-markdown` | `.opencode/skills/document-to-markdown/SKILL.md` | Convert local Office and PDF documents to Markdown and media without network or model calls. |
| `drawio` | `.opencode/skills/drawio/SKILL.md` | Create or export diagrams, wireframes, and draw.io artifacts. |
| `graph-retrieval` | `.opencode/skills/graph-retrieval/SKILL.md` | Standalone graph and semantic diagnostics on supplied artifacts; no SDD wiki lookup or fallback, index build, requirement confirmation, or arbitrary graph queries. |
| `json-configuration` | `.opencode/skills/json-configuration/SKILL.md` | Static JSON content models, validation, and WhatsApp configuration. |
| `okf-open-knowledge-format` | `.opencode/skills/okf-open-knowledge-format/SKILL.md` | Create, validate, and enrich OKF bundles and agent-readable knowledge. |
| `playwright` | `.opencode/skills/playwright/SKILL.md` | Browser exploration, DOM inspection, screenshots, and repeatable tests. |
| `prompt-engineering` | `.opencode/skills/prompt-engineering/SKILL.md` | Fill the Prompt Engineering template from explicit or confirmed user input; leave unconfirmed fields open. |
| `react` | `.opencode/skills/react/SKILL.md` | Typed, accessible React components in a Vite application. |
| `sdd-guardrail` | `.opencode/skills/sdd-guardrail/SKILL.md` | Protect SDD change gates and define the Micro-Spec format; not a substitute for a full feature spec. |
| `tailwind-css` | `.opencode/skills/tailwind-css/SKILL.md` | Responsive visual styling with Tailwind CSS v4. |
| `traceability-analysis` | `.opencode/skills/traceability-analysis/SKILL.md` | Read-only analysis of selected SDD records; never marks roadmap progress or replaces governance. |
| `visual-replication` | `.opencode/skills/visual-replication/SKILL.md` | Evidence-based screenshot comparison and visual fidelity iteration. |
| `wiki-semantic-search` | `.opencode/skills/wiki-semantic-search/SKILL.md` | Maintain or query a standalone semantic index over an independently supplied bundle; no wiki lifecycle or SDD lookup fallback. |
| `wiki-to-okf` | `.opencode/skills/wiki-to-okf/SKILL.md` | Convert an existing Markdown wiki or knowledge bundle to OKF. |

## Configuration

| ID | Project path | Declared purpose and applicability |
| --- | --- | --- |
| `opencode.json` | `opencode.json` | OpenCode project configuration, including MCP registrations and permissions. Read the actual settings; do not infer runtime state from this registry. |
