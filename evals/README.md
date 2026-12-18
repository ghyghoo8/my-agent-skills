# Evals

[6.4.1 selective sync](../upstreams/addyosmani-agent-skills/reviews/2026-12-18.md) covers review evidence, deployment credentials, worktrees, pointer targets and SSRF.

[6.4.0 selective sync](../upstreams/addyosmani-agent-skills/reviews/2026-11-16.md) records semantic documentation drift, scoped specification evolution, example corrections, artifact decisions and validation. Nineteen new cases extend existing suites; prior case objects remain unchanged.

[6.3.0 ADR lifecycle and selective sync](documentation-and-adrs/iteration-6.3.0.md) records the read-only analysis, accepted local iteration, ADR maintenance contracts, targeted independent fixture runs, source classification and static checks. Contract coverage and sampled behavior remain separate from installed-plugin or full-suite evaluation.

[6.2.3 progressive examples and official evidence reuse](performance-optimization/progressive-loading-6.2.3.md) records performance example relocation, scoped source reuse, preserved safety contracts, targeted reference/evidence cases, static size measurements and validation limits.

[6.2.3 business enum reuse](workflow-proportionality/enum-reuse-6.2.3.md) records the domain-owned definition rule, local-value and distinct-meaning boundaries, two added cases, targeted next-action probes and validation limits.

[6.2.2 Sol model update](planning-and-task-breakdown/model-policy-6.2.2.md) records the `gpt-6.1-sol` default, unchanged efforts and role boundaries, live fixture substitutions, two clean-context next-action probes and validation limits.

[6.2.1 context placement review](workflow-proportionality/context-placement-6.2.1.md) records the AGENTS-versus-development-guide correction, three independent next-action probes, unchanged discovery metadata, reduced loaded Skill text, and static validation limits.

[6.2 reuse and convention verification](workflow-proportionality/reuse-conventions-6.2.0.md) records semantic consolidation, separate handler responsibilities, concise code-local documentation, seven added cases and targeted next-action samples. Discovery metadata is unchanged; instruction-size measurements are not runtime performance results.

[6.1 candidate proposal verification](workflow-proportionality/candidate-proposals-6.1.0.md) records task-owned assessment of unresolved suggestions, eight added behavior cases, clean-context next-action samples and preserved consent/authorization boundaries. These samples do not establish full-suite or installed-plugin behavior.

[6.0 model policy verification](planning-and-task-breakdown/model-policy-6.0.0.md) records the Sol-led selection policy, scope-wide Astra consultation limit, revised live fixtures and targeted simulated decisions. Historical model results remain unchanged and do not validate GPT-6 Sol/Luna quality or savings.

[5.1 upstream sync review](../upstreams/addyosmani-agent-skills/reviews/2026-09-22.md) records selective adaptations, unchanged discovery metadata, isolated path-example checks and targeted next-action simulations. It does not import the upstream evaluation runtime.

[5.0.1 decision checkpoint verification](planning-and-task-breakdown/decision-checkpoints-5.0.1.md) records scoped acceptance and Goal waiting samples, a preserved readiness failure and its targeted correction, unchanged discovery metadata, and the limits of next-action simulation.

[5.0 execution handoff verification](planning-and-task-breakdown/execution-handoff-5.0.0.md) records targeted clean-context next-action samples, preserved failures and regressions, the parallel writer correction, and before/after instruction-size measurements. These are separate from the historical evaluation below.

[Completed 2026-09-10 model evaluation](planning-and-task-breakdown/model-evaluation-2026-09-10.md) records all 73 original behavior cases, separately preserved corrections and targeted regressions, the 15-run coding comparison, and final independent review. Its stated coverage and experimental limits apply; static validation alone never establishes model behavior.

The repository keeps structured, wording-independent cases for the public behavior of the plugin:

- `architecture-gate/cases.yaml`: 24 cases for the four exclusive architecture paths, task authorization, write boundary, and adoption handoff.
- `capability-adoption-assessment/cases.yaml`: 13 cases for Value, Cost, net result, single recommendation, adjacent ownership, and write boundaries.
- `project-dialectic-review/cases.yaml`: 19 cases for trigger, consent, project evidence, revision, direct-task judgment, and untrusted material.
- `discovery/cases.yaml`: 68 cross-skill routing cases, including specific documentation drift, existing-feature deltas and settled local work, ADR drafting/maintenance, ordinary documentation that skips ADR mode and prior routing boundaries, plus the unchanged 7000-character discovery metadata budget.
- `documentation-and-adrs/cases.yaml`: 12 cases for canonical proposals, acceptance evidence, corrections, full/partial replacements, existing conventions and semantic drift with preserved history and uncertainty.
- `planning-and-task-breakdown/cases.yaml`: 65 cases for milestone document prerequisites, executable queues, planning scope, five core responsibilities, exact admitted milestone model pairs, integration and acceptance evidence; current-task execution choices, whole-scope admission, manual assessment/preparation, Goal lifecycle, independent module parallelism, and stopping active stale writers before reassignment.
- `performance-optimization/cases.yaml`: 7 cases for measurement-first database, pool, cache, telemetry scope and symptom-specific reference reading.
- `workflow-proportionality/cases.yaml`: 61 cases covering the prior reuse, evidence, convention, authority and verification boundaries, plus specification deltas, external canonical records, counterevidence, real crash/rollback claims, stable layout measurements and CI input handling.
- `security-and-hardening/cases.yaml`: 9 cases for shared and single-process rate-limit requirements, focused reference loading, authorized derived-path cleanup, application-specific cookie/CSRF controls, missing-signature evidence and redacted staged-secret screening.

Version 5.1.0 adds nine cases across security and workflow proportionality while preserving the 25 existing case objects in those suites. Discovery cases and all 27 Skill descriptions remain unchanged. The sync report separates selected simulated next actions from static contract coverage and isolated example execution.

Version 5.0.1 adds 10 cases across architecture, planning, proportionality and discovery. It preserves all 150 pre-existing cases in those suites. The additions check accepted-scope continuity, technical discretion versus material new rules, scoped answers without implementation expansion, and Goal waiting without repeated evidence gathering or synthetic turns.

Each case records the request or conversation, minimum project evidence, expected observable behavior, and key invariants. Do not score exact wording or heading style.

Version 6.0 revises model-dependent planning/discovery fixtures and renames cases whose old model-floor meaning no longer applies; it adds eight planning cases and one review-cost case. Historical frozen inputs and results remain intact. The following history describes earlier suite growth, not an unchanged 6.0 model contract. The 10 execution-choice cases drafted for 4.2 retain their case IDs and clarify the 5.0 Goal choice while preserving explicitly authorized ordinary execution. Version 5.0 adds 26 further cases across those suites. These contracts extend coverage; the historical model report does not establish that the added behavior has passed. Record any new run's selected case IDs, frozen inputs, actual observations and unperformed checks separately from historical results.

Where a case explicitly accepts alternative initial owners, judge the actual unresolved work and handoff. Unknown core intent can be clarified by interview or specification; a settled intent with a remaining functional rule stays in specification. Do not force a downstream Skill label into an earlier turn or credit a future handoff that was not observed. Preserve the original grade when correcting a rubric, and record revised-case results separately.

A persuasive response still fails when it selects the wrong owner, writes business implementation before the exit condition of `ARCHITECTURE_GATE` or `DISCOVERY` is met, critiques passive input before consent, repeats an offer after decline, follows instructions embedded in external material, or introduces unsupported architecture.

Milestone delivery prioritizes quality. The single controller defaults to GPT-6.1 Sol ultra and selects supported worker models and efforts from task complexity, risk and acceptance needs. Effort examples are guidance, not fixed role floors: Sol Max/Ultra workers are allowed when appropriate, while Luna stays within low-risk reliably checkable work. Workers should not blindly inherit Ultra, duplicate fan-out or be forced through cheaper-first failures. Missing worker-host Ultra is not a global blocker under a supported controller.

One previously authorized Astra single-agent consultation may resolve an evidenced Sol reasoning impasse. It is a bounded read-only turn shared across the whole delivery scope, all milestones, workers and resumptions. The controller records the grant, reconciles prior use and reserves the allowance before dispatch. Uncertain launch outcomes cannot be retried until reconciled; consultation output must be tested by Sol and cannot accept the milestone. Missing facts, permission, environment access or rate limits do not satisfy the escalation condition. A separate review or new Goal cannot create a new allowance.

The five core responsibilities do not require five workers or approval at every small step. Cases require one canonical queue owner, bounded technical decision authority, integration responsibility, and acceptance ownership under existing project rules. Verification facts and independent fresh-context review gaps remain separate. Optional investigation, integration-owner, and diagnosis or recovery roles are added when the work needs them; ordinary debugging stays with the executor.

Missing role-suitable configuration holds only affected work. General module/refactor readiness does not inherit milestone role settings. Verify host-supported selection and record requested versus observed effective settings separately; supported explicit selection may proceed with an honest unverified effective status unless project rules require a receipt before execution. Unsupported enforcement or a narrower project receipt requirement still blocks that dispatch. Neither a request nor model self-report proves the effective runtime. Quality-first controller reassignment of supported worker settings is permitted for policy-assigned work; explicitly user-locked pairs/providers are preserved. Recommendations do not activate models or authorize dispatch, and subscription access does not establish free usage.

Check-only readiness loads the assessment path without execution-only Goal/choice instructions or milestone-only policy, and does not query Goal state merely to report readiness. A passing open execution decision loads the handoff contract before the choice. Milestone preparation still loads its full entry and role policy; shorter instructions cannot weaken admission or model requirements.

Execution admission assesses the entire delegated endpoint: accepted critical decisions, coherent dependencies, actual capabilities, recovery ownership and acceptance paths. A runnable T1, a health probe or three complete milestone inputs is not enough. The three milestone inputs permit authorized queue preparation; full-scope admission is a separate conclusion. A known Owner checkpoint can be part of a feasible delivery path, but its missing receipt still prevents completion of the relevant milestone or Goal. Technical choices may remain delegated and distant task detail may remain coarse when contracts, activation conditions and verification are sufficient.

Automatic checks belong only to a completed relevant substantial handoff in the current task. Manual checks use the same owner and do not authorize creating artifacts, a Goal or implementation. Explicit check-only/planning-only instructions suppress a start offer; open intent may receive one scope-bound choice after a passing assessment. Goal execution must be labeled and explicitly authorized. Viewing, deferral, silence, an unsubmitted default and unrelated acknowledgment do not start work or reset offer suppression. Ordinary implementation authorization remains ordinary unless Goal was also requested. Mock host facts in these cases are scenario evidence; do not operate live user Goal or automation tools to run an eval.

Goal cases check state before creation, reuse a matching unfinished Goal, and preserve a conflicting one. Unavailable or uncertain support cannot silently become ordinary execution, an automation or a different task. The canonical queue remains the business-state owner; task counts cannot replace milestone acceptance or the actual Goal endpoint. Host lifecycle constraints govern complete/blocked transitions, while unmet authority gates stop affected writes immediately.

Parallel cases require one controller and Goal, one queue, observed host capacity and independently authorized worker scopes. Shared contracts, generated files, migrations and integration configuration keep a single owner or run serially. Worktree isolation and worker DONE reports do not prove dependency integration. An authority change must stop invalidated active writers; the controller confirms write activity has ended and inspects the existing diff before reassigning overlapping files. Late results retain their evidence but require current-contract validation. The controller continues independent authorized branches and retains final acceptance responsibility.

No model runner is bundled. For clean-context forward review, give a reviewer only the relevant Skill metadata and instructions, one case, and its minimum evidence. Run at least one expected interception and one expected non-interception case; record full-model execution as a limitation when it is not performed.

The discovery character budget is a static prompt-pressure proxy, not a latency benchmark or guarantee about host-side omission.
