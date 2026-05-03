# Lit Astro Starter

Reusable baseline Astro project for Lit agency landing pages.  
Fork this repo for each new client project.

**Stack:** Astro · Tailwind CSS v4 · Cloudflare Pages · Tally forms

---

## Quick start

```sh
# 1. Clone / fork
git clone <this-repo> my-client-name
cd my-client-name

# 2. Install
npm install

# 3. Dev server
npm run dev          # http://localhost:4321

# 4. Build
npm run build        # outputs to ./dist

# 5. Preview built output
npm run preview
```

---

## Project structure

```
/
├── public/
│   ├── favicon.svg
│   ├── favicon.ico
│   ├── og-default.jpg       ← replace with client OG image
│   ├── _headers             ← Cloudflare security + cache headers
│   └── _redirects           ← Cloudflare redirects (add as needed)
├── src/
│   ├── layouts/
│   │   └── Layout.astro     ← Base HTML, meta tags, structured data
│   ├── components/
│   │   ├── Navbar.astro     ← Sticky responsive nav
│   │   ├── Hero.astro       ← Hero section (prop-driven)
│   │   ├── Services.astro   ← Services/features card grid
│   │   ├── TallyForm.astro  ← Tally.so form embed (inline or popup)
│   │   └── Footer.astro     ← Site footer
│   ├── pages/
│   │   └── index.astro      ← Landing page (all copy lives here)
│   └── styles/
│       └── global.css       ← CSS variables (brand tokens) + utilities
├── wrangler.toml            ← Cloudflare Pages / Workers config
├── astro.config.mjs
└── tsconfig.json
```

---

## Forking for a new client

1. **Copy the repo** — `git clone` then `git remote set-url origin <new-client-repo>`.
2. **Update brand tokens** in `src/styles/global.css` under `:root { }`.  
   Match every `--color-*` and `--font-*` to the client's DESIGN.md.
3. **Replace copy** in `src/pages/index.astro` — every visible string is a prop.  
   Copy comes from Copywriter's approved doc. Never hard-code placeholder text.
4. **Replace the Tally form ID** — search for `REEMPLAZAR_CON_ID_DE_TALLY` and
   swap in the real ID from the client's Tally workspace.
5. **Replace OG image** — add `public/og-default.jpg` (1200×630 px).
6. **Update `wrangler.toml`** — change `name` and `SITE_NAME`.
7. **Deploy** — see Cloudflare Pages section below.

---

## Theming (DESIGN.md → CSS variables)

All visual brand decisions live in **`src/styles/global.css`** as CSS custom properties:

| Variable             | Role                                 |
|----------------------|--------------------------------------|
| `--color-brand`      | Primary / CTA colour                 |
| `--color-brand-dark` | Hover state for primary buttons      |
| `--color-brand-light`| Tinted backgrounds (hero, pills)     |
| `--color-surface`    | Page background                      |
| `--color-surface-alt`| Alternating section background       |
| `--color-text`       | Body text                            |
| `--color-text-muted` | Secondary / supporting text          |
| `--color-border`     | Card borders, dividers               |
| `--font-heading`     | Heading typeface (Google Fonts)      |
| `--font-body`        | Body typeface (Google Fonts)         |
| `--section-py`       | Vertical padding for all sections    |
| `--container-max`    | Max content width                    |

Update `Layout.astro` to load the correct Google Fonts for the client.

---

## Components reference

### `<Hero>`

| Prop             | Type     | Required | Description                                      |
|------------------|----------|----------|--------------------------------------------------|
| `headline`       | string   | yes      | H1 text. Target ≤60 chars for mobile.            |
| `subheadline`    | string   | yes      | Supporting paragraph under H1.                   |
| `ctaLabel`       | string   | yes      | Primary button text.                             |
| `ctaHref`        | string   | yes      | Primary button link (e.g. `#contacto`).          |
| `secondaryLabel` | string   | no       | Second button text (omit to hide).               |
| `secondaryHref`  | string   | no       | Second button link.                              |
| `imageSrc`       | string   | no       | Hero illustration / photo path.                  |
| `imageAlt`       | string   | no       | Alt text (required when `imageSrc` is set).      |
| `badge`          | string   | no       | Social-proof line below CTAs.                    |

### `<Services>`

| Prop            | Type            | Required | Description                              |
|-----------------|-----------------|----------|------------------------------------------|
| `heading`       | string          | yes      | Section H2.                              |
| `items`         | ServiceItem[]   | yes      | Array of `{ icon, title, description }`. |
| `eyebrow`       | string          | no       | Small text above heading.                |
| `subheading`    | string          | no       | Paragraph below heading.                 |
| `altBackground` | boolean         | no       | Use `--color-surface-alt` background.    |

### `<TallyForm>`

| Prop          | Type              | Required | Description                                     |
|---------------|-------------------|----------|-------------------------------------------------|
| `formId`      | string            | yes      | Tally form ID from your share URL.              |
| `mode`        | `inline\|popup`   | no       | `inline` embeds the form; `popup` shows button. |
| `heading`     | string            | no       | Section H2.                                     |
| `subheading`  | string            | no       | Section supporting text.                        |
| `popupLabel`  | string            | no       | Button label (popup mode only).                 |

---

## Cloudflare Pages deployment

### Option A — Dashboard (recommended for first deploy)

1. Push your fork to GitHub.
2. In Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages**.
3. Connect your GitHub repo.
4. Build settings:
   - **Framework preset:** Astro
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
5. Click **Save and Deploy**.  
   Cloudflare generates a preview URL: `https://<project>.pages.dev`.

### Option B — Wrangler CLI

```sh
npm install -g wrangler
wrangler login
npm run build
wrangler pages deploy dist --project-name=<project-name>
```

### Preview deploys

Every branch push creates an isolated preview URL. Share with ProjectManager
and client for review before merging to the production branch.

---

## CMS selection decision tree

Choose the lightest CMS that meets the project scope:

```
Does the client need to edit content after launch?
│
├─ NO  → No CMS needed.
│        Maintain copy directly in src/pages/*.astro.
│        (Static, zero-dependency, maximum performance.)
│
└─ YES
   │
   ├─ Is the content structure simple (text, images, one page type)?
   │   └─ YES → PagesCMS  (https://pagescms.org)
   │             - Git-based, zero infrastructure.
   │             - Works directly with your GitHub repo.
   │             - Best for brochure sites and simple landing pages.
   │             - Free tier covers most Lit projects.
   │
   └─ NO
      │
      ├─ Does the client need relational content, multiple content
      │  types, or team-based workflows?
      │   └─ YES → Strapi  (self-hosted or Strapi Cloud)
      │             - Full headless CMS with REST + GraphQL.
      │             - Deploy on Fly.io (region: GRU – Sao Paulo)
      │               for lowest latency from Peru.
      │             - Use for: blog + landing, product catalogue,
      │               multi-page sites with relationships.
      │             - Overkill for a single landing page.
      │
      └─ Does the client need lightweight auth, file uploads,
         or a form backend in addition to a CMS?
          └─ YES → PocketBase  (https://pocketbase.io)
                    - Single Go binary, SQLite-backed.
                    - Deploy on Fly.io (region: GRU – Sao Paulo).
                    - Built-in auth, realtime, file storage.
                    - Use for: landing page + lead capture,
                      member portals, small web apps.
                    - NOT suitable for heavy relational content.
```

### Fly.io region note

Always deploy Fly.io backends to **GRU (São Paulo)** — the closest available
region to Peru. Document the region in your first deploy comment.

```sh
fly launch --region gru
```

---

## Performance checklist (Cloudflare performance bar)

Before sending a preview URL to ProjectManager, verify:

- [ ] LCP < 2.5 s (measure with Lighthouse / PageSpeed Insights)
- [ ] CLS < 0.1 (no layout shifts from font loading or images without dimensions)
- [ ] INP < 200 ms (minimal JS — this starter ships ~0 KB JS for static sections)
- [ ] Mobile layout at 375 px viewport — use Chrome DevTools device emulator
- [ ] All images have explicit `width` and `height` attributes
- [ ] Google Fonts loaded with `display=swap` (already set in Layout.astro)

---

## Done checklist (per issue)

- [ ] Cloudflare preview URL is live and publicly accessible
- [ ] Page matches DESIGN.md colors and fonts
- [ ] All copy from the approved copy doc appears verbatim
- [ ] Page is mobile-responsive at 375 px
- [ ] Tally form embed renders and submits
- [ ] Comment on the issue includes: preview URL, CMS choice, any DESIGN.md deviations

---

## Commands reference

| Command              | Action                                    |
|----------------------|-------------------------------------------|
| `npm run dev`        | Start dev server at `localhost:4321`      |
| `npm run build`      | Build to `./dist`                         |
| `npm run preview`    | Preview the built output locally          |
| `npm run astro add`  | Add an Astro integration                  |
| `npx astro check`    | TypeScript type-check all `.astro` files  |
