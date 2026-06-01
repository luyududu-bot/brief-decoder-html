---
name: brief-decoder-html
description: Decode actionable briefs and generate self-contained HTML long reports or HTML slides. Use when the user provides a document they must act on or deliver against and wants a visual action report, dashboard, or presentation that preserves hard requirements, deliverables, constraints, risks, ambiguities, priorities, evidence clues, and next actions. Always decode first, then visualize. Do not use for ordinary summarization, translation-only tasks, proofreading-only tasks, style polishing, article reading, or creative writing where no decisions or deliverables depend on the text.
---

# Brief Decoder HTML

## Purpose

Turn a complex brief into a decision-ready action map.

Do not summarize the brief. Decode it into explicit requirements, inferred criteria, ambiguities, risks, priorities, and next actions.

The core object is not "a long document." The core object is a document the user must act on or deliver against.

## Preflight

1. Determine whether the user needs to act on, submit against, comply with, or plan from the document. If not, do not use this skill.
2. Set the output language:
   - Use the user's explicitly requested output language.
   - If not specified, prefer the user's everyday language in the conversation.
   - If the user's everyday language is unclear, use the primary language of the source document.
   - If both the user's everyday language and the document language are unclear, ask the user which language to use before producing the final result.
3. Identify the document type if possible. Common types include assignment sheets, task papers, project requirements, client briefs, design briefs, architecture studio briefs, PRDs, competition rules, calls for proposals, RFPs, grant or application guidelines, workshop tasks, syllabus assignments, event instructions, tender documents, feature specs, issue specs, and research briefs.
4. Extract explicit facts before making interpretations.
5. Before final generation, ask the user to choose the output mode unless they already specified it:
   - `HTML visual output` (recommended for visual understanding)
   - `Markdown decode only`
6. If the user chooses HTML, ask whether they want:
   - `Long report`: clearer, denser, better for careful reading and execution.
   - `Slides`: more visual, better for showing the brief to others.

## Core Workflow

1. Separate hard requirements from flexible suggestions, background context, examples, and inferred criteria.
2. Convert deliverables into a table with format, quantity, deadline, source evidence, and uncertainty.
3. Identify constraints: time, place, material, budget, size, format, tools, submission method, eligibility, safety, compliance, and process.
4. Identify ambiguities, missing information, and contradictions. Convert each into a concrete question the user should ask.
5. Infer hidden evaluation criteria only when supported by textual clues. Mark them as inference.
6. Assign priorities: P0 for non-negotiable blockers, P1 for core success factors, P2 for optional or high-upside improvements.
7. Produce next actions that the user can execute immediately.
8. If the user chooses or requests HTML, first complete the Brief Decode, then render it using `references/html-visual-report.md`.
9. Run the reviewer checklist in `references/reviewer-checklist.md` before final output.

## Required Output Structure

Use this structure unless the user requests a different format.

```md
# Brief Decode

## 1. Core Task

## 2. Non-negotiables

## 3. Deliverables

## 4. Constraints

## 5. Implied Criteria

## 6. Ambiguities

## 7. Priority Map

## 8. Action Plan

## 9. Quick Checklist
```

## Section Rules

### 1. Core Task

State what the user actually needs to accomplish in 1-3 short paragraphs.

Include:

- The main task.
- The real success condition.
- The difference between surface output and deeper objective.

Do not write a generic summary of the document.

### 2. Non-negotiables

Create a table with:

- Category.
- Requirement.
- Source evidence or document clue.
- Risk level.

Include only requirements that appear binding.

Use risk levels:

- High: violation can disqualify, fail, block submission, or break feasibility.
- Medium: violation can reduce quality, create confusion, or cause review problems.
- Low: useful but unlikely to block completion.

### 3. Deliverables

Create one or more tables depending on document complexity.

Track:

- Deliverable name.
- Required format.
- Quantity or length.
- Deadline or phase.
- Submission method if available.
- Whether it is explicit, inferred, or unclear.

If a deliverable is implied but not explicit, mark it as inferred.

### 4. Constraints

Group constraints by type:

- Time and schedule.
- Location or site.
- Materials and tools.
- Size, format, or technical requirements.
- Team, role, eligibility, or stakeholder requirements.
- Budget, safety, legal, or compliance requirements.
- Process or workflow requirements.

Preserve exact numbers, dates, dimensions, units, and quantities.

When the source has conflicting numbers or dates, show both and flag the conflict.

### 5. Implied Criteria

Identify what the evaluator, teacher, client, reviewer, or stakeholder likely cares about beyond the explicit checklist.

For every implied criterion, include:

- The inferred criterion.
- The textual clue that supports it.
- How it affects execution.

Never present implied criteria as explicit facts.

### 6. Ambiguities

Create a table with:

- Ambiguous point.
- Why it is ambiguous.
- Concrete question to ask.
- Priority for clarification.

Include contradictions, missing deadlines, undefined formats, unclear ownership, vague evaluation language, unclear material/tool limits, and duplicated schedule conflicts.

Do not smooth over ambiguities just because the document sounds authoritative.

### 7. Priority Map

Use:

- P0: must clarify or satisfy before meaningful work can proceed.
- P1: core work that determines success.
- P2: optional improvements, differentiators, or polish.

Each item must be actionable.

Do not create a motivational plan. Create an execution hierarchy.

### 8. Action Plan

Break work into practical phases.

Each phase should contain concrete actions, not vague advice.

Prefer action verbs:

- Confirm.
- Extract.
- Decide.
- Prototype.
- Test.
- Draft.
- Review.
- Submit.

If the brief has a deadline, orient the plan around the deadline.

If no deadline exists, orient the plan around uncertainty reduction first, then production.

### 9. Quick Checklist

Create a checklist the user can use while working.

Include:

- Confirmation checklist.
- Design or execution checklist.
- Submission or delivery checklist.

Use checkboxes.

## Evidence And Inference Rules

Quote or paraphrase source evidence only as much as needed.

Preserve exact requirements when exactness matters, including dates, times, dimensions, quantities, file formats, page limits, materials, tools, locations, award rules, eligibility rules, and submission rules.

When making an inference, label it clearly with one of:

- Inferred.
- Likely.
- Suggested by the brief.
- Needs confirmation.

If source evidence is weak, say so.

## Prohibitions

Never flatten hard requirements, suggestions, background context, and interpretation into one summary paragraph.

Never output only a generic summary.

Never invent deadlines, formats, scores, locations, materials, eligibility rules, submission methods, or quantities.

Never treat inferred criteria as explicit facts.

Never hide contradictions or missing information.

Never omit small binding constraints such as dimensions, material counts, file limits, safety rules, or submission windows.

Never over-specialize to design, architecture, product, academic, or business analysis unless the document or user context supports that domain.

Never produce a study plan, project plan, or design strategy before extracting requirements.

Never replace the user's original objective with a broader consulting framework.

Never assume the user wants English just because the source document includes English.

Never assume the document is complete.

Never claim certainty when the brief is ambiguous.

## Reference Loading

Load reference files only when needed:

- `references/domain-adaptation.md`: use when the document belongs to a clear domain such as design, architecture, construction, product, software, client work, freelance work, competition, grant, RFP, or application.
- `references/output-schema.md`: use before HTML rendering to stabilize the decoded data structure.
- `references/reviewer-checklist.md`: use before final output for quality control.
- `references/html-visual-report.md`: use when the user asks for an HTML report, visual summary, dashboard, webpage, shareable page, or visualized decode.
- `references/html-report-template.md`: use when generating the actual single-file HTML report or slides.
- `references/html-visual-style.md`: use when selecting visual hierarchy, risk colors, interaction rules, responsive behavior, and print styles.
- `references/common-failure-modes.md`: use when revising the skill or when an output feels generic, over-inferred, incomplete, or unstable.
- `references/examples.md`: use when behavior is unclear or when testing the skill on a new document type.
