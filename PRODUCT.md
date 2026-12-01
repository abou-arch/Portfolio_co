# PRODUCT.md: aboucamara.org, home page (EN + FR)

Facts only. Sources: `src/pages/index.html`, `src/pages/fr/index.html`, `README.md`,
`.bunshin/harvest/facts.md`. Anything not here is not claimed on the site.

## Platform
A static marketing site served by Cloudflare Workers (static assets, `wrangler.jsonc`), with
security headers and a strict CSP in `_headers` (scripts from self only; styles self + Google
Fonts; the contact form posts to a Make webhook).

## Stack
Plain HTML, CSS and JavaScript, no dependencies and no package manager. Page bodies live in
`src/pages/*.html` (English) and `src/pages/fr/*.html` (French); `python3 tools/build.py` wraps
them with the shared head, header, mobile menu and footer and writes the served `.html` files.
One shared stylesheet (`style.css`) and one shared script (`motion.js`) for every page.

## Users
Founders and small teams running small businesses and online shops, in Europe and in West Africa
(francophone), reading in English or French. They usually arrive from a link shared on LinkedIn
or in a message, on a phone (assumption: the channel is not measured). They are not technical
buyers: they want more customers, not a stack.

## Product purpose
Get a qualified enquiry through the contact form: the visitor understands what Abou does, sees
that it is real work, trusts the process, and writes a few lines.

## Positioning
"I build systems that bring you customers." One person handles four disciplines that depend on
each other, so nothing falls between them: consulting & strategy, sales systems, development &
automation, product design. Engineer by training (Big Data), works alone and directly, from Fès,
Morocco, remotely.

## Operating context
Bilingual, EN and FR, kept consistent (the FR home is a full counterpart, case studies are in
English). Prices are not shown on purpose: scope and a fixed price come in writing after the first
call. Reply within 48 working hours.

## Capabilities and constraints
- Primary action: the contact form (name, email, project type, budget range in euros with FCFA
  and MAD welcome, message, honeypot), posting to a Make webhook, with an email fallback if the
  request fails. Secondary: a 30-minute call on cal.com; email.
- Must work without JavaScript (content visible, navigation reachable), respect
  `prefers-reduced-motion`, keyboard and visible focus, WCAG 2.2 AA contrast.
- No new third-party origins without updating the CSP in `_headers`.
- Shared header, footer and stylesheet are used by every other page: the home redesign must not
  break them (the other pages follow later with `paint`).

## Brand commitments (preserve mode, chosen by the user)
- Keep: the warm ivory ground, near-black ink, the taupe/brass accent; the still-life imagery
  (basalt, smoked glass, brass, limestone, raking window light); the transparent cutout portrait
  in About; the huge scrolling name in the hero (with its pause button).
- May change: typography, layout, rhythm, motion.
- Logo: the "A" monogram with a small taupe star (inline SVG). Unchanged.

## Evidence on hand
- Four real projects with real screenshots: YEM'S (online shop for a shoe and leather-goods house
  in Cotonou: brand, copy, made-to-measure configurator, pay-on-delivery checkout, admin), Lead
  Automation (lead scoring engine, validated prototype, Make + Google Sheets; the case study
  explains a mistake in his own scoring), Olist E-commerce Dashboard (public dataset; dashboard
  ready, write-up to come), Eidia Orientation (student guidance web app, live demo).
- Certificates (programming, data analysis, software architecture, leadership), originals online.
- A five-step process with concrete commitments: a 30-minute call, a written proposal within 48
  hours with a fixed price, weekly updates, 30 days of support after launch.

## Never invent
Testimonials, client quotes or logos, ratings, prices or rates, results, conversion figures,
years of experience, number of clients, availability status, photographs of Abou at work or of
Fès, articles. What is missing stays generic on the page (see `.bunshin/harvest/missing.md`).

## Product principles
1. Proof over promise: real screenshots, real steps, real commitments.
2. One person, one system: the page shows how the four disciplines connect, not four products.
3. Direct: say what happens next and when (48 hours, fixed price, weekly update).
4. Calm and precise: an editorial, quiet page; motion supports reading, never performs.

## Accessibility and inclusion
WCAG 2.2 AA (text 4.5:1, large text and UI 3:1), visible focus, targets at least 24 px, a
working page without JavaScript, reduced motion honoured effect by effect, French typography
(non-breaking spaces before : ; ? !), `lang` on both versions and on the language switch.
