# Design Spec: Portfolio Site — Senior Software Engineer

A complete, ready-to-implement design specification for a senior software engineer's portfolio site. This document is the direct input to `prompts/full-implementation.md`.

---

## Overview

**Product:** Personal portfolio for a senior software engineer  
**Goal:** Communicate technical depth and design taste simultaneously to engineering managers and hiring leads  
**Stack:** Next.js 14, TypeScript, Tailwind CSS 3, shadcn/ui, Framer Motion, MDX  
**Dark mode:** Dark by default, light mode toggle available

---

## Design tokens

### Color system
```css
/* Dark mode (primary) */
--bg-primary:    #09090b;     /* near-black with slight warmth */
--bg-secondary:  #18181b;     /* sidebar, code blocks, cards */
--bg-elevated:   #1c1c1f;     /* elevated cards */
--text-primary:  #fafafa;     /* main content */
--text-secondary: #a1a1aa;    /* labels, metadata, secondary */
--text-muted:    #71717a;     /* timestamps, captions */
--border:        #27272a;     /* all borders */
--accent:        #60a5fa;     /* blue-400 — links, CTAs */
--accent-hover:  #93c5fd;     /* lighter on hover in dark */

/* Light mode */
--bg-primary:    #ffffff;
--bg-secondary:  #f4f4f5;
--text-primary:  #09090b;
--text-secondary: #71717a;
--border:        #e4e4e7;
--accent:        #2563eb;     /* blue-600 — darker for light mode */
```

### Typography
- **Font:** Geist (from Vercel) — excellent for technical portfolios
- **Fallback:** `system-ui, -apple-system, sans-serif`
- **Scale:** `text-sm` (14) / `text-base` (16) / `text-xl` (20) / `text-2xl` (24) / `text-3xl` (30) / `text-4xl` (36) / `text-5xl` (48)
- **Body line height:** 1.6
- **Code font:** JetBrains Mono or Geist Mono

### Spacing
8pt base grid. Primary section gap: `py-20` (80px) desktop, `py-12` (48px) mobile.

### Radius
Minimal: `rounded-md` (6px) for most elements. `rounded-lg` (8px) for cards. `rounded-full` for avatar and badges.

---

## Screens

### 1. Home (`/`)

**Purpose:** Hire signal — communicate who you are, what you build, and invite next steps in 10 seconds.

**Sections:**

#### Hero
- Full-viewport-height (or at least 85vh)
- Content: Name (text-5xl, font-bold), role/title (text-xl, text-secondary), one-sentence description (text-lg, text-secondary, max-w-md)
- Two actions: "View my work" (primary button, anchors to #projects), "Contact me" (ghost button, links to /contact)
- Subtle gradient background: radial-gradient from `blue-900/20` at top-right, dark bg
- No hero image — let typography carry the weight

#### Featured work (id="projects")
- Section header: "Selected work" (text-3xl, font-semibold)
- 3 project cards, large — not a grid, more like stacked rows with image left and text right
- Each card: project name, 1-sentence description, tech stack tags, "View case study" link

#### About
- Section header: "About"
- 2-column: paragraph on left (150–200 words), skills/stack on right
- Skills: grouped by category (Languages, Frameworks, Tools) with simple word list or icon grid

#### Contact CTA
- Simple centered row: "Let's build something" + "Get in touch" button
- Background: `bg-secondary` to create subtle separation from page

---

### 2. Projects (`/projects`)

**Purpose:** Browse the full project portfolio with optional filtering.

**Sections:**
- Page header: "Work" (text-4xl) + description line
- Filter tabs: All / Frontend / Backend / Open Source
- Project grid: `auto-fill minmax(340px, 1fr)`, `gap-6`
  - Each card: cover image (aspect-ratio 16/9), title, description, tech tags, links
- Empty state (when filtered to zero): "No projects in this category" + "Clear filter"

**States:**
- Empty filter: EmptyState with filter clear action

---

### 3. Project detail (`/projects/[slug]`)

**Purpose:** Tell the story of the work — decisions made, problems solved, outcome.

**Layout:** Single column, `max-w-3xl`, centered

**Sections:**
- Header: title (text-4xl), date, type tags, live/GitHub links
- Hero image or screenshot (full width of content column, rounded-lg)
- Body content (MDX) — prose styles applied
- Tech stack section
- "← Back to work" / "Next project →" navigation

**States:**
- 404: NotFound component if slug doesn't exist

---

### 4. Contact (`/contact`)

**Purpose:** Convert interest to message.

**Layout:** Single column, `max-w-lg`, centered

**Sections:**
- Header: "Get in touch" + brief description (2 sentences)
- Contact form: Name (required), Email (required), Message (required, textarea), Send button
- Alternative contact: Email + GitHub + LinkedIn icons

**States:**
- Form: loading (sending), success ("Message sent. I'll get back to you within 48 hours."), error ("Something went wrong. Please try again or email me directly at [email].")
- Validation: required fields marked, inline errors on blur/submit

---

## Navigation

### Desktop (≥ 768px)
```
[Name/Logo]                [Work] [Contact]  [Light/Dark toggle]
```
- Sticky, top-0, `bg-primary/80 backdrop-blur-md`, border-bottom
- Logo: first name only in font-semibold
- Height: 64px

### Mobile (< 768px)
```
[Name/Logo]                [☾/☀] [≡]
```
- Hamburger opens full-screen overlay with centered links
- Overlay closes on link click or ESC

---

## Animation specification

Keep animation minimal and purposeful:

- **Page load:** No entrance animation on hero — instant render
- **Section scroll-into-view:** `opacity: 0 → 1`, `y: 16px → 0`, duration 400ms, ease-out, staggered `delay: index × 60ms`
- **Project card hover:** `y: -3px`, `shadow-lg → shadow-xl`, 150ms ease-out
- **Nav links hover:** `color: text-secondary → text-primary`, 100ms
- **CTA button hover:** `scale: 1 → 1.01` OR background color change, 120ms
- **Theme toggle:** `rotate(360deg)` icon spin, 300ms, with color transition

All wrapped in `useReducedMotion()` check — no transforms or opacity if reduced motion is set.

---

## Responsive behavior

| Screen | Changes |
|---|---|
| Mobile (< 640px) | Hero: text-3xl heading; About: single column; Featured projects: stacked cards (no image); Project grid: 1 col |
| Tablet (640–1024px) | Featured projects: small image + text; Project grid: 2 col |
| Desktop (1024px+) | Full layout |

---

## Component list

| Component | Source | Notes |
|---|---|---|
| Button | shadcn/ui | default + ghost variants |
| Badge | shadcn/ui | tech tags |
| Input | shadcn/ui | contact form |
| Textarea | shadcn/ui | contact form |
| Separator | shadcn/ui | section dividers |
| Nav | Custom | sticky, responsive, theme toggle |
| HeroSection | Custom | name, role, CTAs, gradient bg |
| FeaturedProjectCard | Custom | large horizontal card |
| ProjectCard | Custom | grid card |
| FilterTabs | Custom (wraps shadcn Tabs) | project filter |
| ContactForm | Custom (wraps shadcn fields) | form with states |
| ThemeToggle | Custom | sun/moon icon button |
| EmptyState | Custom | filter no-results |
| MDXContent | Custom | project detail body |
| TechBadge | Custom (extends Badge) | tech stack display |

---

## Accessibility requirements

- Skip nav link present
- Navigation keyboard-accessible (ESC closes mobile menu)
- ContactForm: all inputs labeled, errors associated with `aria-describedby`
- Theme toggle: `aria-label="Switch to light mode"` / `"Switch to dark mode"`
- Project card links: clear accessible name
- Images in project content: alt text required
- Focus visible on all interactive elements (ring color: `--accent`)
- `prefers-reduced-motion` disables all transform animations

---

## What this spec enables

Given this spec, an AI agent can:
1. Implement the full site without ambiguity
2. Make consistent visual decisions (tokens are defined)
3. Build correct responsive behavior (breakpoints are specified per section)
4. Implement all states (loading/success/error on contact form)
5. Apply correct animation (specification is precise)
6. Meet accessibility requirements (requirements are explicit)
