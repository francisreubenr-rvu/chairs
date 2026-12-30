<p align="center">
  <a href="https://chairs-xi.vercel.app"><img src="docs/images/cover.webp" alt="Chairs, a training programme in how a committee actually works, argued from primary sources." width="100%"></a>
</p>

Chairs is the Advanced Diplomat Cohort programme for Diplomathon Global. It teaches delegates how a committee works, in six modules you can read alone or present live. Every line says which source document it came from.

**[Read the programme](https://chairs-xi.vercel.app)** · **[Open the deck](https://chairs-xi.vercel.app/deck/)** · **[Browse the library](https://chairs-xi.vercel.app/library/)**

| Read it | In any of seven themes |
|---|---|
| ![The Rules of Procedure module in the Paper theme](docs/images/module.webp) | ![The same module in the Blueprint theme](docs/images/blueprint.webp) |

## What's in it

- **Six modules,** each on a page of its own with a contents list.
- **A 116-slide deck** in one file that works offline.
- **A library of eleven portfolios** with the sources and laws to cite, filtered by committee.
- **Search** across everything, from any page.

## The programme

| Section | Slides | Source |
|---|---|---|
| Orientation | 4 | Programme framing, provenance legend |
| 1 · Rules of Procedure | 29 | `Rules of Procedure.pdf` p.1–13 · `Conference Preparation Guide.pdf` p.6–9 |
| 2 · Effective Communication | 14 | `Communication.pdf` p.1–5 |
| 3 · Design Thinking | 13 | `Design Thinking.pdf` p.1–5 |
| 4 · Entrepreneurship & Innovation | 14 | `Entrepreneurship & Innovation.pdf` p.1–6 |
| 5 · Major Events That Changed the World | 15 | `Major Events that Changes the World.pdf` p.1–3 |
| 6 · Company Portfolio | 19 | `company-portfolio-prep-track.md` §1–§7 · `Portfolio Prep Guide.pdf` p.1–2 · `Research Sources for Company Portfolios.pdf` p.1–4 |
| Portfolio Library | 6 appendix slides | `Research Sources for Company Portfolios.pdf` p.1–4 |
| Close | 2 | Synthesis, source map |

Deck total: 116 slides. Reading pages: 104 taught sections, plus eleven portfolio entries.

Module 1 is procedure only. Research, sourcing and company portfolio work sit in Module 6, where they belong.

## Where each line comes from

Every line on a slide is tagged:

- **Crimson tag**: traces to a Diplomathon source document, at the page named. In Module 1 these are binding procedural rules.
- **Green tag**: added instructional content. Named frameworks and documented dates, not Diplomathon rules.
- **Green-bordered box**: trainer technique, not a rule and not a source.

The Portfolio Library is reference material, kept out of the taught sequence.

## Run it

You only need Node.js. There is nothing to install.

```bash
git clone https://github.com/francisreubenr-rvu/chairs.git
cd chairs
node build.mjs                          # writes the site to dist/
npm test                                # checks slides, headings, links and anchors
python3 -m http.server 8000 -d dist     # then open http://localhost:8000
```

Vercel runs `node build.mjs` on every push and serves `dist/`.

## Deck controls

| Key | Action |
|---|---|
| `←` `→` `Space` | Previous / next slide |
| `M` | Module index |
| `G` | Overview grid of every slide |
| `/` | Search all slides |
| `T` | Theme picker, seven themes |
| `C` | Frame ratio: 16:9 or 2.39:1 scope |
| `S` | Slide sounds on or off |
| `P` | Print the deck as study notes |
| `?` | Keyboard reference |
| `Home` `End` | First / last slide |

Slide state, theme and sound choice are remembered per browser. Slides are linkable as `#s42`. Phones below 900px scroll the slide body rather than shrinking the canvas.

## Files

```text
content/parts/        the slides, one file per module
content/library/      the eleven portfolios
content/site.json     programme details and module outcomes
src/                  styles and scripts for the pages and the deck
build.mjs             turns content into the site and the deck
tests/                checks on the finished site
docs/                 design notes, rebuild plans and pictures
```

[Design notes](docs/design-notes.md) cover the themes, type, accessibility and photo credits.
