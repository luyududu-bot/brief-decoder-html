# Brief Decoder HTML

**Turn any actionable brief into a visual HTML action report.**

Brief Decoder HTML decodes dense briefs into structured requirements, risks, ambiguities, priorities, and next actions, then renders the result as a self-contained HTML long report or slide deck.

It is the visual-report extension of [Brief Decoder](https://github.com/luyududu-bot/brief-decoder).

## Demo

This demo uses a public Devpost brief: [Google Cloud Rapid Agent Hackathon](https://rapid-agent.devpost.com/).

![Rapid Agent demo preview](assets/rapid-agent-demo-preview.svg)

[Open the full HTML demo report](examples/rapid-agent-demo.html)

## Why

AI summaries are often too flat for documents you must act on.

When a brief can make you fail by missing one small requirement, you need more than a paragraph. You need a working map:

- What is non-negotiable?
- What must be delivered?
- What constraints matter?
- What is implied but not explicit?
- What is ambiguous or risky?
- What should happen first?

Brief Decoder HTML turns that map into a readable visual artifact.

## How It Works

```txt
Raw brief
  -> structured decode
  -> HTML long report or HTML slides
```

The core rule:

> Decode first. Visualize second.

The HTML layer must not invent new facts, deadlines, requirements, evaluation criteria, or interpretations. It only renders the decoded structure.

## Output Modes

When used, the skill asks whether you want:

| Mode | Best for |
|---|---|
| HTML long report | Careful reading, execution, team alignment, print-friendly review |
| HTML slides | Presenting or explaining the brief to others |
| Markdown decode only | Lightweight text output without visualization |

## What The HTML Report Includes

- Core task and success condition
- Risk summary strip
- Non-negotiables with evidence clues
- Deliverables matrix
- Constraints grouped by type
- Implied criteria with evidence clues
- Ambiguities converted into questions
- P0 / P1 / P2 priority map
- Action plan
- Quick checklist

## Design Principles

- Single self-contained HTML file
- No external fonts, CDNs, images, or analytics
- Responsive layout
- Print-friendly styles
- Light interaction only when useful
- Evidence clues for trust
- Dashboard/report layout, not a marketing page

## Example Prompt

```text
Use brief-decoder-html to decode this brief, then generate a self-contained HTML long report.
```

For slides:

```text
Use brief-decoder-html to decode this brief, then generate HTML slides that explain the action map.
```

## Project Structure

```txt
brief-decoder-html/
  SKILL.md
  references/
    output-schema.md
    html-visual-report.md
    html-report-template.md
    html-visual-style.md
    reviewer-checklist.md
    domain-adaptation.md
    common-failure-modes.md
    examples.md
```

## Relationship To Brief Decoder

Brief Decoder focuses on structured Markdown decoding.

Brief Decoder HTML focuses on visual output:

```txt
Brief Decoder = decode layer
Brief Decoder HTML = decode layer + visual HTML layer
```

## Privacy

Do not commit private, confidential, or proprietary briefs.

Generated HTML reports may contain decoded sensitive requirements, deadlines, stakeholders, and risks. Keep private reports outside the repository.

## Roadmap

- Add public demo reports from non-private source briefs
- Improve long report templates
- Improve slide templates
- Add domain-specific visual patterns for PRDs, RFPs, hackathons, design briefs, and academic briefs
- Collect failure modes from real use

## Feedback

Open an issue with:

- A document type this should support better
- A report layout that felt unclear
- A missed requirement, deadline, format, or risk
- An overconfident inference
- A better public example for the demo set
