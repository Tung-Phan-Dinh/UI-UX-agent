# Design Brief Template

Fill out this template before starting any UI project. It is the input to `prompts/ui-brief-interpreter.md` and `prompts/full-implementation.md`.

A complete brief produces significantly better AI-generated UI. An incomplete brief produces work that requires extensive revision.

---

## Project

**Project name:**

**Date:**

**Product type:**
(SaaS, portfolio, e-commerce, marketing site, developer tool, internal tool, dashboard, mobile app, other)

---

## Product goal

**What is this product for?**
(One paragraph — what does it do and why does it exist)

**Who are the target users?**
- Primary user: (role, context, sophistication level)
- Secondary user (if any):

**What is the most important thing a user should be able to do?**
(The single primary user action — if there are multiple, rank them)

---

## Required screens / views

List each screen with a brief one-line description:

1.
2.
3.
4.
5.

---

## Primary actions per screen

For each screen above, what is the most important thing a user does there?

1. [Screen name]: 
2. [Screen name]:
3. [Screen name]:

---

## Technical requirements

**Framework:**
(Next.js / React / Vue / Svelte / other)

**Styling:**
(Tailwind CSS / CSS Modules / Styled Components / other)

**Component library:**
(shadcn/ui / Mantine / MUI / Chakra / HeroUI / custom / none)

**TypeScript:**
(Yes / No)

**Existing design system:**
(Yes — [describe] / No)

---

## Visual direction

**Brand adjectives (3–5 words):**
(e.g., "clean, minimal, slightly dark, technical, modern")

**Visual references:**
(List any reference sites, Dribbble links, or describe existing products that have similar aesthetic)

**Dark mode:**
(Required / Optional toggle / Light only / Dark only)

**Color direction:**
(Any existing brand colors? Accent color preference?)

**Density:**
(Spacious/comfortable, Standard product UI, Dense/compact data)

---

## Content and data

**What data does the UI display?**
(List data types — user profiles, project lists, time series charts, etc.)

**Data source:**
(Mock/static, API endpoints, database)

**Is there user authentication?**
(Yes / No / Out of scope for this build)

---

## Responsive requirements

**Mobile support:**
(Required / Tablet only / Desktop only)

**Mobile-first?**
(Yes — mobile is the primary device / No — desktop primary)

**Any specific mobile behavior notes:**

---

## Accessibility requirements

**Minimum standard:**
(WCAG 2.1 AA — default and recommended / WCAG 2.1 AAA / Not specified)

**Any specific a11y concerns:**
(e.g., "users may use screen readers", "keyboard-only users expected")

---

## Animation and motion

**Motion direction:**
(Minimal/functional only / Standard product interactions / Rich/expressive)

**Prefers-reduced-motion:**
(Must be respected — default / Not required)

---

## Out of scope

**What is explicitly NOT included in this build:**
(Be specific — this prevents scope creep)

---

## Additional context

(Any other information that would help the AI agent produce better UI — product history, user research, constraints, existing patterns to follow or avoid)

---

## Appendix: Wireframes or sketches

(Attach or describe any existing wireframes, mockups, or layout sketches below)
