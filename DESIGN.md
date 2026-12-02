# Design system: Material register (home pages)

Written from the shipped code (`style.css`, `src/pages/index.html`, `src/pages/fr/index.html`,
`motion.js`, `tools/build.py`). The direction contract it implements is `.bunshin/direction.md`
(local, not committed).

Scope: the whole site. The home pages (body class `home`) carry the full catalogue layout;
every other page shares the same layer ("Material register, site-wide" block in `style.css`):
EB Garamond titles with an italic second voice, square corners (`--r-sm`, `--r`, `--r-lg` = 0),
an opaque header with no blur, labels and tags as brass small caps, chapter numbers as
catalogue labels, rules instead of panels (aside, CTA band, callouts, certificate thumbnails).

## Idea
A small catalogue of one practice. Warm ivory page, near-black ink, brass only on small labels.
Every discipline, project, portrait and step is shown like a catalogued object: a small-caps label
with a number, a book-serif title, a plain description, hairline rules between entries.

## Colour (tokens in `style.css :root`, names are protected)
| Token | Value | Use |
|---|---|---|
| `--bg` | #F5F4F0 | page |
| `--white` | #FBFAF7 | form fields |
| `--ink` | #171715 | text, buttons (16.3:1 on bg) |
| `--ink-2` | #3D3C37 | secondary text |
| `--muted` | #5F5E58 | lead text, labels, title italics (5.9:1) |
| `--soft` | #86837B | field borders (3.4:1, UI boundary) |
| `--line` / `--line-2` | #DEDDD7 / #C9C8C1 | hairline rules (decoration) |
| `--gold` | #715E49 | brass for text: label numbers (5.6:1) |
| `--accent` | #A18B70 | brass for decoration only: star, hover lines, quote rule (2.96:1, never text) |
| `--dark` | #1C1C19 | footer |
Error red for invalid fields: #9E3B2A.

## Type
- Display: **EB Garamond 400** (`--serif`), never bold. Italic carries the second voice of a
  title (`<em>`). h1 clamp(2.3rem, 3.9vw, 3.6rem) (FR slightly smaller at >= 1200 px), section h2
  clamp(2.5rem, 5.2vw, 4.6rem), entry titles 1.6 to 2.15rem. The scrolling name uses the same face.
- Text and labels: **DM Sans** 400 to 600 (`--sans`).
- Catalogue label `.cat`: DM Sans 500, .72rem, uppercase, tracking .13em, `--muted`; its number
  `.no` in `--gold` with tabular figures. Always put a literal space after the number span.
- Both faces self-hosted in `fonts/` (latin subsets), preloaded on the home pages, with
  metric-matched fallback faces so the swap does not move the hero.

## Form
- 12-column content width `--max: 1240px`, gutter `--gutter`, sections `--section` padding,
  each opening on a hairline (`.ruled::before`).
- Square corners: `.home` sets `--r-sm`, `--r`, `--r-lg` to 0.
- No cards, no panels, no shadows (except inside photographs). Images are frameless.
- Rows of entries share their lines: subgrid for the four disciplines (>= 1120 px) and the five
  steps (>= 1000 px); project pairs reserve two label lines and three title lines (>= 820 px).

## Components (home)
- Hero: scrolling name (`.marquee`), still life `figure.hero-still` with its label
  `Object 00`, h1, lead, primary button + link, index of the four disciplines.
- `.entries` / `.entry`: discipline entries (illustration, `N° 0x · Material` label, linked
  title, text, `.deliv` list, link). Phones: square thumbnail beside label and title.
- `.works` / `.work`: projects titled by outcome, honest status in the label
  (client shop launching soon, validated prototype, public dataset, guidance app).
- `.system-note`: a ruled row, italic line, sentence, action.
- About: `.about-portrait .bust` (cutout on a hairline) with a caption, `.facts`.
- `.steps`: label = number + real commitment, title, text.
- Contact: `.contact-head`, the form `#cf` (sticky beside the rest at >= 980 px),
  `.contact-more` with "What happens next", offers and ways.
- `.cta-dock`: phones only, the primary action docked between the hero and the contact section.

## Motion (`--ease-out` cubic-bezier(.16,1,.3,1))
- Reveals `.rv`: rise 12 px, .7 s, stagger 90 ms (max 270 ms), set by `motion.js`.
- Images settle from scale 1.04 in .7 s; the hero still life rises .7 s.
- Hover (fine pointers only): the discipline object scales 1.02 and the brass line under its
  label draws; titles and links draw their underline; .5 s.
- The name scrolls in 46 s, pausable (button), paused off screen.
- Reduced motion or no JS: nothing moves; the name stands once on the grid, sized to end before
  the still life; content shows at once.
- Forbidden: bounce, parallax, cursor followers, autoplaying carousels, durations over 700 ms
  (the 46 s name loop excepted).

## Accessibility rules kept by the code
Focus ring on every control; the mobile menu locks focus (everything else `inert`); invalid
fields get `aria-invalid` and a message tied with `aria-describedby`; without JS the form shows
an email/call note instead of a submit that would be dropped; touch targets >= 24 px (44 px for
buttons); print shows every section.
