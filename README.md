# UI/UX Agent Reference Repository

A working knowledge base for AI coding agents implementing user interfaces — built for Claude Code, Codex, and similar agents.

**Core problem this solves:** AI agents can write functional UI but consistently miss the disciplined craft that makes UI actually good — spacing rhythm, state coverage, accessibility, responsive behavior, visual hierarchy. This repository gives agents structured taste, concrete constraints, and reusable workflow patterns.

---

## Repository structure

| Directory | Contents |
|---|---|
| [`docs/`](docs/) | Core principles, heuristics, implementation rules — the knowledge base |
| [`prompts/`](prompts/) | Reusable prompt templates for Claude Code / Codex |
| [`skills/`](skills/) | Full skill spec and modular sub-skills for UI/UX engineer agents |
| [`references/`](references/) | Curated design systems, tools, and inspiration sources |
| [`examples/`](examples/) | Worked examples: brief → spec → implementation |
| [`templates/`](templates/) | Fill-in-the-blank: design briefs, screen specs, component specs, review forms |
| [`research/`](research/) | Source material, notes, and extended research |

---

## Quick-start paths

**Starting a new UI project:**
1. Fill out [`templates/design-brief.md`](templates/design-brief.md)
2. Run [`prompts/ui-brief-interpreter.md`](prompts/ui-brief-interpreter.md) to produce a structured spec
3. Use [`prompts/full-implementation.md`](prompts/full-implementation.md) with the spec to build

**Improving existing agent-generated UI:**
1. Run [`docs/critique-checklist.md`](docs/critique-checklist.md) against the current state
2. Use [`prompts/visual-polish-pass.md`](prompts/visual-polish-pass.md) for targeted improvement

**Checking accessibility:**
→ [`prompts/accessibility-review.md`](prompts/accessibility-review.md)

**Checking responsive behavior:**
→ [`prompts/responsive-check.md`](prompts/responsive-check.md)

**Building a custom UI/UX agent skill:**
1. Start from [`skills/ui-ux-engineer.md`](skills/ui-ux-engineer.md) — the complete skill spec
2. Adapt modules from [`skills/modules/`](skills/modules/)

**Understanding a specific design concern:**
→ Go directly to the relevant doc in [`docs/`](docs/)

---

## Design system selector

| Scenario | Recommended stack |
|---|---|
| Modern SaaS / web app | shadcn/ui + Radix Primitives + Tailwind CSS |
| Data-dense / enterprise | Mantine or MUI v5+ |
| Maximum visual control | Radix Primitives + custom design tokens |
| Fast prototype | Chakra UI or HeroUI |
| Accessibility-critical | React Spectrum (Adobe) |
| Portfolio / landing page | shadcn/ui or custom Tailwind |
| Developer tool | Geist + shadcn/ui |

---

## Core principles (summary)

Full detail in [`docs/principles.md`](docs/principles.md).

1. **Clarity first** — primary action must always be immediately obvious
2. **Visual hierarchy** — size, weight, contrast, and space control reading order
3. **Consistency** — reuse tokens and components; never ad-hoc values
4. **Accessibility by default** — WCAG 2.1 AA minimum; not retrofittable
5. **State completeness** — loading, empty, error, success, disabled are not optional
6. **Responsive design is a design problem** — plan breakpoint behavior, don't retrofit
7. **Polish is systematic** — alignment, spacing rhythm, type discipline, restrained motion
8. **Progressive disclosure** — surface complexity only when needed
9. **Recognizable patterns** — default to standard patterns; novelty has a cost
10. **Build to verify** — test in browser, test with keyboard, test at breakpoints

---

## Documents index

### Core docs
| File | Topic |
|---|---|
| [`docs/principles.md`](docs/principles.md) | 10 core principles with failure modes and rules |
| [`docs/visual-hierarchy.md`](docs/visual-hierarchy.md) | Reading patterns, hierarchy tools, failure modes |
| [`docs/typography.md`](docs/typography.md) | Type scale, line height, measure, font pairing |
| [`docs/color-and-material.md`](docs/color-and-material.md) | Color tokens, contrast, dark mode, gradients, shadows |
| [`docs/spacing-and-layout.md`](docs/spacing-and-layout.md) | 8pt grid, density, containers, alignment |
| [`docs/animation-and-motion.md`](docs/animation-and-motion.md) | When to animate, duration, easing, reduced motion |
| [`docs/accessibility.md`](docs/accessibility.md) | WCAG 2.1 AA, keyboard, ARIA, focus, touch targets |
| [`docs/responsive-design.md`](docs/responsive-design.md) | Breakpoints, navigation, content priority, fluid layouts |
| [`docs/component-thinking.md`](docs/component-thinking.md) | Atomic design, API design, variants, composition |
| [`docs/interaction-states.md`](docs/interaction-states.md) | All interaction states with implementation rules |
| [`docs/critique-checklist.md`](docs/critique-checklist.md) | Visual, a11y, responsive, state, and code review |

### Skills
| File | Purpose |
|---|---|
| [`skills/ui-ux-engineer.md`](skills/ui-ux-engineer.md) | Complete skill spec — system prompt, workflow, contracts |
| [`skills/modules/brief-interpreter.md`](skills/modules/brief-interpreter.md) | Extract UX requirements from a brief |
| [`skills/modules/screen-architect.md`](skills/modules/screen-architect.md) | Plan screen and component structure |
| [`skills/modules/token-planner.md`](skills/modules/token-planner.md) | Define design tokens before building |
| [`skills/modules/component-mapper.md`](skills/modules/component-mapper.md) | Map requirements to components |
| [`skills/modules/accessibility-enforcer.md`](skills/modules/accessibility-enforcer.md) | A11y enforcement rules |
| [`skills/modules/responsive-checker.md`](skills/modules/responsive-checker.md) | Responsive layout rules |
| [`skills/modules/visual-polish.md`](skills/modules/visual-polish.md) | Final polish pass rules |
| [`skills/modules/qa-verifier.md`](skills/modules/qa-verifier.md) | Build and verification rules |

### Prompts
| File | Use |
|---|---|
| [`prompts/full-implementation.md`](prompts/full-implementation.md) | Complete UI implementation from spec |
| [`prompts/ui-brief-interpreter.md`](prompts/ui-brief-interpreter.md) | Convert brief to structured spec |
| [`prompts/screen-architect.md`](prompts/screen-architect.md) | Plan screen architecture |
| [`prompts/component-planner.md`](prompts/component-planner.md) | Plan component structure |
| [`prompts/visual-polish-pass.md`](prompts/visual-polish-pass.md) | Polish existing UI |
| [`prompts/accessibility-review.md`](prompts/accessibility-review.md) | Review and fix accessibility |
| [`prompts/responsive-check.md`](prompts/responsive-check.md) | Review and fix responsive behavior |

---

## Quality standard

Every file in this repo is written to be **usable without additional context**. A prompt or checklist handed directly to an agent should be self-contained and produce consistent results.

Files are intentionally kept focused — one topic per file — rather than consolidated into a single large reference that's hard to navigate or partially load into context.
