# ADR Writing and Maintenance

Read this reference for an ADR task, not for every documentation edit. Keep one
record per significant decision and work on the requested or affected records.

## Establish the Convention and Evidence

Inspect the relevant project instructions, existing ADRs and any ADR configuration
such as `.adr-dir`. Reuse the location, format, filename sequence, headings and
status vocabulary. Use the existing index to find related decisions; maintain it
if affected, without creating a second registry. Conflicting conventions require
a scoped clarification, not a guessed replacement.

Separate the intended decision, its known acceptance evidence and the observed
implementation. Cite the owning specification, accepted brief, issue, conversation
or other project-recognized record where available. If an acceptance fact is
missing, mark it unknown; code, passing tests or an ADR file alone do not prove
acceptance. Valid recorded acceptance remains valid unless its scope changes or
new material evidence contradicts it; do not require fresh approval for transcription.

## Draft or Record a Decision

- State the problem, confirmed constraints and decision scope. Distinguish facts,
  assumptions and unresolved questions; do not invent options or retrospective
  rationale. Record a meaningful alternative and the trade-off when evidence exists.
- Reuse the canonical draft for the same decision as feedback arrives. An unresolved
  proposal stays `Proposed` (or the project's equivalent). Preserve rejected or
  withdrawn outcomes using the existing convention; do not mark them accepted.
- Set `Accepted` only from the project's applicable decision authority or valid
  existing acceptance. Record its scope and traceable basis within the existing
  format; an agent may decide only where that decision is already delegated.
- Acceptance and implementation progress are separate. An accepted decision can
  await implementation; a document-only task still ends with documentation.
  Do not create a second approval gate or an execution queue in the ADR.

When no convention exists, use `docs/decisions/` and the next unused sequential
number. Keep the record brief; the following is a fallback, not a required schema:

```markdown
# ADR-NNN: Decision title

## Status
Proposed

## Date
YYYY-MM-DD

## Context
Problem, scope, confirmed constraints and relevant evidence.

## Decision
Candidate choice and rationale; identify any unresolved decision explicitly.

## Alternatives Considered
Relevant options and their material trade-offs, where known.

## Consequences
Benefits, costs, risks and any conditions that would warrant revisiting the choice.
```

Use an actual date and number when writing the record. Include acceptance or
replacement references when applicable; do not copy the example's proposal status
over an already accepted decision. Optional implementation or review evidence can
be linked without claiming it grants decision authority.

## Maintain Without Rewriting History

| Situation | Action |
|---|---|
| Feedback on the same unresolved proposal | Revise its canonical draft, preserving material alternatives and open questions. |
| Typo, stale link or factual clarification with unchanged decision meaning | Correct the existing ADR; retain the original decision, date and rationale. Use version history or the existing amendment convention to make the correction traceable. |
| A substantive change to the accepted choice, scope or governing constraints is proposed | Draft a new ADR with the new evidence, trade-offs and relationship to the old record. Keep it proposed until accepted by the applicable authority. |
| An accepted replacement covers the whole old decision | Link the new ADR to the old one and mark the old one superseded with the successor reference; preserve its historical text. |
| An accepted replacement covers only part of the old decision | Link both records and name the replaced clauses or scope. Keep the remaining old decision active; do not label the whole record superseded. |
| An accepted retirement has no replacement | Use the project's deprecated/retired convention and record the scope and basis. Do not fabricate a successor. |
| Code or current evidence conflicts with an accepted ADR | Report the recorded requirement, observed state, known acceptance or exception and unresolved difference. Do not silently change the decision, downgrade its status or repair code outside the task's authority. |

A proposed successor does not supersede an accepted predecessor. A draft may cite
its intended predecessor; update the predecessor's replacement status and any
active-decision index only after the applicable replacement is accepted.
Keep old records and identifiers; do not delete history or reuse numbers. A rollback
of an accepted replacement needs its own recorded decision or the project's existing
reinstatement convention, not a retroactive claim that the replacement never existed.

## When to Revisit

Recheck relevant ADRs when the current task changes their affected contract,
dependency, constraint or acceptance evidence, or when the user requests review.
Read the related records, not the entire history. Report unresolved drift even if
document updates are outside the authorized scope. Do not install a watcher,
schedule periodic reviews, reopen unchanged accepted choices or create an ADR for
an ordinary covered edit.

Before finishing, check the affected record's evidence and status, historical
meaning, replacement scope, reciprocal links and any existing index. Distinguish
recorded acceptance, implementation facts and pending work in the delivery report.

## Background

The original [ADR design](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
explains short records, proposed/accepted status and keeping superseded decisions.
[MADR](https://adr.github.io/madr/) offers compact alternative layouts. These are
format references; the project's convention and decision authority take precedence.
