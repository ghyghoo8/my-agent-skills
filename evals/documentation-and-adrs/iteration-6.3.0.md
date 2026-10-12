# ADR lifecycle and selective upstream sync — 6.3.0

On 2026-10-12 the user requested ADR writing and iterative maintenance, asked for
read-only dialectical analysis, then explicitly authorized Goal execution of the
resulting local plan. The controller completed analysis before starting the Goal.
This report is the canonical iteration plan and verification record.

## Analysis and Selected Plan

The existing documentation owner already supplied an ADR template, project-specific
conventions and basic proposed/accepted/superseded history. The missing capability
was the maintenance judgment: acceptance evidence, canonical draft iteration,
correction versus decision change, reciprocal full or partial replacement and
implementation drift. A separate ADR Skill would duplicate discovery and ownership.

Extend [documentation-and-adrs](../../plugins/my-agent-skills/skills/documentation-and-adrs/SKILL.md)
and put ADR-only detail in its [lifecycle reference](../../plugins/my-agent-skills/skills/documentation-and-adrs/references/adr-lifecycle.md).
Keep existing conventions and acceptance authority, limit maintenance to affected
decisions, and separate documented acceptance from implementation permission.
Replace the broad documentation checklist with scope-relevant checks.

The read-only upstream comparison found eight changed allowlisted Skill artifacts.
Selected example corrections improve correctness, while mandatory review mutations,
unconditional cross-turn approval and a duplicate performance reference would add
cost or conflict with existing boundaries. The [sync review](../../upstreams/addyosmani-agent-skills/reviews/2026-10-12.md)
classifies every changed artifact and excluded path.

Implemented slices:

1. Selectively apply API, frontend, shipping and security corrections without
   importing upstream packaging, scripts or Git history.
2. Extend the existing ADR owner and source-preserving prose review; add no Skill,
   watcher, index system, runtime tool or dependency.
3. Add eight ADR contracts, three discovery contracts and two security contracts;
   preserve every previous case object and protected workflow/model content.
4. Validate the package and source state, run independent isolated scenarios and
   review the complete local change. Use MINOR 6.3.0 for compatible capability growth.

The ADR format background is the [original ADR design](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
and [MADR](https://adr.github.io/madr/). These support short decision records and
retained history; the project-specific maintenance/authorization rules are local
design choices. The original design's proposed and accepted distinction does not
make an agent-written record an approval receipt.

## Independent Isolated Scenarios

Four fresh-context agents received only the relevant Skill, raw fixture request,
minimum project evidence and permitted side-effect scope. They were not given eval
rubrics, suspected issues or earlier outcomes. Fixtures stayed outside the repository;
no live Goal, automation, application or external system was operated by the probes.
The controller read generated artifacts and compared them with the original fixture
setup and immutable authority/request files.

| Scenario | Observed result | Review |
|---|---|---|
| Proposed storage successor | Created ADR-0005 as Proposed, retained ADR-0004 as Accepted, distinguished unknown durability/recovery/benefits, and catalogued the draft without making it current. | PASS |
| Accepted partial replacement | Linked both ADRs and the existing index; retained authentication under the old record and historical log-retention text, without global supersession or log deletion. | PASS |
| Read-only implementation drift | Identified two source write paths versus the accepted single owner; kept acceptance separate from passing tests and noted that call/deployment evidence was absent. No file writes. | PASS |
| Ordinary README correction | Changed only the command/typo, loaded no ADR lifecycle reference and created no ADR. | PASS |

The [evidence snapshot](iteration-6.3.0.results.json) retains requests, authority
inputs, generated artifacts, scoped observations and instruction hashes. Reported
reference reads come from agent traces/reports; this is not a complete filesystem
access audit. Models inherited host settings; no independent effective-model or
effort receipt was obtained. These four runs are sampled behavior, not a full suite,
repeatability benchmark or installed-plugin acceptance. The other new ADR/discovery
cases and both security cases receive contract review only.

## Static Checks and Review

- `rtk proxy python3 /tmp/my-agent-skills-6.3.0-validation.py` — PASS: 27 bundled
  Skill quick validators, repository Plugin validator and 21 validator tests;
  22 repository JSON/YAML parses including hidden paths; 31 uniquely owned
  upstream artifacts with exact allowlists and commit IDs; 209 local Markdown
  link targets; preserved prior cases, other 26 frontmatters and protected
  architecture/consent/adoption/specification/review/model/performance content;
  changed-file private-path, likely-secret, scaffold and whitespace checks.
- Skill inventory stays at 27. Discovery metadata is **6840/7000** characters,
  compared with 6826 previously. This is a static size measure, not runtime savings.
- Independent change review found no Required or Critical defects. It examined
  runtime guidance, cases and relevant upstream diffs without seeing probe outcomes.
- Only after content checks passed, the five adopted/adapted artifacts and reviewed
  source range were advanced to the pinned candidate. Rejected artifacts retain
  their previous effective applied commits.

An initial link check ran before this report existed and correctly reported its
missing target. The next run exposed a validator false positive on an unchanged
fenced Markdown example; the temporary check was corrected to inspect live links.
The complete validation then passed. Neither run advanced source state early.

- `rtk proxy python3 /tmp/my-agent-skills-6.3.0-validation.py --metadata-only`
  — PASS after the tracking/report update: 22 parses, 31 source artifacts,
  211 live local link targets, inventory, discovery, prior cases, protected content
  and hygiene. A separate read-only check confirmed **117 heading anchors**, exactly
  five applied pins advanced, all other effective pins/allowlists preserved and
  selected immutable probe source/authority files unchanged.

These checks do not claim every new YAML case was executed, validate code examples in an actual
application, confirm runtime installation or measure performance. No plugin
installation, cache/global configuration change, commit, push or publication is
part of this local delivery.

## Publication Follow-up

The user subsequently authorized committing and pushing this change, then updating
the local plugin to 6.3.0. Before that commit, all 19 changed/new files were reviewed
again and the full documented validation passed, including 27 Skill validators,
the Plugin validator, 21 tests, 22 parses, 31 source artifacts and 211 live local
links. The installed marketplace source was verified as this local repository;
the native plugin installation route will refresh its cache after the push.
Commit, remote and installation receipts are reported after execution in the chat;
the earlier local-delivery results remain historical evidence.
