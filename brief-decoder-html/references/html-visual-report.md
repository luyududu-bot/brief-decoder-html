# HTML Visual Report

Use this reference when the user chooses or asks for a visual report, HTML output, dashboard, webpage, shareable page, visualized Brief Decode, or slide-style presentation.

## Core Rule

Decode first. Visualize second.

Do not generate an HTML report directly from the raw brief. First produce or internally construct the Brief Decode structure, then render that structured content into HTML.

The HTML must not introduce new facts, deadlines, constraints, risks, or interpretations that were not present in the Brief Decode.

The HTML report must use the same output language selected during Brief Decode. If the language is unclear, ask the user before generating the report.

## Required User Choice Flow

Before generating final output, ask the user:

```text
Would you like the output as:
1. HTML visual output (recommended for visual understanding)
2. Markdown decode only
```

If the user chooses Markdown, produce only the standard Brief Decode.

If the user chooses HTML, ask:

```text
Which HTML format do you want?
1. Long report: clearer, denser, better for careful reading and execution.
2. Slides: more visual, better for presenting or explaining the brief to others.
```

Do not silently choose long report or slides unless the user already specified the desired format.

## Output Contract

Create a single self-contained `.html` file unless the user requests another format.

The file must include:

- Inline CSS.
- Minimal inline JavaScript only when it improves navigation or filtering.
- No external fonts, CDNs, images, analytics, or remote dependencies.
- Responsive layout for desktop and mobile.
- Print-friendly styles.
- Accessible color contrast.
- Semantic HTML sections and headings.
- Short source evidence clues for hard requirements and implied criteria.
- Light interaction only when it improves comprehension.

After delivering HTML, add a short note:

```text
I generated the HTML output. If you also need the Markdown decode, I can provide it immediately.
```

## Format Choice

### Long Report

Use a practical dashboard/report layout, not a marketing landing page.

The long report should prioritize clarity, scanability, trust, and execution.

Recommended structure:

1. Header
   - Brief title or inferred document type.
   - One-sentence Core Task.
   - Risk summary: high-risk count, ambiguity count, deliverable count.

2. Executive Strip
   - Deadline or primary time constraint if available.
   - Primary deliverable.
   - Most important P0 blocker.
   - Confidence or uncertainty note.

3. Non-negotiables
   - Table or compact cards.
   - Show category, requirement, risk level, and evidence clue.

4. Deliverables
   - Matrix with deliverable, format, deadline, status, and notes.

5. Constraints
   - Group by time, location, materials/tools, format, eligibility, safety, and process.

6. Implied Criteria
   - Clearly label as inferred or suggested by the brief.
   - Include the textual clue and execution impact.

7. Ambiguities
   - Display as a question list.
   - Mark P0 questions visually.

8. Priority Map
   - Three columns: P0 Blockers, P1 Core Delivery, P2 Enhancements.

9. Action Plan
   - 5-10 ordered steps.
   - Each step should have one action verb, one object, and one outcome.

10. Quick Checklist
   - Group into confirm, execute, and submit/check.

### Slides

Use slides when the user wants to present, explain, or quickly communicate the decoded brief.

Slides should increase "show" ability:

- Use fewer words per slide.
- Lead with transformation: raw brief -> decoded action map.
- Include one slide for non-negotiables, one for deliverables, one for ambiguities/risks, one for priority/action plan.
- Use visual hierarchy, cards, timelines, matrices, and badges.
- Avoid turning slides into a dense report split across pages.
- Keep all facts traceable to the decoded structure.

Suggested slide sequence:

1. Title and Core Task.
2. What must not be missed.
3. Deliverables and deadlines.
4. Risks and ambiguities.
5. P0/P1/P2 priority map.
6. Action plan.
7. Quick checklist or next decision.

## Visual Encoding

Use visual emphasis to make risk and action obvious:

- High risk: red or warm accent.
- Medium risk: amber accent.
- Low risk: neutral or blue accent.
- P0: strongest emphasis.
- P1: normal emphasis.
- P2: lighter emphasis.
- Explicit facts: stable/neutral styling.
- Inferred criteria: labeled badges.
- Ambiguities: question styling.
- Source evidence: compact muted text or expandable detail.

Avoid decorative visuals that do not improve comprehension.

Use light interaction to add quality:

- Collapsible evidence details.
- Filter or highlight P0 items.
- Click-to-check checklist items.
- Sticky table of contents for long reports.

Do not add complex interaction that can break offline use or obscure critical content.

## Content Rules

- Preserve exact dates, numbers, dimensions, quantities, formats, and units.
- Mark `Not specified` rather than inventing missing information.
- Keep long text scannable with tables, cards, badges, and short lists.
- Do not hide high-risk information in decorative sections.
- Do not use a hero section that delays access to requirements.
- Do not turn the report into a pitch deck.
- Hard requirements must include short evidence clues.
- Implied criteria must include short evidence clues and be labeled as inferred or suggested by the brief.
- Slides may compress wording, but must not remove critical risks or source-backed constraints.

## Suggested File Name

Use a safe, descriptive filename:

```text
brief-decode-report.html
```

If the source has a clear title, use a short slug:

```text
<brief-title>-brief-decode.html
```

## Final Verification

Before delivering the HTML:

- Confirm the HTML contains no private source text beyond what is necessary for the decoded output.
- Confirm all critical requirements from the Brief Decode appear in the visual report.
- Confirm hard requirements and implied criteria include evidence clues.
- Confirm the page works without network access.
- Confirm tables/cards remain readable on mobile.
- Confirm print styles do not hide critical content.
