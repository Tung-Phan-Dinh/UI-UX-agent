# Design Review Template

Use this template to conduct a structured review of AI-generated or human-designed UI. Fill one out per review session.

---

## Review metadata

**Product / feature reviewed:**

**Date:**

**Reviewer:**

**Review type:** [ ] Pre-ship  [ ] Mid-build  [ ] Polish pass  [ ] Accessibility audit

**Screens reviewed:**

---

## Rating scale

- **PASS** — Meets standard
- **MINOR** — Small issue, easy fix, low user impact
- **MAJOR** — Significant issue, required fix before ship
- **BLOCKER** — Must fix before any further work proceeds

---

## Section 1: Visual Hierarchy

| Item | Rating | Notes |
|---|---|---|
| Primary action immediately obvious | | |
| Clear visual hierarchy (3-second test) | | |
| Heading sizes meaningfully differentiated | | |
| Bold used sparingly, not decoratively | | |
| Whitespace groups related content | | |
| Section headers have more space above | | |

**Findings:**

**Required fixes:**

---

## Section 2: Typography

| Item | Rating | Notes |
|---|---|---|
| All font sizes from defined scale | | |
| Body text ≥ 16px on all screen sizes | | |
| Body line-height ≥ 1.5 | | |
| Heading line-height appropriate (1.1–1.25) | | |
| Large headings have negative tracking | | |
| All-caps labels have wide tracking | | |
| Prose has max-width applied | | |
| Max 2 typefaces in use | | |

**Findings:**

**Required fixes:**

---

## Section 3: Color

| Item | Rating | Notes |
|---|---|---|
| All colors from token system | | |
| Body text ≥ 4.5:1 contrast | | |
| Large text ≥ 3:1 contrast | | |
| UI components (borders, icons) ≥ 3:1 | | |
| Single accent color for interactive elements | | |
| Status colors are semantic | | |
| Color not sole status indicator | | |
| Dark mode checked (if applicable) | | |

**Findings:**

**Required fixes:**

---

## Section 4: Spacing and Layout

| Item | Rating | Notes |
|---|---|---|
| All spacing from 8pt grid scale | | |
| No magic numbers | | |
| Page container has max-width | | |
| Card grids use auto-fill minmax | | |
| Component density consistent | | |
| Related elements closer than unrelated | | |
| Form labels grouped with inputs | | |
| No misaligned elements | | |

**Findings:**

**Required fixes:**

---

## Section 5: Interaction States

| Item | Rating | Notes |
|---|---|---|
| All buttons: hover, focus, active, disabled | | |
| All inputs: hover, focus, error, disabled | | |
| Async buttons show loading + disabled | | |
| Data containers have loading skeleton | | |
| All data containers have empty state | | |
| Error states with guidance | | |
| Form success communicated | | |

**Findings:**

**Required fixes:**

---

## Section 6: Accessibility

| Item | Rating | Notes |
|---|---|---|
| Focus rings always visible | | |
| All inputs have associated labels | | |
| Error messages associated with inputs | | |
| Icon-only buttons have aria-label | | |
| All images have alt text | | |
| Modal/dialog traps focus | | |
| Skip navigation present | | |
| prefers-reduced-motion respected | | |
| Touch targets ≥ 44×44px | | |
| Tab order logical | | |

**Findings:**

**Required fixes:**

---

## Section 7: Responsive Design

| Item | Rating | Notes |
|---|---|---|
| No horizontal overflow at 375px | | |
| Navigation accessible on mobile | | |
| Body text ≥ 16px on mobile | | |
| Touch targets on mobile | | |
| Tables have mobile solution | | |
| Sidebar handles mobile | | |
| Primary CTA visible on mobile | | |

**Findings:**

**Required fixes:**

---

## Section 8: Content Quality

| Item | Rating | Notes |
|---|---|---|
| CTAs are verb-first and specific | | |
| Error messages actionable | | |
| Empty states guide users | | |
| Confirmation dialogs describe consequence | | |
| No placeholder copy | | |

**Findings:**

**Required fixes:**

---

## Priority list

### Blockers (must fix before ship)
1.
2.

### Major issues (fix before ship)
1.
2.

### Minor issues (fix before or after ship)
1.
2.

### Good — worth noting
1.
2.

---

## Overall assessment

[ ] Ready to ship

[ ] Ship after fixing blockers/majors

[ ] Needs significant rework

[ ] Needs design direction before continuing

**Summary:**

---

## Next steps

| Action | Owner | Timeline |
|---|---|---|
| | | |
| | | |
