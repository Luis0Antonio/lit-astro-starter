# DESIGN.md — Lit Astro Starter (Template)

> WebDesigner fills in this file per client before FrontendEngineer starts building.
> Every token in this file maps directly to a CSS variable in `src/styles/global.css`.

---

## Colours

| Token              | Value     | Usage                               |
|--------------------|-----------|-------------------------------------|
| Brand primary      | `#1A56DB` | CTAs, links, active states          |
| Brand dark         | `#1245B0` | Hover on primary buttons            |
| Brand light        | `#EBF2FF` | Tinted backgrounds, pill badges     |
| Surface            | `#FFFFFF` | Page and card backgrounds           |
| Surface alt        | `#F8FAFC` | Alternating section backgrounds     |
| Text primary       | `#0F172A` | Body copy, headings                 |
| Text muted         | `#64748B` | Supporting text, labels             |
| Border             | `#E2E8F0` | Card outlines, dividers             |

**How to update:** Change the hex values in `:root { }` in `src/styles/global.css`.

---

## Typography

| Role     | Font family             | Weight(s)   |
|----------|-------------------------|-------------|
| Headings | Plus Jakarta Sans       | 600, 700, 800 |
| Body     | Inter                   | 400, 500, 600 |

**Google Fonts import** is already configured in `src/layouts/Layout.astro`.  
Replace the font names in both the `<link>` tag and the `--font-heading` / `--font-body` CSS variables when forking for a client.

---

## Layout

- **Max container width:** 72 rem (1152 px)
- **Section vertical padding:** 5 rem desktop / scales down on mobile
- **Section horizontal padding:** 1.5 rem mobile → 2 rem tablet → 3 rem desktop
- **Border radius:** sm `0.375rem` · md `0.75rem` · lg `1.25rem`

---

## Components

### Navbar
- Sticky, top-0, `z-index: 100`
- Background: white @ 92% opacity + backdrop blur
- Mobile: hamburger toggles inline drawer (pure CSS, zero JS)

### Hero
- Full-width section with gradient background (brand-light → surface)
- Left: headline (H1), subheadline, CTAs, social-proof badge
- Right (desktop only): client illustration / photo
- H1 font-size: fluid `clamp(2rem, 5vw, 3.5rem)`

### Services grid
- `auto-fit` CSS grid, min column 18 rem — single column at 375 px
- Card: white background, border, `border-radius: var(--radius-lg)`
- Icon: 2.75 rem square tile with brand-light background

### Tally form section
- Surface-alt background
- Max width 48 rem, centered
- Lazy-loaded via IntersectionObserver — does not block LCP

### Footer
- Dark background (`--color-text`)
- White brand name + muted link list + copyright

---

## Motion / accessibility

- Transitions: 0.2 s `ease` on hover states only — no entrance animations
- `prefers-reduced-motion`: inherited via browser defaults (no animations defined)
- All interactive elements are keyboard-reachable and have visible focus styles
- Spanish `lang="es"` set on `<html>`

---

## Mobile-first rules (375 px target)

- Every section stacks to single column below 768 px
- Minimum touch target: 44 px × 44 px
- Font size never below 14 px for body text
- Images: `max-width: 100%`, explicit `width`/`height` to prevent CLS
