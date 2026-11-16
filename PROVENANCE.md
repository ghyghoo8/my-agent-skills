# Provenance

## Downstream Plugin

`my-agent-skills` is a new Codex plugin maintained in this repository. It is not a GitHub fork, does not reuse the upstream plugin identity or version, and does not contain upstream Git history.

The plugin manifest, Marketplace entry, Codex-specific packaging, `capability-adoption-assessment`, `modular-architecture-design`, and `project-dialectic-review` Skills, their contracts, and their evals were authored for this repository.

## Upstream Skill Snapshot

The plugin includes adapted material from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills), licensed under MIT. Its initial imported snapshot was upstream commit [`7cb7a20bb38b199728d456999c725a0488490ab6`](https://github.com/addyosmani/agent-skills/commit/7cb7a20bb38b199728d456999c725a0488490ab6), captured on 2026-08-27. Current reviewed and applied commit state and the exact allowlist live only in [`upstreams/addyosmani-agent-skills/source.yaml`](upstreams/addyosmani-agent-skills/source.yaml).

Imported scope:

- 24 upstream Skill workflows and their Markdown support files;
- shared references required by those Skills.

Codex adaptations:

- moved all Skill content under the single downstream plugin root;
- narrowed selected frontmatter descriptions for precise Codex discovery without changing their workflow ownership;
- removed the `idea-refine` initializer script and expressed its behavior as instructions;
- removed active dependencies on host-specific tools, slash commands, rule files, personas, and orchestration, while retaining compatibility mentions where they are useful context;
- kept Chrome DevTools MCP optional and user-configured rather than bundling it.
- adapted ordinary approval, planning, and verification rules for proportional execution while retaining project gates and scoped consent; these downstream behavior changes are recorded in the [2026-09-05 sync review](upstreams/addyosmani-agent-skills/reviews/2026-09-05.md).
- adapted security reference loading, derived-path checks, context handoff, UI finish checks, log attribution and existing release/specification policies in the [2026-09-22 sync review](upstreams/addyosmani-agent-skills/reviews/2026-09-22.md); the Skill allowlist and MIT attribution remain unchanged.
- extended the existing planning workflow with a downstream-authored [milestone execution reference](plugins/my-agent-skills/skills/planning-and-task-breakdown/references/milestone-execution.md), requiring authority, a detailed development document, and an explicit milestone roadmap before deriving development cards and one executable queue. Its downstream role policy separates control, planning, implementation/integration, verification, and independent review from decision authority; its quality-first named configurations retain the Terra ultra baseline, admit Astra/Sol xhigh execution, and use Astra ultra for control, planning, and key review. No additional upstream content or source revision was imported for this extension.

The downstream API/router handoff also preserves architecture triage for actual
changes to existing inter-module contracts, while accepted unchanged interface
documentation retains its API owner. This local correction imports no upstream
content and advances no tracked source commit.

The [2026-10-12 sync review](upstreams/addyosmani-agent-skills/reviews/2026-10-12.md)
records selective example fixes and prose-review adaptations. The downstream-authored
[ADR lifecycle reference](plugins/my-agent-skills/skills/documentation-and-adrs/references/adr-lifecycle.md)
extends the existing documentation owner with acceptance evidence, scoped maintenance
and full or partial replacement. Its background links cite the original ADR design
and MADR; they are format references, not another imported Skill or source owner.

The [2026-11-16 sync review](upstreams/addyosmani-agent-skills/reviews/2026-11-16.md)
records selected correctness fixes and downstream adaptations for semantic
documentation drift and scoped specification evolution. Existing source ownership,
allowlists, MIT attribution and the skills-only boundary remain unchanged.

Not imported as product surface: upstream history, identity/version manifests, Claude/Gemini/OpenCode packaging, slash commands, personas, hooks, CI, runtime helpers, repository documentation, or upstream eval infrastructure.

Traceability comes from the stable source ID, exact commit state, retained MIT notices, descriptor mapping, and reviewable downstream sync commits. Inherited text is not represented as original downstream authorship.

Public format references used for downstream packaging:

- [Package your plugin](https://developers.openai.com/plugins/build/plugins)
- [Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Codex MCP](https://developers.openai.com/codex/mcp)
- [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md)

Use of public documentation and bundled validators does not make this an OpenAI product or imply endorsement by OpenAI or the upstream project.
