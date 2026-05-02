# Design Systems — Reference

Curated component libraries and design systems for AI-assisted UI implementation. Organized by use case.

---

## Tier 1: Primary recommendations

### shadcn/ui
**GitHub:** https://github.com/shadcn-ui/ui  
**Stars:** 110k+  
**License:** MIT

The best starting point for most modern React/Next.js projects. Components are copy-owned (not a dependency), built on Radix UI primitives, styled with Tailwind CSS. Excellent accessibility, clean aesthetics, highly customizable via CSS variables.

**Use when:** Modern SaaS, portfolio sites, developer tools, most web apps.  
**Stack:** React + Tailwind CSS + CSS variables  
**Why it matters for agents:** Agent-friendly — components are in the project, not a black-box dependency. Easy to modify without fighting the library.

---

### Radix UI Primitives
**GitHub:** https://github.com/radix-ui/primitives  
**Stars:** 18k+  
**License:** MIT

Unstyled accessible interaction primitives. This is what shadcn/ui is built on. Use directly when you want maximum visual control while keeping correct keyboard behavior and ARIA.

**Use when:** Building a custom design system; need accessibility guarantees without pre-made styles.  
**Stack:** React  
**Why it matters:** The accessibility implementation in Radix (focus trapping, ARIA, keyboard navigation) is production-grade. Building these yourself is error-prone and slow.

---

### Mantine
**GitHub:** https://github.com/mantinedev/mantine  
**Stars:** 31k+  
**License:** MIT

Full-featured component library with exceptional breadth. Includes forms, charts (via external), data grids, notifications, date pickers, and more. Opinionated but easy to theme.

**Use when:** Data-heavy product UIs, admin dashboards, applications needing many complex components.  
**Stack:** React (no Tailwind dependency)  
**Why it matters for agents:** Very complete — agents are less likely to need to build custom components. Strong form utilities.

---

### Tailwind CSS
**GitHub:** https://github.com/tailwindlabs/tailwindcss  
**Stars:** 94k+  
**License:** MIT

Utility-first CSS framework. Not a component library — a styling foundation. Used by shadcn/ui, HeroUI, and most modern React stacks.

**Use when:** Virtually all modern React/Next.js projects.  
**Why it matters for agents:** Agent-friendly — Tailwind classes are visible in the JSX, making the styling intent readable and editable. Excellent documentation.

---

## Tier 2: Specialized use cases

### MUI (Material UI)
**GitHub:** https://github.com/mui/material-ui  
**Stars:** 93k+  
**License:** MIT

Mature, comprehensive component library following Material Design. Excellent TypeScript support. High component coverage including data grids (MUI X).

**Use when:** Enterprise applications, teams familiar with Material Design, projects needing a data grid.  
**Why it matters:** Battle-tested at scale. Strong default accessibility. MUI X includes a production-grade data grid.

---

### Headless UI
**GitHub:** https://github.com/tailwindlabs/headlessui  
**Stars:** 28k+  
**License:** MIT

Accessible, unstyled UI components from the Tailwind Labs team. Pairs naturally with Tailwind CSS.

**Use when:** Need accessible primitives (Dialog, Listbox, Combobox, Transition) with Tailwind styling.  
**Why it matters:** Produced by the same team as Tailwind — first-class integration.

---

### React Spectrum (Adobe)
**GitHub:** https://github.com/adobe/react-spectrum  
**Stars:** 15k+  
**License:** Apache-2.0

Adobe's design system and collection of React Hooks for adaptive, accessible UI. Extremely thorough accessibility implementation.

**Use when:** Accessibility is the paramount concern; enterprise-grade needs.  
**Why it matters:** The accessibility implementation in React Spectrum is among the most thorough in the ecosystem. Reference for how accessibility should be done.

---

### HeroUI (formerly NextUI)
**GitHub:** https://github.com/heroui-inc/heroui  
**Stars:** 29k+  
**License:** Apache-2.0

Modern component library with polished defaults. Tailwind-based. Good for fast, attractive prototypes.

**Use when:** Consumer-facing apps, fast prototypes where visual quality matters from the start.

---

### Chakra UI
**GitHub:** https://github.com/chakra-ui/chakra-ui  
**Stars:** 40k+  
**License:** MIT

Component library with strong composability model and good defaults. v3 is a significant rewrite.

**Use when:** Teams that prefer Chakra's ergonomics; quick consumer app builds.

---

### Ant Design
**GitHub:** https://github.com/ant-design/ant-design  
**Stars:** 97k+  
**License:** MIT

Enterprise-grade design language and components. Strong for data-dense B2B and admin interfaces.

**Use when:** Enterprise Chinese market context; complex data interfaces; admin panels.  
**Note:** Can be heavy for consumer-facing products.

---

### IBM Carbon
**GitHub:** https://github.com/carbon-design-system/carbon  
**Stars:** 9k+  
**License:** Apache-2.0

IBM's design system. Strong structural thinking for serious, complex interfaces.

**Use when:** Large-scale enterprise, data-intensive tools, products in IBM ecosystem.  
**Why it matters:** Carbon's documentation of interaction patterns and component behavior is excellent reference material.

---

### GitHub Primer React
**GitHub:** https://github.com/primer/react  
**Stars:** 3.8k+  
**License:** MIT

GitHub's design system implementation. Good reference for high-density, clean product UI.

**Use when:** Developer-tool-adjacent products; clean high-density interfaces.  
**Why it matters:** GitHub's UI is widely regarded as clean, functional, and well-thought-out. The system behind it is worth studying.

---

## Motion and animation libraries

### Framer Motion (now Motion)
**GitHub:** https://github.com/motiondivision/motion  
**Stars:** 31k+  
**License:** MIT

The standard animation library for React. Handles layout animations, gestures, transitions, scroll effects.

**Use when:** Any React project needing animation beyond simple CSS transitions.  
**Why it matters for agents:** Provides `useReducedMotion()` hook — easy `prefers-reduced-motion` implementation.

---

### Magic UI
**GitHub:** https://github.com/magicuidesign/magicui  
**Stars:** 20k+  
**License:** MIT

Polished animated components and visual effects built on top of Framer Motion. Copy-own like shadcn/ui.

**Use when:** Marketing sites, portfolio sites, landing pages where animation adds value.  
**Note:** Use sparingly in product UI — these effects are for selective emphasis, not wholesale application.

---

## Icon libraries

### Lucide React
**npm:** `lucide-react`  
Default icon library for shadcn/ui. Clean, consistent, comprehensive.

### Heroicons
**GitHub:** tailwindlabs/heroicons  
Official icon set from the Tailwind team. Two styles: outline and solid.

### Phosphor Icons
**npm:** `@phosphor-icons/react`  
Very comprehensive, multiple weights (Thin, Light, Regular, Bold, Fill, Duotone).

**Rule:** Pick one icon library per project. Never mix icon libraries in the same interface.
