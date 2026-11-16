---
name: spec-driven-development
description: Defines or evolves requirements and acceptance criteria for new or existing features. Use when behavior is unclear or spans independently testable capabilities. Skip already-specified local changes.
---

# Spec-Driven Development

## Overview

Define unclear requirements before dependent implementation. Reuse an existing specification or a sufficiently concrete user request as the source of truth for scope and acceptance. Write only the specification detail needed to resolve the actual gaps.

## When to Use

- Defining a new project or feature whose desired behavior is not yet concrete
- Missing requirements would materially change scope or success criteria
- A request bundles independently testable capabilities that need a shared contract
- Evolving an existing feature when the changed requirements or acceptance remain unresolved

**When NOT to use:** Single-line fixes, typo corrections, or changes where requirements are unambiguous and self-contained.

## Workflow and Acceptance

Specify → Plan → Tasks → Implement, with a capability scope check only when needed. Reuse existing requirements and acceptance instead of restarting completed phases. A planning-only request authorizes the specification and plan, not implementation. For an implementation request, proceed through ordinary preparation within the accepted scope; do not require a separate human approval at each phase.

Ask when a missing decision materially affects the outcome and cannot be resolved from project evidence or delegated judgment. Continue independent work while waiting. For changes that may materially alter ownership, dependencies, contracts, or migration boundaries, hand off to `modular-architecture-design`. Preserve its single selected route, `ARCHITECTURE_GATE` / `DISCOVERY` no-write boundary, and documented exit condition; a spec or general delegation does not bypass them.

### Check Candidate Proposals

Within a direct design, planning, or implementation request, distinguish the
user's desired outcome, explicit constraints and accepted decisions from proposed
means. Use the conversation's meaning and prior decisions, not keywords alone.
Asking to turn a suggestion into a development document does not by itself settle
its assumptions or tradeoffs; carry unresolved proposals across follow-up turns.

Before treating a candidate as settled, check the nearby project evidence for
material effects on correctness, data or state semantics, key interactions, or
maintenance cost. When a real tension exists, briefly explain what holds, the
concrete problem and the smallest supported revision. Surface missing evidence
as uncertainty. If no meaningful tension exists, retain the proposal without
inventing objections, alternatives or a review artifact.

This judgment belongs to the current task and needs no separate invitation to
debate. It does not activate `project-dialectic-review` for passive input or
bypass its consent rules. A bounded local task can do this check inline without
loading the rest of this specification workflow. Preserve accepted decisions
unless new material evidence warrants revisiting the affected part.

Resolve reversible technical details within existing delegation and continue;
do not silently replace an explicit user constraint or accept a new product rule.
Document proposed versus accepted changes distinctly. Document-only authority
does not authorize implementation; separately authorized follow-on work retains
its scope without another ritual approval.

For an unsettled product rule, first compare the concrete proposal with accepted
behavior. Show its decision reference, impact and recommendation, then ask once
through a permitted native choice or text question: accept within the current
task's authorization, adjust, or defer. Reuse existing acceptance and pending
questions; a reply binds only the displayed revision and scope. Silence is not
acceptance, and accepting a specification does not grant missing implementation
authority. Keep settled technical choices delegated and hold only dependent work;
a product choice alone does not require an architecture brief.

### Phase 0: Scope Check

Most requests describe one capability. If this one does, skip this phase and go straight to Specify — Phase 0 exists for the exception, not the rule, and it puts no hierarchy on single-capability features.

**Detection.** Decompose before specifying when a single requirement bundles several independently testable capabilities:

- The requirement names distinct capabilities with their own consumers or data (e.g. identity, billing, notifications, reporting)
- Acceptance criteria cluster into groups that could ship and be verified separately
- One capability could be cut or replaced without rewriting the others' requirements

**Propose a capability map before writing any spec.** Small and reviewable — a module table plus a build order, not a project plan:

```markdown
# Capability Map: [Initiative Name]

| Module id | Responsibility | Depends on |
|---|---|---|
| identity | Accounts, sessions, SSO | — |
| billing | Plans, invoices, payments | identity |
| notifications | Email and webhook fan-out | identity |
| reporting | Usage dashboards | billing, notifications |

Build order: identity → billing, notifications → reporting
```

- **Stable module ids.** Kebab-case, chosen once, never renamed mid-initiative. Specs, plans, and downstream commands select work by these ids instead of guessing which spec is active.
- **Dependency direction, no cycles.** Arrows point one way. If two modules each need the other, they are one module.
- **Interfaces live at the boundary.** The map records that `billing` depends on `identity`; the contract between them belongs in the provider module's spec (see `api-and-interface-design` for designing it).

Validate the map against existing ownership and accepted boundaries. Seek acceptance for a material unresolved boundary decision through the architecture owner; an already accepted map does not need another approval before writing module specs.

**Then work per capability.** Use dependency order and scope each spec to its objective, boundaries, and success criteria. Use the project's canonical spec location; otherwise keep the map and needed specs under `.codex/`. Reuse an existing authoritative document and preserve other tasks' incomplete work.

### Phase 1: Specify

Start from the user's requested outcome and available evidence. Ask only for missing information that could materially change the result; state reasonable assumptions for reversible details and continue.

**Surface assumptions immediately.** Before writing any spec content, list what you're assuming:

```
ASSUMPTIONS I'M MAKING:
1. This is a web application (not native mobile)
2. Authentication uses session-based cookies (not JWT)
3. The database is PostgreSQL (based on existing Prisma schema)
4. We're targeting modern browsers only (no IE11)
→ Correct me now or I'll proceed with these.
```

Don't silently fill in ambiguous requirements. The spec's entire purpose is to surface misunderstandings *before* code gets written — assumptions are the most dangerous form of misunderstanding.

**Write a spec document covering these six core areas:**

1. **Objective** — What are we building and why? Who is the user? What does success look like?

2. **Commands** — Full executable commands with flags, not just tool names.
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint -- --fix
   Dev: npm run dev
   ```

3. **Project Structure** — Where source code lives, where tests go, where docs belong.
   ```
   src/           → Application source code
   src/components → React components
   src/lib        → Shared utilities
   tests/         → Unit and integration tests
   e2e/           → End-to-end tests
   docs/          → Documentation
   ```

4. **Code Style** — One real code snippet showing your style beats three paragraphs describing it. Include naming conventions, formatting rules, and examples of good output.

5. **Testing Strategy** — What framework, where tests live, coverage expectations, which test levels for which concerns.

6. **Boundaries** — Record applicable project requirements, existing authorization, and material unresolved decisions. A schema, dependency, or CI file is not by itself a reason to ask again. Preserve explicit architecture gates, destructive-action boundaries, and the prohibition on weakening checks merely to pass.

**Spec template:**

```markdown
# Spec: [Project/Feature Name]

## Objective
[What we're building and why. User stories or acceptance criteria.]

## Tech Stack
[Framework, language, key dependencies with versions]

## Commands
[Build, test, lint, dev — full commands]

## Project Structure
[Directory layout with descriptions]

## Code Style
[Example snippet + key conventions]

## Testing Strategy
[Framework, test locations, coverage requirements, test levels]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[How we'll know this is done — specific, testable conditions]

## Out of Scope
[Excluded or deferred ideas and why. Link the existing backlog when useful; these are not accepted requirements for this iteration.]

## Open Questions
[Anything unresolved that needs human input]
```

**Reuse the project's specification system.** If the project already uses OpenSpec
or another requirements format, keep its canonical artifacts and storage
conventions rather than creating a duplicate `SPEC.md`. This Skill supplies the
needed clarification and acceptance content; the existing system supplies its
representation. Its presence does not add approval steps, grant implementation
authority, or authorize installing or running new tools.

**Reframe instructions as success criteria.** When receiving vague requirements, translate them into concrete conditions:

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G connection
- Initial data load completes in < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

This lets you loop, retry, and problem-solve toward a clear goal rather than guessing what "faster" means.

### Phase 2: Plan

With the validated spec, generate a technical implementation plan:

1. Identify the major components and their dependencies
2. Determine the implementation order (what must be built first)
3. Note risks and mitigation strategies
4. Identify what can be built in parallel vs. what must be sequential
5. Define verification checkpoints between phases

> Follow `planning-and-task-breakdown` for the dependency-graph mapping and vertical-slicing mechanics behind these steps; it is the canonical source. The bullets above are a lightweight summary; if they ever diverge, `planning-and-task-breakdown` takes precedence.
>
> **Output convention:** Use the canonical plan and task list targets defined by `planning-and-task-breakdown`, including its protection for existing incomplete plans. Project-designated locations take precedence over defaults.

The plan should be reviewable: the human should be able to read it and say "yes, that's the right approach" or "no, change X."

### Phase 3: Tasks

Break the plan into discrete, implementable tasks:

- Each task should be completable in a single focused session
- Each task has explicit acceptance criteria
- Each task includes a verification step (test, build, manual check)
- Tasks are ordered by dependency, not by perceived importance
- Split by independent outcomes, uncertainty, and verification boundaries rather than a file-count limit

> Follow `planning-and-task-breakdown` for the full task-sizing and dependency-ordering mechanics; it is the canonical source. The template below is a lightweight inline form; if they ever diverge, `planning-and-task-breakdown` takes precedence.

**Task template:**
```markdown
- [ ] Task: [Description]
  - Acceptance: [What must be true when done]
  - Verify: [How to confirm — test command, build, manual check]
  - Files: [Which files will be touched]
```

### Phase 4: Implement

At a completed substantial module, refactor or milestone handoff, consult the planning owner's
[Execution Readiness Choice](../planning-and-task-breakdown/references/execution-readiness-choice.md)
when the existing package appears complete and the decision to start remains
open. It owns whole-scope feasibility and the optional Goal execution choice.
A spec or runnable first task alone is insufficient; general handoffs do not
inherit milestone-only prerequisites. Explicit planning-only requests receive no start offer, and
already authorized implementation continues directly.

Continue authorized implementation using incremental delivery when complexity warrants it and meaningful tests for affected behavior. Load focused spec sections and source files. Do not turn the related Skills into a mandatory lifecycle for every task.

## Keeping the Spec Alive

The spec is a living document, not a one-time artifact:

- **Update when decisions change** — If you discover the data model needs to change, update the spec first, then implement.
- **Update when scope changes** — Features added or cut should be reflected in the spec.
- **Keep the spec traceable** — Use the project's canonical location and revision history. Commit repository-based specs with their related code when authorized; link externally maintained records rather than duplicating them.
- **Reference the spec in PRs** — Link back to the spec section that each PR implements.

### Evolve an Existing Feature

Identify the canonical spec and the accepted scope or revision before describing
a change. Separate current behavior, the proposed change, acceptance criteria
(including behavior that must stay intact) and changed boundaries. Inherit
unchanged requirements by reference instead of duplicating the original spec.

Use the project's existing change section, issue or specification system. A small
delta spec is useful when a material transition needs separate review; link it to
the original and name its status and acceptance basis. Do not require a new file,
version scheme, slash command or full specification cycle for a settled local edit.
If updating that record is outside the authorized write scope, report the needed
update and continue independent authorized work; choosing a format grants no
external-write permission.

Keep unaccepted ideas outside active requirements, using the existing deferred
list or backlog. A user-approved scope change can revise the current iteration:
record the specific accepted delta and update affected acceptance/dependencies
before dependent work. Reuse prior acceptance and execution authority; neither a
deferred item nor an accepted spec grants missing implementation permission.
Boundary-sensitive changes retain the architecture owner's route and exit.

After verification, reconcile the outcome into the canonical spec and mark any
transition record with its actual state and evidence. Preserve historical decisions
and unresolved gaps; do not mark a change implemented or shipped merely because
its spec was approved. If the spec describes a future target, label that scope
rather than presenting it as observed current behavior.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "This is simple, I don't need a spec" | Simple tasks don't need *long* specs, but they still need acceptance criteria. A two-line spec is fine. |
| "I'll write the spec after I code it" | That's documentation, not specification. The spec's value is in forcing clarity *before* code. |
| "The spec will slow us down" | A 15-minute spec prevents hours of rework. Waterfall in 15 minutes beats debugging in 15 hours. |
| "Requirements will change anyway" | That's why the spec is a living document. An outdated spec is still better than no spec. |
| "The user knows what they want" | Even clear requests have implicit assumptions. The spec surfaces those assumptions. |
| "It's one big feature; splitting it is overhead" | If acceptance criteria cluster into independently testable groups, a monolithic spec forces every downstream task to reason over the whole contract. A ten-line capability map is the cheap alternative. |
| "I'll decompose during planning" | Planning slices tasks within a spec. By then the oversized artifact already exists — module boundaries and dependency direction must be decided before the spec is written, not after. |

## Red Flags

- Starting to write code without any written requirements
- Asking "should I just start building?" before clarifying what "done" means
- Implementing features not mentioned in any spec or task list
- Making architectural decisions without documenting them
- Skipping the spec because "it's obvious what to build"
- One spec whose requirements span several independently testable capabilities
- Material module boundaries changed without satisfying the architecture owner's exit condition

## Verification

Before proceeding to implementation, confirm:

- [ ] A full spec covers the six core areas; a scoped delta records changed behavior, acceptance and boundaries and references unchanged requirements
- [ ] Material unresolved decisions are accepted; prior acceptance for the same scope is preserved
- [ ] Success criteria are specific and testable
- [ ] Boundaries (Always/Ask First/Never) are defined
- [ ] Requirements and their accepted revision are available in the project's canonical record; repository files are required only by that project's convention
- [ ] Bundled capabilities have a coherent map and any required architecture acceptance
- [ ] Each module spec traces to the canonical map, when one is needed
- [ ] Deferred ideas, accepted changes and verified implementation state are distinguished in the existing source of truth
