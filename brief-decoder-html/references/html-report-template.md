# HTML Report Template

Use this reference when generating a single-file HTML report or slide-style HTML output.

## Long Report Skeleton

```html
<!doctype html>
<html lang="">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Brief Decode Report</title>
  <style>
    /* inline CSS only */
  </style>
</head>
<body>
  <main class="report">
    <header class="report-header">
      <p class="eyebrow">Brief Decode</p>
      <h1><!-- title or document type --></h1>
      <p class="core-task"><!-- one-sentence core task --></p>
    </header>

    <section class="summary-strip">
      <!-- deadline, deliverable count, high-risk count, ambiguity count -->
    </section>

    <nav class="toc">
      <!-- anchor links to major sections -->
    </nav>

    <section id="non-negotiables"></section>
    <section id="deliverables"></section>
    <section id="constraints"></section>
    <section id="implied-criteria"></section>
    <section id="ambiguities"></section>
    <section id="priority-map"></section>
    <section id="action-plan"></section>
    <section id="quick-checklist"></section>
  </main>
  <script>
    /* optional small interactions only */
  </script>
</body>
</html>
```

## Slides Skeleton

```html
<!doctype html>
<html lang="">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Brief Decode Slides</title>
  <style>
    /* inline CSS only */
  </style>
</head>
<body>
  <main class="deck">
    <section class="slide active" id="slide-1"></section>
    <section class="slide" id="slide-2"></section>
    <section class="slide" id="slide-3"></section>
  </main>
  <button type="button" id="prev" aria-label="Previous slide">‹</button>
  <button type="button" id="next" aria-label="Next slide">›</button>
  <script>
    /* arrow-key navigation */
  </script>
</body>
</html>
```

## Required Sections For Long Report

- Header with Core Task.
- Summary strip.
- Non-negotiables with evidence clues.
- Deliverables matrix.
- Constraints grouped by type.
- Implied Criteria with evidence clues.
- Ambiguities as questions.
- P0/P1/P2 Priority Map.
- 5-10 step Action Plan.
- Quick Checklist.

## Required Slides For Slides Output

- Title/Core Task.
- Non-negotiables.
- Deliverables.
- Risks and Ambiguities.
- P0/P1/P2 Priority Map.
- Action Plan.
- Checklist or Next Decision.

