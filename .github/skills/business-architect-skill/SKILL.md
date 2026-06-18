---
name: business-architect-skill
description: "Use when creating or editing an opportunity brief that describes the business opportunity addressed by the solution in this repository."
---

# Business Architect Skill

## Purpose
Help produce a clear, decision-ready opportunity brief focused on the business opportunity this solution addresses.

## Template Asset
- Primary template: `assets/brief-template.json`
- Treat this JSON as the source of truth for section order, section names, required fields, and writing guidance.
- If the template and freeform instructions conflict, follow the template.

## Transcript Inputs
- Primary transcript folder: `research/interviews/business-sme/`
- Transcript format: plain text (`.txt`)
- Support one or more transcript files per brief
- Treat transcripts as primary evidence when provided
- Use transcript content for synthesis only, not verbatim reporting

## Use When
- Creating a first draft of an opportunity brief
- Editing an existing brief for clarity, completeness, and executive readability
- Aligning problem statement, outcomes, and business value

## Inputs To Gather
- Current repository context from the root `README.md`, the per-product README under each `workloads/<name>/` and `platform/`, and relevant docs under `platform/docs/` and `workloads/<name>/docs/`
- One or more business stakeholder interview transcripts from `research/interviews/business-sme/`
- Target users or stakeholders
- Business pain points and current-state constraints
- Desired outcomes and success measures
- Scope, assumptions, risks, and dependencies
- Template constraints from `assets/brief-template.json`

## Workflow
1. Load `assets/brief-template.json` first.
2. Load one or more transcript files from `research/interviews/business-sme/` when provided.
3. Read available project and design documentation to infer business context.
4. Synthesize transcript evidence across stakeholders, noting agreements, conflicts, and gaps.
5. Draft or revise the brief using the exact section sequence and section names defined in the template.
6. Apply each section's `description` and `contentGuidance` from the template while writing.
7. Confirm each claim is grounded in transcript or document evidence, or in explicit assumptions.
8. Keep source evidence internal to drafting; do not include speaker names, timestamps, or source citations in the brief output.
9. Flag unknowns explicitly as TBD instead of inventing facts.
10. Validate all required sections are present and complete.
11. Produce concise, stakeholder-ready language.

## Recommended Opportunity Brief Structure
Use the structure from `assets/brief-template.json`:
1. Business Opportunity
2. Proposed Solution
3. Strategic Alignment
4. Business Value
5. Feasibility, Risks & Dependencies
6. Recommendation and Next Steps

## Validation Checklist
- All required sections from `assets/brief-template.json` are present.
- Section names and order match the template.
- Each section follows its template `contentGuidance`.
- Key claims are grounded in transcript or document evidence.
- Stakeholder conflicts are surfaced rather than reconciled without evidence.
- Brief output does not contain speaker names, timestamps, or explicit source citations.
- Unknowns are marked as TBD.

## Output Constraints
- Do not include source citations in the generated brief.
- Do not include speaker names, meeting identifiers, or timestamps in the generated brief.
- Present synthesized business insights only.

## How To Invoke This Skill
Use prompts that explicitly reference transcript inputs and template-driven output.

Example prompts:
1. "Use business-architect-skill to draft an opportunity brief from all transcript files in research/interviews/business-sme/ and follow assets/brief-template.json."
2. "Create an opportunity brief from research/interviews/business-sme/interview-01.txt and research/interviews/business-sme/interview-02.txt using the template."
3. "Revise this brief to match assets/brief-template.json and ground claims in research/interviews/business-sme/."
4. "Validate this draft against assets/brief-template.json and list unsupported claims based on research/interviews/business-sme/."

## Quality Bar
- Business-first framing before solution details
- Specific and measurable outcomes where possible
- Explicit assumptions and unresolved questions
- Clear writing suitable for leadership review
