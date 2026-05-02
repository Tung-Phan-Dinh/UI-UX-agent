# Module: Screen Architect

Plan the complete screen architecture, component structure, and navigation system before writing any implementation code.

---

## Purpose

Coding before architecture produces inconsistent layouts, missed states, and components that don't compose well. This module produces a structured plan that drives implementation.

---

## Input

Output from `brief-interpreter.md` or equivalent structured requirements.

---

## Output format

```markdown
## Navigation structure
[Describe: top nav / sidebar nav / bottom nav / none — and how it changes at breakpoints]

## Screen inventory
For each screen:
  - Name:
  - Route/path:
  - Layout: [which layout template it uses]
  - Primary section breakdown: [list of sections]
  - Key components needed:
  - Data dependencies:
  - States: [loading, empty, error — which apply]

## Component inventory
For each component:
  - Name:
  - Source: [existing in design system / custom build]
  - Props:
  - States:
  - Used by: [which screens]

## Layout templates
[Define reusable page-level layouts]

## Responsive behavior summary
[Per-screen: what changes at mobile/tablet/desktop]

## Build order
[Recommended implementation sequence]
```

---

## Architecture rules

### Define layouts before components
Every screen belongs to one of a small set of layout templates. Build the templates first.

Common layout templates:
```
1. Full-width centered (landing pages, portfolios)
   - Max-width container, centered
   - Sections stack vertically

2. Sidebar + content (dashboards, settings, docs)
   - Fixed/sticky sidebar
   - Scrollable main content

3. Split panel (detail views, editor + preview)
   - Two panels, proportional or fixed
   - May stack on mobile

4. Single column (forms, onboarding, focus tasks)
   - Narrow centered column
   - Linear vertical flow

5. Grid (product listings, project galleries, card feeds)
   - Responsive CSS grid
   - Card-based items
```

### Component source decision
For each component, answer:

| Question | Answer |
|---|---|
| Does the design system have it? | Use it — do not rebuild |
| Can I extend it with props/variants? | Extend it — do not fork |
| Does it need significant custom behavior? | Build custom — justify why |
| Is it a purely cosmetic difference? | Fix the token, not the component |

### State planning per screen
Every screen with data dependencies needs:
- A skeleton or spinner for loading
- An empty state for no-data condition
- An error state for fetch failures

Define which screens need which states before building.

### Navigation rules
- Desktop: persistent (always visible sidebar or top nav)
- Tablet: collapsible sidebar or compact top nav
- Mobile: hamburger drawer, bottom nav, or full-screen overlay nav

Navigation items that exist on desktop must be reachable on mobile.

---

## Example (portfolio site)

```markdown
## Navigation structure
- Desktop: Full-width top nav, sticky on scroll
  - Links: Home, Projects, Contact
  - Logo left, links right
- Mobile: Logo left, hamburger right
  - Opens full-screen drawer with centered nav links

## Screen inventory

### Screen: Home (/)
- Layout: Full-width centered
- Sections:
  1. Hero — name, role, one-line description, two CTAs (View work / Contact)
  2. Featured projects — 3 project cards
  3. Skills overview — tech icons or word cloud
  4. Contact CTA — one-liner + contact button
- Key components: HeroSection, ProjectCard, SkillsGrid, ContactCTA
- Data: Static (name, role, featured project IDs)
- States: None (static content)

### Screen: Projects (/projects)
- Layout: Full-width centered with grid
- Sections:
  1. Page header — title + filter tabs (All / Frontend / Backend / etc.)
  2. Project grid — responsive card grid
- Key components: FilterTabs, ProjectCard, ProjectGrid
- Data: Static project list
- States: Empty (filtered to zero)

### Screen: Project detail (/projects/[slug])
- Layout: Single column centered (max-w-3xl)
- Sections:
  1. Header — title, date, tags, live/repo links
  2. Hero image / screenshot
  3. Description body (MDX)
  4. Tech stack
  5. Next project navigation
- Key components: ProjectHeader, ImageGallery, MDXContent, TechBadge, ProjectNav
- Data: Static MDX per project
- States: 404 if slug not found

### Screen: Contact (/contact)
- Layout: Single column centered (max-w-lg)
- Sections:
  1. Page header
  2. Contact form (name, email, message, submit)
  3. Alternative contact (email + social links)
- Key components: ContactForm, SocialLinks
- Data: Form submission → API route
- States: Loading (submit), Success, Error

## Component inventory

| Component | Source | States |
|---|---|---|
| Button | shadcn/ui | default, hover, focus, disabled, loading |
| Input | shadcn/ui | default, focus, error, disabled |
| Textarea | shadcn/ui | default, focus, error |
| ProjectCard | Custom | default, hover |
| FilterTabs | shadcn/ui Tabs | default, active |
| ContactForm | Custom (wraps shadcn fields) | loading, success, error |
| Nav | Custom | default, mobile-open |
| HeroSection | Custom | — |

## Layout templates
1. PageLayout — sticky nav + max-w-7xl container + footer
2. ContentLayout — max-w-3xl centered column (project detail, contact)

## Responsive behavior summary
- Mobile (< 640px): Single column, hamburger nav, stacked sections
- Tablet (640–1024px): 2-column project grid, compact nav
- Desktop (1024px+): 3-column project grid, full nav visible

## Build order
1. Design tokens + global styles
2. Nav component (desktop + mobile)
3. PageLayout + ContentLayout templates
4. Button, Input, Textarea (from shadcn — just configure)
5. HeroSection
6. ProjectCard
7. ProjectGrid + FilterTabs
8. ContactForm with states
9. Project detail content and MDX rendering
10. 404 page
11. Responsive pass
12. Polish pass
```
