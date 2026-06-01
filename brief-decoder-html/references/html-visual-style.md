# HTML Visual Style

Use this reference when designing the visual HTML report or slides.

## Visual Direction

Use a clear information-dashboard style:

- White or near-white background.
- Dark text.
- Thin borders.
- Compact cards and tables.
- Color only for meaning.
- No decorative gradients or generic AI visual effects.

The report should feel like a working document, not a landing page.

## Color Semantics

- High risk: red or warm red.
- Medium risk: amber.
- Low risk: neutral blue or gray.
- P0: strongest emphasis.
- P1: normal emphasis.
- P2: lighter emphasis.
- Inferred: purple, amber, or outlined badge.
- Ambiguity: question-mark styling or amber badge.
- Completed/checklist: green.

## Layout Rules

### Long Report

- Use a summary strip near the top.
- Use tables for dense factual data.
- Use cards for interpretive or action-oriented data.
- Keep section headings visible and direct.
- Use a sticky table of contents only if it does not reduce readability.
- Support print with `@media print`.

### Slides

- Use one main idea per slide.
- Use large headings.
- Use strong visual contrast between raw brief and decoded structure.
- Prefer cards, matrices, timelines, and badges over paragraphs.
- Use transitions lightly.
- Keep navigation simple: keyboard arrows and previous/next buttons.

## Interaction Rules

Allowed:

- Collapse/expand evidence details.
- Highlight P0 items.
- Check/uncheck checklist items.
- Navigate slides with arrows.

Avoid:

- External dependencies.
- Complex state.
- Animations that delay access to requirements.
- Hidden content that matters for execution.

## Accessibility And Responsiveness

- Use semantic headings and sections.
- Keep sufficient contrast.
- Do not rely on color alone; include labels.
- Ensure tables/cards wrap on mobile.
- Avoid fixed widths that break on small screens.
- Ensure printable content remains visible.

