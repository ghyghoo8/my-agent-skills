---
name: documentation-and-adrs
description: Maintains project documentation and ADRs. Use to draft or revise significant decision records, document changed APIs or behavior, preserve needed context, or check specific docs for drift against code and accepted contracts.
---

# Documentation and ADRs

## Overview

Document decisions, not just code. The most valuable documentation captures the *why* — the context, constraints, and trade-offs that led to a decision. Code shows *what* was built; documentation explains *why it was built this way* and *what alternatives were considered*. This context is essential for future humans and agents working in the codebase.

## When to Use

- Making a significant architectural decision
- Choosing between competing approaches
- Drafting, reviewing, correcting or superseding an ADR
- Checking whether specific documentation still matches the code or accepted contract
- Adding or changing a public API
- Shipping a feature that changes user-facing behavior
- Onboarding new team members (or agents) to the project
- When you find yourself explaining the same thing repeatedly

**When NOT to use:** Don't document obvious code. Don't add comments that restate what the code already says. Don't write docs for throwaway prototypes.

## Architecture Decision Records (ADRs)

Capture one significant decision and its rationale. Use ADRs for decisions whose
constraints, trade-offs or reversal cost need durable context; ordinary local
edits and already documented conventions do not need another ADR.

For ADR writing or maintenance, read [ADR lifecycle](references/adr-lifecycle.md).
It covers existing conventions, a compact fallback template, draft iteration,
acceptance evidence, corrections, replacement and partial replacement.

Work only on the requested or affected decisions. Preserve the project's location,
format, numbering and decision authority; use the default only when no convention
exists. Reuse a draft for the same decision. Keep accepted history and distinguish
a correction from a substantive new decision.

An ADR records a decision; writing it does not accept a proposal, authorize
implementation or satisfy an unmet architecture gate. Reuse valid existing
acceptance without asking again. Recording an accepted unchanged decision stays
with this documentation owner; an actual proposed boundary change retains
[architecture triage](../modular-architecture-design/SKILL.md)'s existing owner
and exit conditions.

When relevant code or constraints differ from the recorded decision, report the
specific drift and available acceptance evidence. Do not silently rewrite the
decision to match the code or change the code merely to match the ADR.

## Inline Documentation

### When to Comment

Comment the *why*, not the *what*:

```typescript
// BAD: Restates the code
// Increment counter by 1
counter += 1;

// GOOD: Explains non-obvious intent
// This fixed window starts on the first request after the previous one expires.
// A client can spend the full limit just before a reset and again just after;
// this counter reset alone does not prevent boundary bursts.
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### When NOT to Comment

```typescript
// Don't comment self-explanatory code
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// Don't leave TODO comments for things you should just do now
// TODO: add error handling  ← Just add it

// Don't leave commented-out code
// const oldImplementation = () => { ... }  ← Delete it, git has history
```

### Document Known Gotchas

```typescript
/**
 * IMPORTANT: This function must be called before the first render.
 * If called after hydration, it causes a flash of unstyled content
 * because the theme context isn't available during SSR.
 *
 * See ADR-003 for the full design rationale.
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API Documentation

For public APIs (REST, GraphQL, library interfaces):

### Inline with Types (Preferred for TypeScript)

```typescript
/**
 * Creates a new task.
 *
 * @param input - Task creation data (title required, description optional)
 * @returns The created task with server-generated ID and timestamps
 * @throws {ValidationError} If title is empty or exceeds 200 characters
 * @throws {AuthenticationError} If the user is not authenticated
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### OpenAPI / Swagger for REST APIs

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README Structure

Every project should have a README that covers:

```markdown
# Project Name

One-paragraph description of what this project does.

## Quick Start
1. Clone the repo
2. Install dependencies: `npm install`
3. Set up environment: `cp .env.example .env`
4. Run the dev server: `npm run dev`

## Commands
| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm test` | Run tests |
| `npm run build` | Production build |
| `npm run lint` | Run linter |

## Architecture
Brief overview of the project structure and key design decisions.
Link to ADRs for details.

## Contributing
How to contribute, coding standards, PR process.
```

## Changelog Maintenance

For shipped features:

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- Task sharing: users can share tasks with team members (#123)
- Email notifications for task assignments (#124)

### Fixed
- Duplicate tasks appearing when rapidly clicking create button (#125)

### Changed
- Task list now loads 50 items per page (was 20) for better UX (#126)
```

## Documentation for Agents

Special consideration for AI agent context:

- **AGENTS.md / project rules** — Keep always-on boundaries and short pointers to the owning documents
- **Spec files** — Keep specs updated so agents build the right thing
- **ADRs** — Help agents understand why past decisions were made (prevents re-deciding)
- **Inline gotchas** — Prevent agents from falling into known traps

### Concise Development Conventions

For an accepted reusable convention, update its existing owner. Public field
behavior belongs in the API or domain contract and outcome tests; local handler
rules and rationale belong beside the code. A development guide such as
`CONTRIBUTING.md` or `docs/development.md` holds ownership, reuse entrypoints,
and cross-module constraints with links to those details. Reuse the designated
guide; create one only when requested or needed for confirmed recurring rules.

Keep a short applicability/read pointer and always-on boundaries in `AGENTS.md`;
load only the relevant guide section and source. Merge or replace stale guidance.
Do not promote unaccepted proposals, add task history to permanent rules,
catalog every helper, or append a rule for an ordinary covered change.

### Development Handoff

When preparing a development document from an unresolved proposal, apply the
[candidate proposal check](../spec-driven-development/SKILL.md#check-candidate-proposals)
before recording it as a decision. Separate the goal and confirmed constraints
from candidate means, and surface evidence-backed tensions and minimal revisions
within the documentation task. Merely recording an accepted decision does not
reopen it; document-only authority remains document-only.

When the current request prepares a substantial module, refactor or milestone handoff,
finish the requested documentation, then consult the planning owner's
[Execution Readiness Choice](../planning-and-task-breakdown/references/execution-readiness-choice.md)
for an existing execution package. It owns whole-scope feasibility, manual/automatic
entry and the optional Goal execution choice; documents alone do not prove readiness.
General handoffs do not inherit milestone-only prerequisites. Ordinary documentation,
explicit document-only scope, and already authorized execution retain their
existing workflow without an additional offer.

## Prose Review

After checking technical content, preserve names, values, units, commands, links,
conditions, trade-offs and uncertainty while removing stock phrasing and repeated
summaries. Compare edits with their sources; flag unsupported facts instead of
adding stronger guarantees. Check affected examples by inspection or an authorized,
bounded check; a documentation request does not authorize destructive commands or
unrelated execution.

## Documentation Drift

For a requested drift check or an affected document, identify what its claims
describe: current implementation, an accepted requirement, or a historical decision.
Compare those claims with the relevant code, tests, configuration and decision
evidence. A difference from code may be an implementation defect, not permission
to rewrite the requirement. State the concrete mismatch and what remains unknown.

Use Git history to locate likely changes, not to decide truth from commit order.
Changing code and docs together does not prove agreement; a newer doc may only
contain a typo fix, and newer code may preserve the documented behavior. Missing,
shallow or divergent history is a limitation, not evidence that the doc is current
or stale. Inspect content where available; report inconclusive claims explicitly.

Correct only authorized documentation. If the affected document keeps a change or
decision log, preserve its historical reasons and record substantive changes with
their date and basis using the existing convention. Do not erase that history
while polishing prose or create a new log for every edit. A drift check does not
authorize ADR revisions, code repairs, a watcher or new CI infrastructure.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "The code is self-documenting" | Code shows what. It doesn't show why, what alternatives were rejected, or what constraints apply. |
| "We'll write docs when the API stabilizes" | APIs stabilize faster when you document them. The doc is the first test of the design. |
| "Nobody reads docs" | Agents do. Future engineers do. Your 3-months-later self does. |
| "ADRs are overhead" | A 10-minute ADR prevents a 2-hour debate about the same decision six months later. |
| "Comments get outdated" | Comments on *why* are stable. Comments on *what* get outdated — that's why you only write the former. |

## Red Flags

- Architectural decisions with no written rationale
- Public APIs with no documentation or types
- README that doesn't explain how to run the project
- Commented-out code instead of deletion
- TODO comments that have been there for weeks
- No ADRs in a project with significant architectural choices
- Documentation that restates the code instead of explaining intent

## Verification

After documenting:

- [ ] Changed documentation preserves verified facts, decision scope, trade-offs and uncertainty
- [ ] Any drift conclusion compares relevant content and evidence, with inconclusive claims and historical reasons preserved
- [ ] Affected ADRs follow existing conventions; their status has appropriate evidence and replacement links preserve any still-active scope
- [ ] Requested README, API, inline or project-rule updates are accurate and linked to their existing owners
- [ ] References resolve and the requested scope is complete, without unrelated documentation or code cleanup
