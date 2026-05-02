# Module: Brief Interpreter

Parse a design or product brief into a structured set of UX requirements that can drive implementation decisions.

---

## Purpose

Raw briefs are often ambiguous, incomplete, or use product language rather than UX language. This module converts them into precise, implementation-ready specifications.

---

## Input

Any of:
- Free-text product description
- Filled-out `templates/design-brief.md`
- Stakeholder notes or Notion/Confluence document
- Existing wireframe with description

---

## Output format

```markdown
## Product type
[SaaS / portfolio / e-commerce / developer tool / dashboard / marketing / other]

## Core user goal
[One sentence: what the primary user is trying to accomplish]

## Secondary goals
[Bullet list of secondary user needs]

## Target users
- Primary: [description]
- Secondary: [description if applicable]

## Product constraints
- Tech stack: [framework, CSS, component library]
- Brand direction: [adjectives, reference links]
- Existing design system: [yes/no — specify if yes]
- Timeline pressure: [high/medium/low]

## Screens required
1. [Screen name]: [one-line purpose]
2. ...

## Primary actions per screen
- [Screen 1]: [action 1], [action 2]
- [Screen 2]: ...

## Data requirements
- [Screen]: needs [data type] — source: [API / static / mock]

## Inferred UX priorities
1. [Priority 1 — e.g., "Trust signal — portfolio needs to communicate quality"]
2. [Priority 2 — e.g., "Speed — users decide in <10s whether to explore further"]
3. ...

## Assumptions made
- [List any gaps filled with assumptions]

## Open questions (only if critical)
- [Only list if the answer would materially change the implementation plan]
```

---

## Interpretation rules

### Extract, don't guess on critical decisions
If the brief says "show the user's work" and doesn't specify format (list, grid, carousel), infer the most common pattern for the product type. Only ask if the decision is genuinely high-stakes and wrong either way.

### Translate product language to UX language
- "Users should feel confident" → hierarchy, polish, consistent component treatment
- "Modern and clean" → minimal decoration, restrained palette, generous whitespace
- "Professional" → consistent typography, system components, no gratuitous animation
- "Engaging" → clear calls to action, interactive states, progression feedback

### Identify the success metric for UI
What makes this UI "done" from the user's perspective?
- Portfolio: hiring manager clicks "Contact" or bookmarks the site
- SaaS: user successfully completes the primary workflow on first visit
- E-commerce: user reaches checkout
- Dashboard: user can answer their question from the data visible on-screen

### Flag conflicts
If the brief contains conflicting requirements (e.g., "minimal" + "show lots of information"), flag the conflict and propose a resolution before implementing.

---

## Example

**Input brief:**
> "Build me a portfolio website. I'm a senior engineer. I want it to look modern and not like every other cookie-cutter portfolio. Dark mode by default. Show my projects and make it easy to contact me."

**Output:**
```markdown
## Product type
Portfolio / personal site

## Core user goal
Evaluate the engineer's skills and work quality quickly, then decide whether to reach out.

## Secondary goals
- Browse specific projects in detail
- Get a sense of personality and communication style

## Target users
- Primary: Engineering managers and senior engineers evaluating for hire or collaboration
- Secondary: Potential clients or collaborators from non-engineering background

## Product constraints
- Tech stack: Not specified — recommend Next.js + Tailwind + shadcn/ui
- Brand direction: Modern, differentiated, dark mode default, restrained
- Existing design system: None
- Timeline pressure: Not specified

## Screens required
1. Home: Hero + summary + featured work + CTA
2. Projects: Project grid with detail view or separate page
3. Contact: Simple contact form or link to email

## Primary actions per screen
- Home: View projects, Contact
- Projects: Open project detail
- Contact: Submit contact form

## Data requirements
- Projects: Static data or MDX — title, description, tech stack, links, screenshots

## Inferred UX priorities
1. Differentiation — must not look like a template portfolio; needs a distinct visual identity
2. Trust signal — visual quality of the portfolio IS the portfolio
3. Speed — engineering managers spend <30s before deciding to engage or leave
4. Contact friction — contact path must be one click from anywhere on the site

## Assumptions made
- No blog required (not mentioned)
- English only
- No CMS needed — static data is fine
- Dark mode is the primary mode, not a toggle option

## Open questions
- None critical — will implement with these assumptions
```
