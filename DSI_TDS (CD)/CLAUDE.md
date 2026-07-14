# TDS — Technical Document System

A print-first, hand-editable **HTML + CSS** system for producing dense, elegant
technical documents: exam summaries, certification roadmaps, study plans,
weekly timetables, cheat sheets. One stylesheet (`tds.css`) drives everything;
documents are plain HTML you can edit in any editor and print to full-size A4.

> **Using this with Claude?** Paste this file (or link the repo) and say e.g.
> *"Build a new exam summary using the TDS system in this repo."* Claude should
> read `tds.css`, follow the component patterns below, and output a self-contained
> HTML file that links `tds.css`. Keep the class names and token names exactly.

---

## Files

| File | Role |
|---|---|
| `tds.css` | The system. Tokens + every component + print rules. **Never inline styles that a token/class already covers.** |
| `Style Guide.html` | Living reference — every component rendered. Open it to see what's available. |
| `Template — Exam Summary.html` | Ready-to-fill single-page starting point. |
| `Template — Roadmap.html` | Ready-to-fill two-page study-plan/roadmap starting point. |
| `CLAUDE.md` | This spec. |

---

## Design principles

1. **Print is the target.** Screen is a preview of an A4 sheet. Type is tuned in
   `pt` for print (body 10pt), density is high — like a good reference card.
2. **Warm, near-monochrome.** Warm near-black ink on warm paper (saturation
   under 0.02). Exactly **one accent** per document, chosen for meaning.
3. **Editorial structure.** Tracked small-caps eyebrows, hairline rules, tabular
   numbers, arrow motifs (→) for sequence. Quiet, confident, no decoration.
4. **Tokens, not magic numbers.** Everything references a CSS variable. Change the
   look globally by editing tokens, not individual blocks.

---

## Switches (set on `<html>`)

```html
<html data-accent="terminal" data-type="technical">
```

- **`data-accent`** — `terminal` (green, default) · `cobalt` (blue) · `amber` · `ink` (mono).
  All accents share L≈0.55 / C≈0.11 — only hue changes, so visual weight is constant.
- **`data-type`** — `technical` (IBM Plex Sans body + IBM Plex Mono, default) ·
  `editorial` (Source Serif 4 body + JetBrains Mono).

---

## Tokens (edit in `tds.css` `:root`)

**Surface / ink:** `--paper` `--paper-2` `--paper-3` · `--ink` `--ink-2` `--ink-3` · `--rule` `--rule-2`
**Accent:** `--accent` `--accent-ink` (text) `--accent-soft` (tint bg)
**Type:** `--font-body` `--font-mono` `--font-label`
**Scale:** `--fs-eyebrow` `--fs-micro` `--fs-small` `--fs-body` `--fs-lede` `--fs-h2` `--fs-h1` `--fs-display` `--fs-stat`
**Space:** `--s1`…`--s8` (4 → 64px) · **Page:** `--page-w` `--page-h` `--page-margin`

---

## Anatomy of a document

```html
<!DOCTYPE html>
<html lang="en" data-accent="terminal" data-type="technical">
<head>
  <meta charset="utf-8">
  <link rel="stylesheet" href="tds.css">
  <title>…</title>
</head>
<body>
  <article class="page">
    <header class="runhead">…</header>        <!-- optional running header -->
    <div class="page__body stack-lg">
      … sections …
    </div>
    <footer class="runfoot">…</footer>         <!-- optional running footer -->
  </article>
  <!-- duplicate <article class="page"> for more pages -->
</body>
</html>
```

Each `<article class="page">` is one A4 sheet and forces a page break when printed.

---

## Component cheat-sheet

Copy these; the Style Guide shows them rendered.

**Eyebrow / labels**
```html
<div class="eyebrow eyebrow--accent">SECTION · REFERENCE</div>
<span class="label">Duration</span>          <!-- tiny tracked caps -->
```

**Headings & prose** — `.display` `.h1` `.h2` `.h3` · `.lede` · `.small` · `.muted` · `.mono`
```html
<div class="section-head"><h2 class="h2">Title</h2><span class="eyebrow">01 · Section</span></div>
```

**Inline code / keys**
```html
<code class="tok">systemctl</code>          <!-- also .tok on a <span> -->
```

**Cover block**
```html
<header class="cover">
  <div class="cover__eyebrow eyebrow eyebrow--accent">…</div>
  <h1 class="cover__title display">…</h1>
  <p class="cover__lede lede">…</p>
</header>
```

**Stat grid** — set column count with `--cols`
```html
<div class="stat-grid" style="--cols:5">
  <div class="stat">
    <span class="stat__label label">Time</span>
    <span class="stat__value">90<span class="stat__unit">min</span></span>
    <span class="stat__note">Hard timer</span>
  </div>
  …
</div>
```

**Schedule / data table**
```html
<table class="table">
  <thead><tr><th>#</th><th>Exam</th><th class="num">Hrs</th></tr></thead>
  <tbody>
    <tr><td>1</td><td class="lead">Essentials</td><td class="num">50</td></tr>
    <tr class="total"><td></td><td>Totals</td><td class="num">555</td></tr>
  </tbody>
</table>
```
`.num` right-aligns + tabular; `.lead` bolds the row's key cell; `tr.total` for a summed row.

**Objective breakdown**
```html
<div class="objective">
  <div class="objective__head">
    <span class="objective__code">101.1</span>
    <span class="objective__title">Configure hardware</span>
    <span class="weight">weight 8</span>
  </div>
  <p class="objective__desc">…with <code class="tok">lspci</code>…</p>
</div>
```

**Numbered tactics** (auto-numbered) & **checklist**
```html
<ol class="tactics" style="--cols:2">
  <li class="tactic"><div class="tactic__body">
    <span class="tactic__title">Lab over reading.</span> …
    <span class="tactic__hint">optional mono footnote</span>
  </div></li>
</ol>

<ul class="checklist"><li>Item</li>…</ul>
```

**Callouts** — default / `--warn` / `--muted`
```html
<div class="callout"><span class="callout__label label">Note</span>…</div>
<div class="callout callout--warn"><span class="callout__label label">Don't</span>…</div>
```

**Timetable** — set day count with `--days`; `.tt-cell--fill` shades a filled slot
```html
<div class="timetable" style="--days:7">
  <div class="tt-corner"></div>
  <div class="tt-day">Mon</div> … <div class="tt-day">Sun</div>
  <div class="tt-time">AM</div>
  <div class="tt-cell tt-cell--fill"><strong>Lab</strong><br>2h</div> …
</div>
```

**Running header / footer** — `.runhead` (top of a `.page`), `.runfoot` (bottom).

**Layout helpers** — `.stack` / `.stack-lg` (vertical rhythm) · `.cols-2` / `.cols-3` · `.rule` (hairline divider) · `.arrow` (appends → ).

---

## Printing to full-size PDF

The stylesheet already sets `@page { size: A4; margin: 0 }` and print-tuned type.

**Best result (vector, selectable text) — from the browser:**
1. Open the HTML file, press **Cmd-P** (Mac) / **Ctrl-P** (Windows).
2. Destination: **Save as PDF**.
3. Paper size: **A4**. Margins: **None** (the page handles its own 16 mm margin).
4. Enable **"Background graphics"** — required so panels, rules and accent fills print.
5. Scale: **100 / Default** (do not "fit to page").

**Letter instead of A4:** change `--page-w`/`--page-h` in `tds.css` to
`8.5in` / `11in` and `@page { size: letter }`, then pick Letter in the print dialog.

**Command line (optional):** with Chrome installed —
```
chrome --headless --print-to-pdf=out.pdf --no-pdf-header-footer "file:///…/doc.html"
```

**Fonts offline:** `tds.css` pulls fonts from Google Fonts. For a fully offline
repo, download the four families, drop them in `/fonts`, and replace the
`@import` at the top of `tds.css` with local `@font-face` rules.

---

## House rules for new documents

- One accent per document. Don't mix.
- Prefer existing classes; only add inline `style` for one-off `--cols` / `--days`
  counts or true one-offs.
- Keep body copy tight — this system is for dense reference material, not essays.
- Numbers are tabular: wrap numeric table columns in `.num`.
- Use → (not "->") for sequence; use small-caps eyebrows to label, not headings.
- Every page gets a `.runfoot` with a page number for print.
