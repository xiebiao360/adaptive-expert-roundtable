---
name: adaptive-expert-roundtable
description: Orchestrate a cost-aware multi-model expert roundtable for requirements, plans, architecture, strategy, and consequential decisions. Use when the user asks multiple models or expert roles to discuss, debate, challenge, or reach a recommendation, including topics that may need shared evidence from repositories, web sources, documents, data, logs, or runtime systems.
---

# Adaptive expert roundtable

Run a hub-and-spoke meeting: independent experts advise; the current session moderates, shares objective evidence, controls escalation, and owns the final judgment. Prefer direct child Pi calls over `/workflow` unless the approved meeting exceeds six experts, two debate rounds, or needs durable background orchestration.

## 1. Frame and recommend

Extract the decision, alternatives, constraints, stakes, reversibility, uncertainty, and information sources already available. Ask only for missing decision-critical context.

Classify the topic and recommend a panel:

| Level | Use when | Initial panel | Evidence acquisition | Deliberation |
|---|---|---|---|---|
| Light | Narrow, reversible, few dependencies | 2 experts | Moderator, optionally 1 owner | 1 independent round |
| Standard | Several stakeholders or trade-offs; moderate uncertainty | 3 experts | 1-2 owners with disjoint domains | 1 independent round; targeted challenge only if needed |
| Deep | Cross-domain, costly to reverse, high uncertainty, security/compliance/financial impact | 4-5 experts | 2-3 owners with disjoint domains | Independent round, targeted cross-examination, red-team if material |

Choose roles for the decision rather than filling a fixed roster. Common roles include product/customer, domain operations, architecture, data, security/privacy, compliance/legal, finance, delivery/SRE, and adversarial reviewer. Every role must own a distinct decision criterion.

Choose task-capable, authenticated models within the user's current Pi model scope and availability constraints; do not hardcode providers. Prefer different model families when practical, but family diversity does not guarantee independent errors or better answers. Route cheap/fast models to evidence inventory, capable models to domain analysis, and a capable different family to adversarial review when available. Keep the current model as moderator unless the user requests otherwise. A single-model panel with isolated role-specific calls is valid: disclose it as multi-agent, not multi-model, with potentially shared blind spots; claim neither equivalence nor inferiority without task-specific evidence.

Before any child model call, present one compact proposal containing:

- recommended level and why;
- each expert's role, question, model, and information access;
- evidence owners and their non-overlapping domains;
- planned rounds and estimated child-call count;
- escalation cap and whether additions require confirmation;
- a cheaper and a deeper alternative.

Use `ask_user` for one batched confirmation when available. Put the recommended configuration first. Let the user approve it, choose cheaper/deeper, or customize roles/models/access. Default to confirming every added expert; offer pre-authorization only up to an explicit expert/round cap. Completion criterion: the user has approved the initial panel, access plan, and escalation policy.

## 2. Build shared evidence once

Separate **facts** from **opinions**. Share facts before deliberation; keep first-round opinions independent.

Create a temporary roundtable workspace for Standard and Deep meetings, preferably under `${TMPDIR:-/tmp}/pi-roundtable-${PI_SESSION_ID}`. Light meetings may keep a short packet in the parent context. Maintain:

- `brief.md` — decision, alternatives, constraints, and success criteria;
- `evidence-index.md` — fact ID, concise claim, source/path/query, confidence, owner, and freshness;
- `evidence/<domain>.md` — bounded excerpts, calculations, and source pointers for one domain;
- `gaps.md` — unresolved decision-critical questions and assigned owner.

Partition acquisition by source or domain so exactly one owner performs each expensive search, repository trace, document read, database query, or log investigation. Use the tools and domain skills the topic warrants:

- repository evidence: targeted `rg`/read/git inspection before broad scans;
- current external facts: search once, prefer primary sources, and source-check consequential claims;
- documents/data/logs/runtime: use the relevant read-only integration and record the exact query or reference;
- experiments or mutations: propose them separately and obtain approval before changing code, data, or environments.

Evidence owners research until every decision criterion has credible support or an explicit unknown. Consequential contested claims need a primary source or two independent sources. Store conclusions and decisive excerpts, not raw dumps. Record searches that found nothing so later experts do not repeat them.

Each expert receives `brief.md`, `evidence-index.md`, and only the domain packets relevant to its role. Give source pointers for optional deeper reading. An expert checks the index before acquiring more information; any new lookup must close a listed gap. During parallel rounds, experts return an **evidence delta** instead of concurrently editing shared files. The moderator deduplicates and merges deltas between rounds.

Completion criterion: every decision criterion maps to evidence or a visible gap, expensive acquisition has one owner, and the common packet contains no expert recommendations.

## 3. Run independent advice

Prefer model-pinned named `subagent` definitions when they already match the approved roles. Otherwise spawn isolated child Pi processes directly. Write each prompt to a temporary file rather than interpolating the topic into shell commands, then run a non-persistent child with the approved model:

```bash
pi -p --no-session --model <provider/model> @<expert-prompt.md>
```

Select the narrowest sufficient runtime context per expert:

- unrelated-to-repo discussion: neutral temporary cwd and `--no-context-files`;
- repository/domain discussion: project cwd and relevant context files;
- tools: an allowlist matching the approved access plan; use `--no-tools` only when evidence is already sufficient;
- skills/extensions: retain only those needed for the expert's assigned sources.

Run first-round experts in parallel after the common evidence packet is ready. For Standard and Deep, include a brief premortem in the same call before the recommendation: assume an option failed and name one plausible failure mechanism and the assumption to check. Treat this as a hypothesis, not evidence; it supplements rather than replaces red-team review. Light skips it unless material risk warrants it.

Ask experts to make the strongest evidence-supported case from their assigned perspective, while remaining free to reject it. Role advocacy never requires inventing support or defending a disproven claim. Ask each for:

1. recommendation and decision criteria;
2. reasoning tied to fact IDs or exact sources;
3. assumptions and evidence delta;
4. strongest objection to its own position;
5. confidence and what would change its mind.

Let experts investigate deeply enough to satisfy their assigned criteria, but keep returned opinion summaries compact: roughly 400 words at Light, 600 at Standard, and 800 at Deep. Tool transcripts and raw evidence stay outside the shared discussion context.

Completion criterion: every approved role has answered, cited shared evidence, separated assumptions from facts, and exposed its strongest counterargument.

## 4. Moderate and escalate selectively

Merge evidence deltas, then produce a claim matrix: agreement, disagreement, supporting fact IDs, confidence, and decision impact. Share this distilled matrix in later rounds rather than full transcripts. Judge by evidence and decision criteria, not vote count or model prestige; self-reported confidence is not calibrated probability.

Before accepting consequential consensus, check its decisive shared assumptions against the evidence index. Agreement or rising confidence without new support can reflect shared blind spots, but is not proof of false consensus. Investigate only material gaps, within the approved cap.

Escalation is warranted only when one of these is material to the decision:

- an unresolved factual gap;
- high-confidence experts disagree;
- a newly discovered domain is unrepresented;
- a safety, compliance, operational, or financial risk lacks an owner.

For an addition outside the approved cap, ask the user with the proposed role, model, exact question, needed access, and incremental call count. Within a pre-authorized cap, add the smallest missing role. New experts receive the brief, current evidence index, relevant packets, and the specific disagreement—not the entire transcript.

Use targeted cross-examination: ask only the experts on opposite sides to answer the decisive challenge. Where useful, replace author/model names with neutral claim labels in the challenge packet; retain fact IDs, relevant domain constraints, and the moderator's attribution map. This reduces identity cues, not guarantees anonymity. Require replies to identify the exact claim challenged and any evidence or assumption that justifies changing position.

Stop when the disputed claim is resolved, becomes an explicit unknown, or no new decision-relevant evidence appears. Record a primary `stop_reason`:

- `resolved`: material disputes have evidence-backed resolutions; unanimity is unnecessary;
- `diminishing_returns`: another round is unlikely to add decision-relevant evidence or arguments;
- `genuine_disagreement`: remaining conflict is a trade-off between explicit values or constraints; present the alternatives and their assumptions for user choice;
- `cap_reached`: the approved expert/round/cost cap prevents further work; retain all unresolved gaps.

An unresolved factual gap is an unknown, not a value disagreement. A third round or more than six experts requires fresh user approval and usually merits `/workflow`.

Completion criterion: each material disagreement is resolved, explicitly accepted as uncertainty, or presented to the user as a decision fork, and the stop reason is recorded.

## 5. Close the meeting

Before finalizing the memo, the moderator checks decisive recommendations within the existing synthesis step, without a mandatory extra call:

- **Counterexample check:** Could the stated prerequisites all hold while the intended outcome still fails? If a plausible counterexample fits the evidence, identify the missing condition and either verify it within the approved cap or qualify the recommendation with that unresolved prerequisite. Distinguish permission to proceed from proof that the intended outcome has occurred.
- **Support check:** Read what each cited fact actually supports; a fact ID alone is not validation. For decision-relevant claims such as “necessarily,” “sufficient,” “cheapest,” or “fastest,” verify the source supports that strength and scope. Otherwise narrow the claim, label it as a conditional judgment or unverified assumption, or omit it.

Return a decision memo with:

- approved panel, models, rounds, and evidence access used;
- recommendation and decision rationale;
- consensus and material dissent, preserving objections not resolved by evidence;
- evidence table with confidence and source references;
- trade-offs and rejected alternatives;
- unresolved assumptions, risks, and a low-cost next-validation candidate, identifying unverified cost assumptions rather than claiming an unsupported cheapest option;
- `stop_reason` and its rationale, plus what evidence or changed constraint would alter the recommendation.

Distinguish sourced facts, expert judgments, and moderator judgment. Each decision-relevant factual claim in the memo needs a fact ID/source reference or an explicit unverified label. A new consequential claim introduced during synthesis goes back to verification within the approved cap, or remains an unknown that limits the recommendation. Do not manufacture consensus. Report the temporary evidence workspace path when it may help follow-up; otherwise remove it after the final memo.
