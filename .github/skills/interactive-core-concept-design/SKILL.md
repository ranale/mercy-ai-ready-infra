---
name: interactive-core-concept-design
description: 'Interactive, facilitated authoring of a Core Concept Design document. Use when the user wants to define the high-level what and why of a project through a turn-by-turn workflow before architecture details. Triggers: "draft core concept together", "facilitate core concept design", "interactive core concept", "define what and why first", "create concept doc section by section". Drives a tight propose-react-commit loop, one subsection at a time. DO NOT USE for: bulk drafting requests, implementation-level architecture, code design, or technical configuration decisions.'
argument-hint: 'Path to the Core Concept Design document (existing or to be created)'
---

# Interactive Core Concept Design

A facilitated workflow for authoring a Core Concept Design document collaboratively, one subsection at a time, with the user retaining decision authority at every step.

## When to Use

Use when:
- The user wants to author a Core Concept Design document, not just review one.
- The user explicitly asks for an interactive, turn-by-turn, or facilitated drafting style.
- The goal is to define project intent, scope, principles, and strategic rationale.
- The deliverable is the pre-architecture what + why baseline for later architecture authoring.

Do not use when:
- The user wants a full draft in one response.
- The requested output is implementation-level architecture or engineering detail.
- The work is code-level design or technology selection.
- The user wants delivery planning only (roadmap, staffing, sprint plan) without concept definition.

## Core Principles

1. Tight granularity. Draft one subsection at a time. Propose prose inline in chat before writing to disk.
2. User retains decision authority. Every framing decision is posed as a question with a recommended option.
3. Intent before mechanism. Capture mission, outcomes, governance boundaries, and conceptual structure before technical solution detail.
4. What + why only. Keep concrete implementation choices out; defer them to architecture and implementation documents.
5. Unknowns are explicit. Mark open questions and assumptions rather than inventing precision.

## Phase 0 - Pre-Flight Checks

Before any drafting work, complete these checks. The skill halts if Phase 0 cannot be satisfied.

### 0.1 Confirm minimum grounding inputs

Gather available context from repository docs and user-provided materials. At minimum, establish:
- problem space or opportunity
- target stakeholders or operating owners
- intended outcomes and value hypotheses
- scope boundaries and non-goals

If these are missing:
- Halt and request enough context to define purpose and boundaries.
- Offer to create a brief intake section first, then resume the skill.

### 0.2 Identify reference exemplar(s)

Ask whether there is a prior Core Concept Design or analogous reference document to mirror for structure and tone.

If an exemplar exists:
- Use it for structure and writing style, not for domain facts.
- Call out reused structure explicitly and replace reused content with project-specific synthesis.

If no exemplar exists:
- Proceed using the default section model in this skill.

### 0.3 Confirm document target

Confirm the target path:
- continue an existing draft, or
- create a new Core Concept Design file

If creating a new file, confirm naming convention and ownership context.

## Phase 1 - Outline First

No section drafting begins until the outline is agreed.

### 1.1 Propose concept outline

Propose a top-level outline that answers what and why:
1. Executive Summary
2. Strategic Context and Drivers
3. Problem Statement
4. Design Principles (non-negotiable)
5. System Definition (is / is not)
6. Conceptual Structure (non-technical)
7. Governance, Trust, and Control Model
8. Reference Use Case(s) or Exemplar Scope
9. Operating Model and Ownership
10. Decision Gates and Next Steps

Adjust section names to fit repository context while preserving the underlying intent.

### 1.2 Confirm section intent and granularity

For each top-level section, confirm:
- what question the section must answer
- level of abstraction (enterprise, platform, workload)
- whether exemplar-specific material is inline or isolated in dedicated subsections

### 1.3 Commit skeleton only

After acceptance, write headings and subheadings with placeholders:

> _To be drafted._

Commit only skeleton structure at this stage.

## Phase 2 - Document Conventions

Establish conventions in front matter or an early conventions section before prose drafting.

### 2.1 Required conventions

- `<placeholder-token>` for unresolved names or values.
- `> **Open Question:** <question>` for unresolved strategic choices.
- `> **Assumption:** <statement>` for provisional claims pending validation.
- `> **Deferred to Architecture:** <topic>` for items intentionally left for technical architecture.

### 2.2 Optional conventions

- Exemplar callouts when a first workload is used as a proving ground.
- Classification labels such as Core Platform, Domain Policy, Exemplar-Specific.
- Decision-gate tags such as Required Before Architecture.

## Phase 3 - Section-by-Section Drafting

For each subsection, follow this loop.

### 3.1 Ask framing questions first

Before drafting prose, ask 1-3 focused questions that lock the subsection's scope and stance.

Always provide a recommended option with rationale.

### 3.2 Propose subsection prose inline

Provide:
1. Proposed prose exactly as it would appear in the doc.
2. Notes on what was deliberately kept out and why.
3. 1-3 check questions targeting likely edits.

### 3.3 Iterate to acceptance

User can accept, tweak, or redirect. Iterate until explicit acceptance.

### 3.4 Commit accepted prose to file

Only after acceptance, replace the placeholder in the target subsection.

### 3.5 Handle open questions without stalling

When decisions are unresolved:
- capture them as Open Question callouts in section and roll-up list
- continue drafting adjacent content

## Phase 4 - Consistency and Concept Integrity Pass

After all sections are drafted, run a concept integrity pass:
- verify every section reinforces the same project mission and boundaries
- verify Is / Is Not boundaries are explicit and non-overlapping
- verify principles constrain the conceptual structure and governance model
- verify reference exemplar validates the concept without defining total scope
- verify deferred technical topics are marked for architecture follow-on

Then produce a short issue list of contradictions, overreach, or ambiguity and resolve interactively.

## Phase 5 - Decision Gate and Handoff Readiness

Finalize by checking if the concept is ready for architecture authoring.

### 5.1 Concept decision gate checklist

Required before architecture:
- project what and why are explicit and agreed
- outcomes and value hypotheses are stated
- scope and non-goals are explicit
- principles are approved and testable
- governance boundaries are explicit
- open questions are visible and bounded

### 5.2 Architecture handoff package

Prepare a handoff summary for the architecture phase:
- approved principles and constraints
- conceptual layers/components
- governance requirements and autonomy stance
- deferred technical decisions list

## Phase 6 - Pause and Resume

This skill supports multi-session drafting.

### 6.1 Save session memory note

Persist:
- target file path
- accepted outline and completed sections
- unresolved open questions and assumptions
- drafting order and tone decisions
- exact next subsection to draft

### 6.2 Resume behavior

On resume:
- read saved session note first
- confirm working model still holds
- continue from the next unresolved subsection

## Anti-Patterns

Do not:
- Draft large sections without framing questions.
- Add technical architecture decisions that belong in follow-on documents.
- Write to disk before user acceptance.
- Hide uncertainty instead of using Open Question or Assumption markers.
- Let the exemplar redefine core scope.
- Skip the concept decision gate before handing off to architecture.

## Quick Reference

| Phase | Purpose | Output |
|---|---|---|
| 0 | Pre-flight checks | Grounding context, exemplar choice, target path |
| 1 | Outline first | Accepted skeleton with placeholders |
| 2 | Conventions | Markers for assumptions, open questions, and deferrals |
| 3 | Section drafting | Accepted subsection prose committed iteratively |
| 4 | Integrity pass | Resolved contradictions and clarified boundaries |
| 5 | Decision gate | Concept approved for architecture handoff |
| 6 | Pause and resume | Session note with explicit restart point |
