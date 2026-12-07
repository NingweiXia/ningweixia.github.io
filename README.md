# Ningwei Xia · personal academic homepage

This is a static single-file site (`index.html` + two images), hosted on GitHub Pages.
It needs no build step: edit `index.html`, commit, and the site updates within a minute or two.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: all five pages, styles and a short script |
| `brain_ink.png` | Hero image on Home (transparent PNG) |
| `portrait.png` | Comic portrait on Contact (transparent PNG) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `CNAME` | Only once a custom domain is set up (GitHub creates it automatically) |

## How the "pages" work

All five pages live in `index.html` as `<div class="view" id="...">` blocks:
`#home`, `#research`, `#publications`, `#log`, `#contact`.
The nav links switch between them with `#hash` links. Do not rename these ids.

## Routine updates (copy the existing pattern)

**News (Home).** Newest first, inside `<section class="news">`:

```html
<li><time datetime="2026-12-04">2026.12.04</time><span>One sentence about what happened.</span></li>
```

Keep about 4–6 items; move older ones to the Log instead of letting News grow.

**Log.** One `<details class="ly">` per year, newest year first. One line per event, newest first:

```html
<li><time>Dec 04</time><p>One sentence, one event.</p></li>
```

- Use `Dec 04` for a full date, `Dec` when only the month is known.
- Do not name a journal in submission or rejection entries. Name it only on the acceptance entry.
- Wrap hyphenated names in `<span class="nb">…</span>` so they do not break across lines (e.g. `<span class="nb">salty-words</span>`).
- **New year:** copy a whole `<details class="ly">…</details>` block, put it at the top, change the year, give it the `open` attribute, and remove `open` from the previous year. Only the current year should be open.

**Publications.** Inside the "Journal articles" or "Conference presentations" lists:

```html
<div class="pub"><b>2026</b><p><span class="me">Xia, N.</span>, Coauthor, A., &amp; Kambara, T. Title. <i>Journal,</i> volume, pages.</p></div>
```

`<span class="me">` highlights my name. Marks: `*` corresponding author, `<sup>†</sup>` equal contribution.

**Research projects.** Each project is an `<article class="p">` in the Projects list. The left column holds status, year, and lab/university on two lines (`Kambara Lab<br>Hiroshima University`). When a project is published, remove it from Projects (the paper lives in Publications).

**Home → Education / Positions.** `<div class="item">` rows. Dates are written `2025 – present` (en dash with spaces).

## Style rules (please keep)

- Colours are CSS variables at the top of the file (`--ink`, `--blue`, `--brass`, `--soft`, `--line`, `--bg`). Use them; do not add new colours.
- Fonts: Newsreader (headings, motto), Public Sans (body), Noto Serif SC (Chinese name only).
- No pill buttons, badges, icons or subtitle lines under headings. Links are plain text links.
- Do not list Zhenhong He on the Contact page. Contact shows the advisor (Toshimune Kambara) only.
- Emails stay as plain text with `[at]`, not `mailto:` links.
- Check every change at phone width (about 390 px) as well as desktop.
