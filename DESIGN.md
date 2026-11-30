---
version: 0.2
name: AnnaWorks Studio — annaworksstudio.com
colors:
  primary: "#ED7518"   # brand orange (logo spark) — primary CTA
  accent: "#E07B39"    # softer orange — highlights, captions family
  navy: "#0A2054"      # brand navy — logo background, footer surface
  bg: "#131315"        # site background (dark theme)
  card: "#1E1E22"      # card surface
  text: "#F5F1EA"      # body text on dark
  muted: "#BDB5A9"     # secondary text on dark
typography:
  headings: "\"Sora\", sans-serif"
  body: "\"Plus Jakarta Sans\", system-ui, sans-serif"
  headlineWeight: 800
  bodySize: 16px
  lineHeight: 1.6
radius:
  card: 18px
  button: 999px
spacing:
  section: 56px
  cardGap: 14px
---

# AnnaWorks Studio — Design Rules

Rules for annaworksstudio.com (GitHub Pages repo: warniaku.github.io) and any
AnnaWorks Studio landing page. Follow these before inventing new styles.
Updated 30 Nov 2026 to match the site as it actually ships (dark theme) plus
the anti-"AI look" polish pass of the same date.

## Brand

- Logo: "Garis Spark" — one continuous orange line forming A→W with a
  four-point AI spark, on navy. Master file lives in the studio goal files.
- Voice: warm, concrete, proof-first. Show real work (embedded videos),
  no stock-photo filler, no purple gradients, no generic AI look.

## Color usage

- The site is a dark theme: background `#131315`, cards `#1E1E22`,
  body text `#F5F1EA`, secondary text `#BDB5A9`.
- Primary CTA (nav button, hero primary button, active filter chip) uses
  brand orange `#ED7518`. Softer orange `#E07B39` and its bright sibling
  are for highlights, kickers, numbers and hover accents.
- Navy `#0A2054` is the footer surface and the logo background. It is not
  a page background.
- Never introduce a new hue without updating this file first.

## Typography and the anti-"AI look" rules

- Headings in Sora, body in Plus Jakarta Sans. Headings use
  `text-wrap: balance`; stat numbers use tabular figures.
- Labels (eyebrows, kickers, tags, ticker, brand subline) are sentence case
  with tight letter-spacing. Tracked-out uppercase labels are the single
  most recognisable template tell — do not reintroduce them.
- Use typographic quotes (“ ”) in copy, not straight quotes.

## Layout

- One column, max content width 1120px, generous whitespace.
- Sections separated by about 56px; cards have 18px radius.
- Card hovers are per role: content cards lift, data cards (pillars,
  members, stats, services) only deepen their border and shadow.
- Every service section ends with exactly one CTA (email or Telegram).
  The owner's personal WhatsApp number is never published on the site.

## Media

- Portfolio videos are embedded from YouTube (unlisted is fine for
  not-yet-aired samples); never commit raw MP4 files to the repo.
- Images: real screenshots/photos of our work first; generated images must
  match the brand colors above.

## Accessibility

- Text contrast at least 4.5:1 against its background.
- Buttons and links keep a visible focus state; interactive elements have
  an `:active` state.
- Videos always carry captions in the video itself.
