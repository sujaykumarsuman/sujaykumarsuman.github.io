# Editing site content

All visible text and data on the portfolio (**sujaykumar.dev**) comes from a
single file: **`data.json`** at the repo root. It is the source of truth for
content.

`app.jsx` fetches `data.json` on load (`cache: 'no-cache'`), stores it on
`window.PORTFOLIO_DATA`, and passes it to the React components in
`sections.jsx`. Those components hold **no user-facing strings of their own** —
every label, paragraph, URL, and stat is read from `data.json`.

> **The golden rule:** content edits go in `data.json`. Never hardcode copy in
> `sections.jsx`, `app.jsx`, or `index.html`. If you're editing text, you're
> editing `data.json`.

To change content, edit `data.json` and open a PR. On merge to `main`, GitHub
Pages redeploys and the change goes live. No code changes are needed for typical
updates.

---

## Top-level shape

```jsonc
{
  "meta":            { /* identity: name, role, location, email, all URLs */ },
  "nav":             { /* nav link labels + IDs, theme-toggle aria label */ },
  "hero":            { /* meta labels, CTAs, terminal mockup lines, stat cards */ },
  "about":           { /* section header, bio paragraphs, "At a glance" sidebar */ },
  "skills":          { /* section header + grouped skill chips */ },
  "experience":      { /* section header, upcoming badge, timeline of roles */ },
  "projects":        { /* section header, wheel labels, hub link, postcard items */ },
  "recommendations": { /* section header, labels, endorsement carousel items */ },
  "writing":         { /* section header + writing list (defined but NOT mounted) */ },
  "resume":          { /* resume card eyebrow / title / subtitle / CTA labels */ },
  "contact":         { /* "Connect" card copy, icon labels, social links */ },
  "footer":          { /* footer prefix, right-hand text, AI-agents footnote */ }
}
```

Section components render in this order (see `app.jsx`): NavBar, then a
`<main class="app">` holding Hero → About → Skills → Experience → Projects →
Recommendations → Resume → Contact. The `<footer>` is rendered inside the
Contact section.

> **Note on `writing`:** the `writing` key and its `Writing` component exist and
> are wired to render, but `Writing` is **not currently mounted** in `app.jsx`.
> Editing `writing` changes nothing on the live page until it's added back to the
> `App` tree. This is intentional (kept for later).

---

## Key-by-key reference

### `meta` — identity, reused everywhere
`name`, `firstName`, `lastName`, `handle`, `brand` (the nav wordmark), `role`,
`location`, `tagline`, `email`, and the canonical URLs: `resumeUrl` (path under
`assets/resume/`), `githubUrl`, `linkedinUrl`, `leetcodeUrl`,
`recommendationsUrl`. Other sections point at these by key rather than repeating
URLs.

### `nav`
`themeToggleAriaLabel`, and `links[]` — each `{ id, label }`. `id` must match a
section's `id` attribute (e.g. `experience`, `skills`); the scroll-spy highlight
keys off it. Labels are free text and intentionally differ from section titles
(e.g. label `Stack` → `#skills`, `Work` → `#experience`, `Praise` →
`#recommendations`).

### `hero`
`metaLabels.{role,location}`, `ctas[]`, `terminal.{title,lines[]}`, `stats[]`.
- `ctas[]`: each `{ label, style ("primary"|"ghost"), arrow? }` plus either
  `href` (literal anchor) or `action: "email"` (resolves to `mailto:` +
  `meta.email`).
- `terminal.lines[]`: string array joined with `\n` into a `<pre>`; empty
  strings render blank lines.
- `stats[]`: each `{ value, label }`.

### `about`
`header` (`{ index, title, subtitle }` — the shared section-header shape),
`paragraphs[]` (bio, one `<p>` each), and `atGlance.{ title, items[] }` where each
item is `{ label, value }`.

### `skills`
`header`, plus `groups[]` — each `{ name, items[] }`. `items` is a flat string
array of skill chips. Groups render numbered in array order.

### `experience`
`header`, `upcomingBadge` (badge text), and `items[]` — the role timeline (an
accordion; the first non-`upcoming` role is expanded by default). Each item:

```json
{
  "company": "Some Co",
  "role": "Title",
  "period": "Jan 2027 — Present",
  "summary": "One-line summary shown when expanded.",
  "tech": ["Go", "Kubernetes"],
  "highlights": ["What you shipped.", "Another bullet."],
  "upcoming": true
}
```

`tech` and `highlights` are optional (rendered only when non-empty). `upcoming:
true` gives the item a dashed treatment and appends the `upcomingBadge`.

### `projects`
Rendered as a floating "wheel" of polaroid postcards (drag, swipe, sideways
scroll, arrow keys/buttons, or click a side card). Kept deliberately minimal.

- `header`, `labels.{ carousel, previous, next, hint }` (aria labels + the
  desktop hint line), and `hub.{ label, linkText, href }` (the line under the
  wheel that links the projects hub).
- `items[]` — each postcard: `id`, `name`, `tagline` (one line; clamps at two),
  `mark` (the big italic glyph on the "photo", e.g. `Cd`), `where` (small caption
  on the photo: a route or repo owner), `stamp` (status on the postage stamp),
  `year`, `href` (where the card opens), `linkLabel` (`Source` / `Open` /
  `Visit`), `accent` (`terracotta` · `sage` · `lavender` · `sand`), optional
  `kind: "hub"` (dark dotted photo, used for the projects-hub card), and optional
  `mock` — an animated SVG scene drawn in place of the photo. `mock.type` is one of
  `qr` · `pipeline` (`lanes[4]`) · `tree` (`nodes[7]`, `query`) · `wal`
  (`lines[]`) · `tokens` (`prompt`, `options[[token, percent]×3]`) · `hub`
  (`tiles[6]`); a new type needs a component in `PostcardMock` (sections.jsx).
  Without `mock`, the photo shows `mark` as a big italic glyph.

The wheel shows the active card plus two either side and wraps round, so any
number of items works.

### `recommendations`
`header`, `seeAllLabel`, `linkedinIconLabel`, `navAriaLabels.{ previous, next }`,
and `items[]` (a carousel). Each item: `{ name, company, linkedin, relationship,
date, text }`. `text` may contain `\n\n` for paragraph breaks; the avatar
initials and dot labels are derived from `name`. The "see all" link points at
`meta.recommendationsUrl`.

### `writing` (not currently mounted)
`header` and `items[]` (each `{ title, summary, date, href }`). See the note
above — editing this has no visible effect until `Writing` is remounted in
`app.jsx`.

### `resume`
Labels only: `eyebrow`, `title`, `subtitle`, `primaryCta`, `ghostCta`. The CTA
targets are `meta.resumeUrl` (primary) and `meta.githubUrl` (ghost).

### `contact`
`header`, `headline`, `body`, `labels.{ sendEmail, copyEmail, copied, emailCopied
}` (for the mail + copy-to-clipboard buttons), and `socials[]` — each
`{ label, metaKey }`, where `metaKey` names a URL field in `meta`. Add/remove a
social link with a single entry here.

### `footer`
`leftPrefix` (e.g. `©`) and `rightText`. The year and `meta.name` are appended
automatically. Optional `agents.{ label, links[] }` renders the centre
"For AI agents: llms.txt · llms-full.txt" footnote.

### `llms.txt` / `llms-full.txt` (repo root, not `data.json`)
Plain-text versions of the site for AI agents and crawlers (the page itself is
rendered by JavaScript, so its raw HTML carries almost no text). `llms.txt` is
the short index ([llmstxt.org](https://llmstxt.org) format); `llms-full.txt` is
the whole page as text. They are hand-written — **update them when `data.json`
content changes** (roles, projects, contact). `index.html` also links them in a
`<link rel="alternate">` and a visually hidden note inside `#root`.

---

## Common edits

**Update the resume PDF** — drop the new file into `assets/resume/` (e.g.
`sujay_resume_v7.pdf`), then point `meta.resumeUrl` at it.

**Add a role** — append to `experience.items` (shape above). Newest usually goes
first; add `"upcoming": true` for a not-yet-started role.

**Add a project** — append to `projects.items` (fields above), reusing an
existing `accent`. Also add a line for it to `llms.txt` and `llms-full.txt`.

**Reorder / rename nav** — edit `nav.links`. Keep each `id` matching a section
`id`; `label` is free text.

**Edit the hero terminal** — edit `hero.terminal.lines` (string array).

**Change social links** — edit `contact.socials[]` (label + `metaKey`) and, if
adding a new destination, the corresponding URL in `meta`.

---

## Validation

`data.json` is plain JSON — no comments, no trailing commas. After editing,
validate before committing:

```bash
python3 -c "import json; json.load(open('data.json'))"
```

The site fetches `data.json` at runtime, so any parse error surfaces in the
browser console **and** on-screen as a "Couldn't load data.json" message. Preview
locally (`python3 -m http.server 8080`, then open <http://localhost:8080/>)
before opening a PR.

See also: [`DESIGN.md`](DESIGN.md) for the visual system, [`AGENT.md`](AGENT.md)
for the full working guide.
