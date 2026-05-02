# Inspiration and Pattern References

Sites and sources worth studying for specific UI/UX patterns. Organized by what you can learn from each.

---

## UI patterns by category

### Clean, minimal product UI
Study for: spacing discipline, typography, restrained color, hierarchy

- **Linear** (linear.app) — exceptionally clean dark-mode product UI; every spacing decision is intentional
- **Vercel** (vercel.com, vercel.com/dashboard) — benchmark for clean developer-tool UX
- **Railway** (railway.app) — modern dark-mode SaaS; excellent information density
- **Resend** (resend.com) — excellent typography and whitespace discipline
- **Turso** (turso.tech) — clean developer tool visual language

### Data-dense dashboards
Study for: information hierarchy at high density, table design, chart integration

- **Stripe Dashboard** — the reference implementation for financial SaaS dashboard
- **Supabase Dashboard** (app.supabase.com) — open source; excellent data-heavy UI
- **PlanetScale Dashboard** — high-quality database management UI
- **Fly.io Dashboard** — developer tool with strong visual consistency

### Portfolio and personal sites
Study for: typography, whitespace, visual personality, hierarchy

- **paco.me** — minimal, strong typographic choices
- **rauno.me** — exceptional animation restraint and product taste
- **joshwcomeau.com** — excellent readability and interactivity
- **leerob.io** — clean, minimal, developer-focused

### Landing page excellence
Study for: conversion-focused hierarchy, visual storytelling, motion

- **Stripe** (stripe.com) — the long-standing benchmark for SaaS landing pages
- **Vercel** (vercel.com) — developer-facing landing with strong visual identity
- **Tailwind CSS** (tailwindcss.com) — excellent documentation site; great type
- **Linear** (linear.app) — consistent visual language from landing to product

---

## UI pattern libraries (without a framework)

### UI Verse
**url:** https://uiverse.io  
Open-source UI elements and micro-interactions. CSS and Tailwind. Good for specific component inspiration without committing to a full system.

### shadcn/ui example blocks
**url:** https://ui.shadcn.com/blocks  
Pre-built page sections and layouts using shadcn/ui components. Direct reference for component composition patterns.

### Aceternity UI
**GitHub:** https://github.com/aceternity/ui (aceternity.com/components)  
Animated components and blocks. Useful for tasteful motion inspiration in marketing and portfolio contexts.

---

## Color tools

| Tool | URL | Use |
|---|---|---|
| Radix Colors | radix-ui.com/colors | Perceptually balanced color scales; designed for dark mode |
| Oklch Color Picker | oklch.com | Perceptually uniform color model; great for generating palettes |
| Coolors | coolors.co | Palette generation and exploration |
| Color Hunt | colorhunt.co | Curated color palettes |
| WebAIM Contrast Checker | webaim.org/resources/contrastchecker | WCAG contrast verification |
| Polychrome | polychrome.com | Color system generation |

---

## Typography tools

| Tool | URL | Use |
|---|---|---|
| Google Fonts | fonts.google.com | Font discovery and pairing |
| Fontjoy | fontjoy.com | Font pairing via ML |
| Modular Scale | modularscale.com | Type scale calculation |
| Typescale | typescale.com | Visual type scale preview |
| Variable Fonts | v-fonts.com | Variable font discovery |

---

## Motion references

### motion.dev
Official documentation for the Motion library (Framer Motion). The examples page demonstrates tasteful application of animation.

### Animations on the Web (Emil Kowalski)
**url:** animations.dev  
Focused course and reference on thoughtful web animation. Excellent for understanding when and why to animate specific interactions.

---

## Accessibility references

| Resource | URL | Use |
|---|---|---|
| WCAG 2.1 | w3.org/TR/WCAG21 | The standard |
| ARIA Authoring Practices | w3.org/WAI/ARIA/apg | Component keyboard patterns and ARIA usage |
| WebAIM | webaim.org | Accessibility testing tools and guides |
| Deque University | dequeuniversity.com | Accessibility training and patterns |
| Inclusive Components | inclusive-components.design | Heydon Pickering's component pattern library with deep a11y focus |
| A11y Project | a11yproject.com | Community-maintained checklist and resources |

---

## Systematic references

### Material Design 3 (Google)
**url:** m3.material.io  
Strong documentation of component behavior, states, interaction patterns, and motion. Useful reference even when not using Material components.

**Why it matters:** Material's component specs document exhaustive state matrices, animation specifications, and keyboard behavior. Reference-quality even if you never use Material components.

### Apple Human Interface Guidelines
**url:** developer.apple.com/design/human-interface-guidelines  
Deeply considered guidelines for native Apple platforms. Highly applicable to web UI thinking on spacing, hierarchy, and interaction.

**Why it matters:** The sections on "Navigation," "Layout," and "Feedback" are platform-agnostic and contain strong design thinking.

### Atlassian Design System
**url:** atlassian.design  
Atlassian (Jira, Confluence) design system. Excellent documentation of component rationale, variants, and accessibility.

**Why it matters:** Atlassian's products handle high information density at enterprise scale. Their component rationale documentation is some of the best-written in the industry.

---

## What to look for when studying reference UIs

When examining a well-designed interface, specifically analyze:

1. **Spacing:** How much vertical space between sections? Between related items? What is the ratio?
2. **Type:** How many type sizes used? What are the sizes? What is the line height?
3. **Color:** How many colors? What is the accent color? What colors are used for status?
4. **Interaction:** Hover states — subtle or pronounced? Duration? What transitions?
5. **Hierarchy:** What's the first thing you look at? Why?
6. **Empty states:** What happens when there's no data?
7. **Error states:** How are errors displayed?
8. **Mobile:** Does it hold up at 375px?
