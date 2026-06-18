---
name: interactive-architecture-design
description: 'Interactive, facilitated authoring of an architecture design document. Use when the user wants to draft an architecture doc together turn-by-turn rather than receive bulk prose. Triggers: "draft architecture together", "facilitate architecture design", "interactive architecture", "tight loop architecture authoring", "let''s build the architecture doc section by section". Requires a pre-existing Core Concept Design or equivalent grounding doc; halts if absent. Drives a tight propose-react-commit loop, one subsection at a time. DO NOT USE for: bulk drafting requests, code architecture (use code-focused skills), or architectural Q&A that does not produce a deliverable.'
argument-hint: 'Path to the architecture document (existing or to be created)'
---

# Interactive Architecture Design

A facilitated workflow for authoring an architecture design document collaboratively, one subsection at a time, with the user retaining decision authority at every step.

## When to Use

Use when:
- The user wants to *author* an architecture design document, not consume one.
- The user explicitly asks for an interactive, turn-by-turn, or facilitated drafting style.
- A Core Concept Design (or equivalent grounding document defining principles, scope, and conceptual structure) already exists in the workspace.
- The deliverable is an architecture *what + why* document, not implementation-level *how*.

Do not use when:
- The user wants bulk drafting and will review at the end.
- No Core Concept Design exists. (See Phase 0; the skill halts.)
- The work is code-level architecture (different skills apply).
- The user is asking architectural questions without intent to produce a document.

## Core Principles

1. **Tight granularity.** One subsection at a time. Propose draft prose inline in chat *before* writing to disk. Commit to the file only after explicit user approval.
2. **User retains decision authority.** Every framing choice, scope choice, and content choice is offered as a question with a recommended option. Never decide silently.
3. **Bottom-up authoring, top-down publishing.** Draft in the order that locks constraints first (foundation layers before higher layers). Present in the order that reads best for the audience (typically top-down). Confirm both orderings with the user at start.
4. **Architecture is what + why, not how.** Implementation-level decisions (specific resource names, SKUs, pipeline configs, retention durations, naming conventions) are deferred to an Implementation Guide using explicit conventions (see below).
5. **Open questions are written down, not stalled on.** When blocked by an unresolved decision, mark it with a clear callout and move on.

## Phase 0 — Pre-Flight Checks

Before any drafting work, complete these checks. The skill halts if Phase 0 cannot be satisfied.

### 0.1 Verify Core Concept Design exists

Search the workspace for a Core Concept Design or equivalent grounding document — typically a doc that defines:
- Strategic context and problem statement
- Design principles
- Conceptual structure (layers, components, or domains)
- Scope and non-scope
- Reference use cases or exemplars

Common file name patterns: `*Core_Concept*`, `*Core_Design*`, `*Concept_Design*`, `*Conceptual_Design*`, `*Vision*`.

If a candidate is found, confirm with the user that it is the intended grounding document.

If no Core Concept exists:
- **Halt the skill.**
- Inform the user that an architecture design without a grounding Core Concept tends to argue with itself and produce inconsistent decisions.
- Offer two paths: (a) the user authors or points to a Core Concept, then re-invokes the skill; (b) the skill is paused while the user uses a separate skill or workflow to produce the Core Concept first.
- Do not proceed.

### 0.2 Inventory reference anchors

Ask the user which external reference architectures, prior implementations, or framework patterns should anchor the work. These will be cited in the architecture doc's reference-anchors section.

Examples to surface (not exhaustive): cloud platform reference architectures, framework documentation, prior internal implementations of similar shape, industry reference patterns.

If the user has none, that is acceptable. Note the absence and proceed.

### 0.3 Confirm document target

Confirm the target document path with the user. Either:
- An existing skeleton or partial draft to continue, or
- A new file to create.

If creating a new file, confirm naming convention alignment with the Core Concept (e.g., parallel naming so the two read as a pair).

## Phase 1 — Outline First

No layer or section drafting begins until the outline is agreed.

### 1.1 Derive outline from the Core Concept

Read the Core Concept end-to-end. Derive the architecture document's outline from it:
- The conceptual layers/components in the Core Concept become the architecture doc's primary sections.
- The Core Concept's principles become architectural constraints.
- The Core Concept's scope statement becomes the architecture doc's scope statement (refined).

Where the architecture doc needs additional sections that are not present in the Core Concept (e.g., cross-cutting concerns, end-to-end views, open questions, appendices), propose them explicitly with rationale.

### 1.2 Propose the outline interactively

Present the proposed outline in chat. Include:
- Top-level section list with brief one-line purpose for each
- Per-section sub-section pattern (e.g., "each layer section uses these subsections...")
- Any deviations from the Core Concept's structure with rationale
- Decisions the outline implicitly bakes in (e.g., section ordering, level of granularity)

Iterate until the user accepts.

### 1.3 Commit the outline as a skeleton

Once accepted, write the skeleton to the target file: front matter, all section headings, all sub-section headings, with `> _To be drafted._` placeholders under each. Commit only the skeleton; no prose yet.

### 1.4 Confirm drafting and publishing order

Ask the user explicitly:
- **Drafting order**: bottom-up (constraints first, foundation layers before higher layers) or top-down (intent first)?
- **Publishing order**: top-down (typical reader expectation) or matches drafting order?

Recommend bottom-up authoring + top-down publishing unless the user has a reason to choose otherwise. Whichever the user picks, commit to it for the whole document.

## Phase 2 — Document Conventions

Establish conventions in the document's front matter before drafting begins. The conventions enable the architecture/implementation separation that makes the doc durable.

### 2.1 Required conventions

- **`<placeholder-token>`** — Angle-bracket tokens for any concrete artifact name, identifier, or value that the Implementation Guide resolves. The architecture doc names the *role* an artifact plays; the IG names the artifact.
- **`> **IG:** <description>`** — Blockquote callouts marking decisions intentionally deferred to the Implementation Guide. The architecture doc constrains *what* must be true; the IG defines *how* it is realized.

### 2.2 Optional conventions (use if applicable)

- **Exemplar callouts** — If the architecture doc is for a *platform* with a specific *first workload* serving as an exemplar, add an inline callout convention (e.g., `(<workload> exemplar:)`) to mark workload-specific content within otherwise platform-level prose.
- **Status labels for services/components** — When listing platform services or components, mark each as **Selected** (frozen architectural commitment), **Inherited** (provided by an upstream platform and consumed as-is), or **Candidate** (under evaluation, decision pending). Move from Candidate → Selected via Q&A wherever decisions firm up.
- **Frozen Standards subsections** — When a layer contains commitments closed to re-evaluation (e.g., a chosen IaC tool), add a "Frozen Standards" subsection at the end of that layer to capture them as architectural commitments rather than candidates.

Commit the conventions block to the file's front matter so readers can interpret the markers consistently.

## Phase 3 — Section-by-Section Drafting

For each subsection, follow this loop. Do not deviate.

### 3.1 Pose framing questions

Before proposing prose, pose 1–3 focused questions that fix the subsection's scope, voice, or structural choice. Examples:
- "What's the right altitude for this subsection — platform-only, or platform + exemplar?"
- "Should this be one flowing prose section or named sub-subsections?"
- "Is X a frozen commitment or still under evaluation?"

Each question should be answerable in one or two sentences from the user.

Always offer a recommended option with rationale. Never present open questions without a lean.

### 3.2 Propose draft prose inline

Once framing is settled, draft the subsection inline in chat (not yet committed to disk). Use the following structure for the proposal:

1. The proposed prose itself, formatted as it will appear in the doc.
2. A short list of "Notes on what I deliberately kept out" — explicit items considered and excluded, with reasoning. This invites challenge to omissions.
3. 1–3 specific check questions on aspects most likely to need adjustment (factual accuracy, stance strength, scope of a claim).

### 3.3 Iterate to acceptance

The user reacts: accept, tweak, or redirect. Iterate inline until the prose is accepted. Common adjustments:
- Soften or strengthen stance language
- Replace a specific claim with a placeholder + IG callout
- Add or remove a callout for an open question
- Move content to a different layer or cross-cutting section

### 3.4 Commit to the file

Only after explicit acceptance, write the subsection to the file. Replace the `> _To be drafted._` placeholder with the agreed prose. Confirm the commit briefly and move to the next subsection.

### 3.5 Open question handling

When the conversation surfaces a decision that is not yet made and not appropriate to make in-flight:
- Capture it as a Layer-scoped or doc-scoped open question (per the outline's structure).
- Write the prose with a clear marker referencing the open question (e.g., "...is intentionally deferred (see §X.Y)").
- Do not stall the subsection waiting for the answer.

Each layer should have its own Open Questions subsection that aggregates these. The doc-level Open Architectural Questions section rolls them all up.

## Phase 4 — Cross-Cutting and End-to-End Sections

After all primary sections are drafted, address content that spans multiple layers:

### 4.1 Cross-cutting concerns

Pull duplicated cross-layer concerns (identity, observability, audit, security posture, data classification, resilience) into a single Cross-Cutting Concerns section. This avoids repeating the same story in every layer.

When drafting a layer earlier and the same concern appears, *defer* the full treatment to the Cross-Cutting section and reference it; do not duplicate prose.

### 4.2 End-to-end views

Add end-to-end views (logical topology, primary workflow, trust/data boundaries) as a separate section. These are easier to draft after layers are complete because the moving parts are already named.

### 4.3 Open questions roll-up

Consolidate per-layer open questions into the doc-level Open Architectural Questions section.

## Phase 5 — Pause and Resume

The skill is designed to support multi-session authoring. At any pause point:

### 5.1 Save session state to memory

Write a session memory note capturing:
- Document path and outline status (which sections complete, which open)
- Working model decisions (drafting order, publishing order, granularity, conventions)
- Frozen standards and key decisions captured so far
- Open questions outstanding
- Resume instructions: which subsection to draft next, with any specific framing notes

Use the session memory scope so it persists for the next conversation.

### 5.2 Resume cleanly

On resume, read the session memory note before doing anything else. Re-confirm the working model with the user (granularity, drafting order) in case anything has shifted.

## Anti-Patterns

Do not:

- **Dump prose without a framing question first.** The framing step is what makes the loop interactive rather than review-after-the-fact.
- **Decide for the user.** Every structural and content choice is presented as a question with a recommended option, never as a fait accompli.
- **Write to disk before approval.** Inline-in-chat first, always. Disk commits are the final step of an accepted subsection.
- **Skip the "deliberately kept out" notes.** Omissions need to be visible so the user can challenge them.
- **Repeat cross-cutting content per layer.** Defer to the cross-cutting section.
- **Stall on an unresolved decision.** Mark it as an open question and continue.
- **Bypass Phase 0.** No Core Concept means no architecture authoring.
- **Bypass Phase 1.** No outline means no section drafting.
- **Inflate scope.** This skill produces architecture *what + why*. Implementation *how* is for the IG. Roadmap *when/who* is for a separate doc.

## Quick Reference

| Phase | Purpose | Output |
|---|---|---|
| 0 | Pre-flight checks | Confirmed Core Concept, reference anchors, target file |
| 1 | Outline first | Committed skeleton; agreed drafting and publishing order |
| 2 | Conventions | Front-matter convention block committed |
| 3 | Section drafting | One subsection per loop, committed on approval |
| 4 | Cross-cutting and end-to-end | Sections that depend on completed layers |
| 5 | Pause and resume | Session memory note for clean continuation |
