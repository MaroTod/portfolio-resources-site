# Saved, with taste

**A designer's saved folder, opened up to help other designers.**

Hi, I'm Marino. For years I've been saving design and tech posts on Instagram —
AI taste, agents, UX/UI, portfolio advice, tools, coding. Instead of letting
them sit in a private folder, I'm sharing them here so other designers can
use them too.

Every card credits its original author and links back to their post.
Explore, save what helps you, and pass it on.

Agents don't have taste. You do — now go help someone else build theirs.

## What's inside

2,405 design & tech resources, in eight categories:

| Category | Count | What it is |
| --- | ---: | --- |
| AI Taste | 23 | Taste Skill, teaching agents taste, anti-AI-slop skills, curation |
| AI & Agents | 409 | Claude, ChatGPT, agents, prompting, AI tools and workflows |
| Design & UX | 1,231 | UX/UI, product design, design systems, typography, branding |
| Portfolio & Career | 108 | Portfolios, case studies, hiring, freelancing as a designer |
| Tools & Resources | 265 | Figma, plugins, templates, mockups, fonts, resource lists |
| Coding & Web | 261 | Frontend, JavaScript, CSS, Webflow/Framer, no-code, dev tools |
| Product & Business | 70 | Product management, startups, SaaS, tech products |
| Inspiration & Visual | 38 | Design inspiration, motion, illustration, visual showcases |

Plus **★ Marino's picks** (70): the hand-curated portfolio + AI-taste set
this project started with, filterable on the site.

Features: category filters with counts, live search (press `/` to focus,
`Esc` to clear), newest/oldest sort, incremental rendering (60 cards at a
time, "Show more"), responsive layout, keyboard-friendly controls.
No build step, no dependencies. Google Fonts (Fraunces + Inter) with
graceful system-font fallbacks.

## Coverage note

- Source: Marino's Instagram saved items. The saved list counted 5,411
  posts; Instagram returned 4,670 of them (the rest appear deleted, private
  or unavailable). All returned posts were scanned.
- Only design & tech resources are included (2,404 of the returned posts,
  plus 1 hand-curated pick Instagram didn't return this time = 2,405).
  Travel, food, lifestyle, entertainment and other non-design/tech saves
  were excluded.
- Categorization is automated from captions and post summaries, so a few
  items may sit in a neighbouring category. Titles/summaries are short
  extracts; no raw captions are reproduced.
- All posts belong to their authors; this site only links to them, with
  credit on every card.

## Project structure

```
.
├── index.html            # the site (loads data/resources.js)
├── data/
│   ├── resources.js      # window.RESOURCES — what the page renders
│   └── resources.json    # same data as JSON, for reuse
├── README.md
└── .gitignore
```

`data/resources.js` is a plain script assignment, so the site works opened
directly from disk (`file://`) and on any static host. If you edit the data,
keep the `.js` and `.json` in sync.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

### Vercel (from GitHub)

1. Push this folder to a GitHub repository.
2. In [Vercel](https://vercel.com), choose **Add New → Project** and import
   the repository.
3. Framework preset: **Other**. No build command, no output directory
   override — Vercel serves `index.html` as-is.
4. Deploy. Every push to the main branch redeploys automatically.

### Anywhere else

It's plain static files: GitHub Pages, Netlify, Cloudflare Pages, or any web
server will host it unchanged. No `vercel.json` is needed.

## Adding a resource

Add an entry to `data/resources.json`, then mirror it in
`data/resources.js` (same array, assigned to `window.RESOURCES`):

```json
{
  "category": "ai-taste | ai-agents | design-ux | portfolio-career | tools-resources | coding-web | product-business | inspiration-visual",
  "author": "instagram-username",
  "date": "2026-12-19",
  "title": "Short title",
  "summary": "One line on why it's worth keeping.",
  "instagram": "https://www.instagram.com/p/…/",
  "external": [{ "label": "example.com", "href": "https://example.com" }],
  "keywords": "extra search terms",
  "featured": true
}
```

`featured` is optional — set it for Marino's picks.

## License

Viewing and using the resources is welcome. The code, design and dataset
are **not** open for reuse or redistribution — see [LICENSE](LICENSE).

## Sharing

Found something useful? Share this project with a designer friend.
If you're an author featured here and want a card changed or removed,
open an issue — happy to fix it.
