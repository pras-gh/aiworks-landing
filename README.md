# AIWorks — landing page

A single-page, storytelling landing site for **AIWorks**, an AI engineering studio.

One file. No build step, no dependencies, no framework. Open `index.html` in a browser
and it works. Push it anywhere that serves static files and it works there too.

---

## The story the page tells

The page is written as one continuous argument, not a feature list. Each section only
exists to set up the next one.

| # | Section | The job it does |
|---|---------|-----------------|
| 1 | Hero | Names the reader's real situation: they've seen AI work in a demo, not in production. |
| 2 | The gap | Explains why pilots stall — the unglamorous engineering nobody scoped. Creates the need. |
| 3 | See a run | The proof. The visitor picks their own bottleneck and watches a system handle it. |
| 4 | What we build | Only now, once the reader wants it, do we list the six things we make. |
| 5 | How we work | De-risks the buy: five steps, with "agree the number" deliberately at step 02. |
| 6 | Why AIWorks | The differentiator, stated flatly: nothing generic, nothing templated. |
| 7 | What "measurable" means | Turns the ROI claim into something specific and checkable. |
| 8 | FAQ | Answers the six objections that otherwise end the first call. |
| 9 | Start here | One ask: bring one workflow. |

## The signature element

Section 3 is the thing this page is remembered by. It isn't a chat mockup — it's an
**operations run log**. The visitor taps a bottleneck ("Invoices and contracts eat our
week") and a transcript types itself out: timestamps, the agent reasoning, the tool calls
it makes, a confidence check, and the moment it hands a case to a named human.

That format *is* the argument. A chat bubble says "we made a chatbot." A run log with an
escalation in it says "we build systems that know their own limits" — which is exactly
AIWorks' positioning. Eight scenarios are included, one per outcome statement in the brief.

Runs are labelled **illustrative** on the page. They are written to be realistic, not to
imply specific client results.

## Design system

**Concept:** an operations console, seen in daylight.

**Colour is structural, not decorative.** Indigo `#2D4ED8` always means *machine*. Wine
`#A63D5F` always means *human*. That two-actor coding runs from the logo dot through the
run log to the section eyebrows. Green appears only in status dots.

**Palette** — cool paper `#EDF0F3`, white cards, deep blue-black ink `#0F141B`, hairline
`#D7DDE3`, console `#0E141C`.

**Type** — Bricolage Grotesque for display (industrial, characterful, set tight), Inter
Tight for body, JetBrains Mono for anything that carries data: timestamps, actor labels,
eyebrows, field labels. Mono is doing a job, not a vibe.

**One dark block.** The run log is the only dark section in the body of the page, because
consoles are dark. All the boldness is spent there; everything else stays quiet. (The
closing "Start here" block reuses it to bookend the page.)

**Tonal rhythm.** Grey paper throughout, interrupted twice: once by the dark console, once
by the white "Why AIWorks" band. Those are the two moments the page wants you to stop on,
so they're the only two that change colour.

**Numbering only where order is real.** `01`–`05` appears in the process section and
nowhere else.

## Quality floor

- Responsive from 320px up
- Visible keyboard focus on every interactive element
- `prefers-reduced-motion` respected — the log renders instantly, the marquee stops
- Semantic landmarks, skip link, `aria-live` on the log, `aria-pressed` on the chips
- Native `<details>` accordion for the FAQ — accessible with zero JS
- No external JS. Fonts are the only network request; system fallbacks are defined.
- Motion is CSS transforms and transitions; no `requestAnimationFrame` loops.

---

## Before you launch — edit these

Everything below is placeholder and must be replaced with the real thing.

1. **Contact details** — `hello@aiworks.example` appears in the CTA block, the footer, and
   the form's fallback message. Also the "book 30 minutes" link, which currently goes nowhere.

2. **Form endpoint** — the form validates but sends nothing. Point it at a real service:

   ```html
   <form class="form rv" id="form" action="https://formspree.io/f/YOUR_ID" method="POST">
   ```

   ...then delete the `if (!form.getAttribute("action"))` branch at the bottom of the script.

3. **FAQ answers** — drafted from your positioning. The answers on data ownership,
   infrastructure and security are **commitments**; confirm each one matches your actual
   contracts before publishing.

4. **Proof** — the page deliberately contains no invented metrics, logos or testimonials.
   Adding two or three real ones (a named client outcome under "What measurable means", or
   a logo row under the hero) is by far the highest-leverage edit available.

5. **`og:url` and an OG image** — set the real domain and add a 1200×630 preview image.

6. **Analytics** — none is included. Add your snippet before `</body>`.

## Deploy

Any static host. Zero configuration.

- **GitHub Pages** — Settings → Pages → deploy from `main` / root. `.nojekyll` is included.
- **Netlify / Vercel / Cloudflare Pages** — connect the repo, no build command, publish
  directory `.`

---

© AIWorks. All rights reserved.
