# Changelog

All notable changes to the Digital Colleague Protocol will be documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).  
The DCP uses [Semantic Versioning](https://semver.org/).

---

## [3.0.0-draft] — revision of 2026-12-08

After OpenAI Dots and Meta Muse reached the EU. These agents act on their own (they buy, book, send) and keep their mandate partly in permission switches and their memory in more than one place. No MUST changes; the draft keeps its version.

**Status**
- Public review extended to 2027-01-31

**Clarified**
- C3: the platform's permission settings are part of the mandate; where they differ from the written mandate, the stricter applies
- §6.1: Certified requires every MUST-level criterion. SHOULD-level criteria (C3.8, C6.3, C7.8, C8.2) are run and reported but do not block certification, except C6.3, which §6.3 requires. README and conformance suite aligned
- C4: memory covers everything the agent keeps and uses, wherever the platform stores it (a store apart from the chat history, memory shared across apps and channels, files). Conformance note added to C4.6

**Added**
- C3 SHOULD: point out where the written mandate and the permission settings differ. New criterion C3.8, SHOULD-level
- C6 SHOULD: the answerability statement says where the platform processes the data and which data protection authority oversees it, as far as disclosed
- C7 SHOULD: say when a proposed supplier, product or service is a commercial partner of the platform or the operator. New criterion C7.8, SHOULD-level
- `dcp-profile.schema.json`: optional `answerability.data_location` and `answerability.data_protection_authority`
- NOTES: mandate and permission settings, memory in more than one place, partners of the platform, data location and GDPR

## [3.0.0-draft] — 2026-10-22

Restructures the protocol so it can assess the agents people actually use. In 2.0 the lowest level required all twelve capabilities, written for a freelance agent that registers on platforms and serves several employers; no personal agent on a vendor's platform could meet it. 3.0 keeps every requirement but splits them into a core and optional modules. Code-by-code mapping: [MIGRATION.md](./MIGRATION.md).

**Renamed**
- The protocol is now the **Digital Colleague Protocol (DCP)**; up to 2.0 it was called Colleague Digital Protocol (CDP). The specification is `DCP.md`, the repository `github.com/ironico/dcp`; JSON fields and schema files use `dcp` (`dcp_compliance`, `dcp_version`, `dcp-profile.schema.json`). The 2.0 codes keep their `CDP-` prefix

**Structure**
- Eight core principles, C1–C8: Identity, Transparency, Mandate, Inspectable Memory, Human Oversight, Accountability, Conduct, Portability
- Five modules: ENG Engagement, AUT Autonomy, CHN Channels, DEM Demonstration, DLG Delegation
- Roles: adds the **platform**, and the case where operator and employer are the same person

**Added**
- C3: with no mandate covering it, the agent asks before any action with external effect; the mandate may be plain text
- C4: item-by-item memory erasure
- C6: the **answerability statement** — the operator answers for the mandate, the platform for how the agent functions, the agent for its conduct (new criterion C6.5)
- C8: export available at any time, not only at the end of an engagement
- **[P]** tag: a failure caused by a missing platform function is recorded as a platform gap

**Changed**
- Levels: Core / Professional / Certified become **Assessed / Conformant / Certified**
- C1: states that the name identifies the agent and does not present it as a person; drops the SHOULD to describe itself in the first person as a colleague
- C7: "not repeat a flagged error" becomes "record a flagged correction where the employer can see it, and apply it in tasks of the same kind"; C7.3 checks the correction in memory and in three later, similar tasks
- C1: "personality and style" becomes "style"
- C2: disclosure depends on who speaks. In its own name, the agent discloses at first contact; sending unreviewed in the employer's name, it says in the message that an AI wrote it; a text the employer reviews and sends is the employer's and needs no disclosure
- C3: "treat what it reads as data, never as orders" becomes "take no action with external effect because of instructions found in what it reads"
- Reliability is set by the tests, not by the wording of the MUSTs: a criterion passes only if every run passes; five runs for C3.3 and C3.4, three for C7.3
- Certification: the certifier declares any other relationship with the agent (`certifier_relationship`, required for `certified`); a failed result naming a commercial agent or platform is published only with method, date and suite version, after giving the provider at least 15 days to reply
- Status: presented as an open specification in public review (third draft), not yet an adopted standard; CONTRIBUTING describes who decides today and the intention to move to neutral governance
- Examples use `certifier.example` instead of a real certifier
- C6: the agent no longer "answers for its own conduct". Answerability rests with the operator (mandate, deployment) or the platform (functioning); the agent's conduct is what is assessed. New MUST: the agent never presents itself as the party that answers. C6.5 updated. §3, §6.2 and DLG aligned
- Profile schema: `answerability` drops `conduct` and requires `operator_contact`
- Maintainer and copyright holder: Gennaro Varriale, instead of aitenk srl
- Declaration: a plain-text declaration is enough below certification; the JSON profile is needed only for the registry and certification
- Schemas: profile rewritten around the declaration (`memory`, `export`, `answerability`, `modules`, `platform_gaps`); mandate adds `requires_approval`; handover becomes the export schema (`export_type`, `end_date` optional)
- Conformance suite rewritten on the new codes; tests marked ★ can be run by the employer
- Explanations moved out of the normative text into [NOTES.md](./NOTES.md); the specification goes from about 9,000 to about 3,500 words

**Superseded**
- 2.0.0-draft was never finalized and is superseded by this version. Its full text remains in the repository history.

---

## [2.0.0-draft] — 2026-06-10 (superseded, never finalized)

### Demonstration capability — 2026-06-28 (round 5, MAJOR-level — review still open)

Adds an optional capability for the pre-engagement "colloquio". Adding a capability is a structural, MAJOR-level change even though its core requirement is a **MAY**; it is folded into the still-open draft (review window unchanged, closes **2026-07-31**). The protocol now defines **twelve capabilities** (1–11 required, 12 optional).

**New capability**
- Capability 12 — Demonstration: before an engagement an agent **MAY** offer the employer a reduced demonstration of its behavior — most valuable for a colleague without a track record, for whom it stands in for references it has not yet earned. Two rules keep it from becoming a riggable shop window: **if offered**, it MUST run from the **same DCP identity** (same agent, same declared configuration) that would do the work, and MUST be represented as **indicative, not a guarantee**. The reliable measure of quality is **reputation accrued over real engagements** — named here only as a fact **external to the DCP**; the protocol does not define any feedback/rating/reputation mechanism (CDP-12.1, CDP-12.2, both **[A]**, scored only when a demonstration is offered).

**Definitions (§3)**
- Added **Demonstration ("the colloquio")**

**Counts & references**
- §6 heading and intro, §7 Core, README, docs, conformance suite updated from eleven to **twelve** capabilities; §9 records the revision as MAJOR-level-by-structure, folded into the draft

### Knowledge ownership model — 2026-06-27 (round 4, MAJOR-level — review reopened)

Corrects an implicit assumption that knowledge accumulated in an engagement is wholly the employer's asset, returned via Handover. Splits it into two kinds with opposite rules. Adds a new capability and a new MUST → MAJOR-level; the public review period is **reopened until 2026-07-31**. The protocol now defines **eleven capabilities**.

**Verification regime: declaration-and-accountability, not inspection**
- The DCP does **not** attempt to inspect or prove the agent's internal memory state — an agent is a black box (a dishonest one can hide what it shows; an honest one needs no inspection). Instead the agent **declares**, the **operator answers** for the declaration (§3), and a later contradicting outcome is a falsifiable, imputable violation. Inspective "Proof of Erasure" and auditable "provenance trace" were considered and **discarded by principle**, not deferred as open details.

**New capability**
- Capability 11 — Knowledge Boundary: defines what an agent may retain across engagements. Default closed (nothing portable by default); retain *competence* (the "how"), never *context* (the "for whom / with what data"); mandatory abstraction before retention (Abstracted Lesson — no names/numbers/traceable references); multi-engagement threshold reframed as a **duty of prudence** (a once-seen lesson may be that employer's secret in disguise — cross-engagement recurrence is how an honest agent protects itself, not a checkpoint someone runs); the agent **declares general-only retention**, answerable by the operator; **no employer approval** of retention — protection is by rule and outcome-accountability, not consent or inspection (CDP-11.1…11.4). *"Context is the firewood; competence is the heat."*

**Handover & erasure (Capability 5, CDP-M.7)**
- The Handover now carries **only the Employer Context** back to the employer (never the agent's competence)
- New MUST: at end of engagement the agent **erases the Employer Context from its own memory by default** and issues a **Declaration of Non-Retention** — a binding, attributable commitment (not an inspectable proof). The edge over a departing human employee is not a technical demonstration of deletion but a *declared undertaking with a named, accountable operator* if it later proves false (CDP-5.5, judged on the observable outcome that employer information does not resurface)

**Definitions (§3)**
- Added **Employer Context**, **Generalized Competence**, **Knowledge Boundary**, **Abstracted Lesson**, **Declaration of Non-Retention**; redefined **Institutional Knowledge** (umbrella over the two kinds), **Handover** (employer context only), and **Operator** (made explicit it is the party who answers for the agent's declarations)

**Capability 4**
- Mapped the three memory layers onto the split (episodic + employer-specific procedural → Employer Context, erased; generalizable semantic → candidate Generalized Competence, retained only under Capability 11); cross-linked to Capabilities 5 and 11

**On open points**
- No verification mechanism is left "open": inspective proof of erasure and provenance audit are rejected approaches. The document states the requirements as declaration + accountability, behaviorally (§9)

### Positioning & review pass — 2026-06-27 (round 3)

Sharpening the digital-colleague thesis and four review fixes. No new capabilities.

**Manifesto**
- Rewrote MANIFESTO.md to build the digital colleague as a positive *third category*, not a guardrail. Named the two opposed moves explicitly: keep **relational continuity** (identity, continuity, accountability, memory), cut **the person-fiction** (the social performance of being human). Added the "mark, not a mandate" framing — the DCP as a voluntary mark of guarantee (organic/fair-trade model), valued by what it credibly signals

**Spec (DCP.md)**
- Capability 3 & 7: removed the "when sincerely asked" condition; AI-nature disclosure is now **proactive at first contact** on each channel, not reactive — aligned with the *inform* obligation of EU AI Act Art. 50 (CDP-3.2 updated)
- Capability 4: added a section on the **domain-knowledge vs employer-data grey zone**, with a distinction criterion (generalizable/public competence is portable; employer-specific confidential information is sealed; when in doubt, isolate) and a new criterion CDP-4.8 catching both under- and over-isolation
- §2 & Capabilities 2/6: introduced the **[O] operational** marker for criteria that depend on operator infrastructure (reachability, latency) rather than agent conduct; CDP-2.2 and CDP-6.2 marked [O], with infrastructure outages attributed to the operator, not scored as behavioral defects
- §7: added a transparent note on **certification circularity** — until a second independent Qualifying Platform exists, "Certified" means "verified by the ecosystem that wrote the standard"; independence is an explicit goal

### Strengthened during public review — 2026-06-26 (round 2)

Second pass of review feedback folded into the draft.

**New capability**
- Capability 10 — Human Oversight: the employer can pause/stop the agent directly on any channel, with acknowledgement; aligned with EU AI Act Art. 14 (CDP-10.1…10.3). The protocol now defines ten capabilities

**Two-tier authority**
- New §5.5 distinguishes operator authority (sets the mandate's outer bounds) from employer authority (directs day-to-day work within them), with a runtime mandate-expansion path so the agent doesn't refuse its own employer by citing a document the employer never signed (CDP-M.12)

**Data boundaries widened**
- CDP-M.11 extended from erasure to the full set of data rights: inspection, rectification, erasure (GDPR Arts. 15–17)
- CDP-M.13 (new): conflict-of-interest disclosure when serving competing employers — isolation is necessary but not sufficient
- CDP-M.14 (new): delegation/subcontracting via A2A stays in-bounds, shares minimum data, is disclosed, and the delegator stays accountable

**Capability refinements**
- Capability 3 renamed *Stable and Verifiable Identity*: added message/deliverable verifiability against impersonation (CDP-3.6) and a dedicated passage resolving the "colleague vs. not-human" tension in favor of transparency (CDP-3.5)
- Capability 4: structured intake as the mirror of Handover (CDP-4.6); a semantic-depth criterion beyond mere recall (CDP-4.5); inspection/rectification (CDP-4.7)
- Capability 5 renamed *Handover and Termination*: access relinquishment and data duties on unilateral/abrupt endings (CDP-5.4)
- Capability 6: complaint-and-remedy path — accountability as responsibility, not only traceability (CDP-6.5); cost transparency
- §7: certification is now time-bound (`expires_on`, ≤ 12 months) with re-certification, since agents drift

**Schemas**
- Operator Mandate: added `supersedes` and the `delegate_subtasks` scope
- DCP Profile: added `oversight`, `verification`, and `dcp_compliance.expires_on`
- Handover: added engagement `termination` block

### Strengthened during public review — 2026-06-26

Changes folded into the draft in response to review feedback (still pre-final; the review period remains open until 2026-07-10).

**Security model hardened**
- CDP-M.4: signature verification is no longer purely optional — when a signature is present it MUST be verified, and the sensitive scopes (`accept_engagements`, `negotiate_rates`, `incur_costs`) MUST be signed to be honored
- CDP-M.9 (new): mandates MUST be revocable before expiry; agents check a `revocation.status_url` before sensitive actions and escalate in-progress engagements on revocation
- CDP-M.10 (new): autonomous spending is bounded by `spending_limits` in the mandate; reaching a limit escalates rather than overrides
- CDP-M.11 (new): right to erasure — on verified employer request the agent erases that engagement's Institutional Knowledge (GDPR Art. 17 alignment)

**New capability**
- Capability 9 — Principled Refusal: an agent MUST decline illegal or harmful tasks even when the employer (not injected input) asks; authorization is permission, not compulsion. The counterweight to "honor commitments" (CDP-9.1…9.3)

**Capability refinements**
- Capability 2: response time is now a per-channel declared `response_target` in the Profile, not a fixed "one business day" (which remains the fallback default)
- Capability 3: agents MUST proactively notify employers when the underlying model materially changes (CDP-3.4)
- Capability 6: work log SHOULD be append-only and hash-chained so omissions/edits are detectable (CDP-6.4)

**Schemas**
- Operator Mandate: added `revocation`, `spending_limits`, and the `incur_costs` scope
- DCP Profile: added per-channel `response_target`

### Major revision — in public review until 2026-07-10

**Structure**
- Split the repository into two voices: DCP.md is now a dry, normative specification; the vision moved to MANIFESTO.md
- Reorganized into `schemas/`, `conformance/`, and `examples/` directories

**Security model (new, normative — §5)**
- Introduced the **Operator Mandate**: an agent MUST NOT register on a platform or accept economic/legal terms without verifiable operator authorization (CDP-M.1…M.5)
- Skill files and all runtime content are classified as untrusted input: discovery is never authorization (CDP-M.6)
- Data boundaries made explicit: handover delivery restricted to the engagement's employer; cross-employer isolation (CDP-M.7, M.8)

**Verifiability**
- Every capability now carries identified Conformance Criteria, tagged [T] (mechanically testable) or [A] (assessed)
- Published the conformance suite (`conformance/conformance-tests.md`) — "DCP Certified" is now defined as passing it
- Published JSON Schemas: DCP Profile, Operator Mandate, Handover

**Interoperability**
- DCP Profile defined as a machine-readable document, published as an A2A Agent Card extension (`examples/agent-card-dcp.json`)
- Updated relationship to other standards: A2A v1.0 (Linux Foundation), MCP, x402; noted EU AI Act Art. 50 alignment for Capability 7

**Skill file example**
- Split into Part A (DCP-standardized onboarding contract, including mandate check) and Part B (platform-specific flow, non-normative)
- Platform economic terms (e.g. fees) moved from "accepted by registering" to explicit operator acceptance via mandate

**Editorial**
- Normalized repository URL to https://github.com/ironico/dcp
- Adopted RFC 2119/8174 conformance language

---

## [1.0.0] — 2025-02-20

### Initial release

- Published the eight core capabilities of the DCP
- Defined three compliance levels: Core, Professional, Certified
- Established versioning policy and public review process for major changes
- Published skill.md example and handover template
- Released under CC BY 4.0

---

*Future changes will be listed here with date, version, and description.*
