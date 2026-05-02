# Critique Checklist

Use this checklist to review AI-generated UI, design work, or existing interfaces. Each section can be run independently. The goal is systematic coverage — not opinion.

---

## How to use this

Run each section in sequence after a build or design review. Mark each item:
- `✓` Pass
- `✗` Fail — note what is wrong
- `—` Not applicable to this context

---

## Section 1: Visual Hierarchy

- [ ] The primary action on each screen is immediately obvious without hunting
- [ ] There is a clear hierarchy: users can identify the most important element within 3 seconds
- [ ] Size contrast between heading levels is meaningful (≥ 1.4× ratio)
- [ ] Bold text is used sparingly — not applied to most of the content
- [ ] Section headers have more space above them than below
- [ ] No three adjacent elements are at the same visual weight
- [ ] Whitespace is used to group related content and separate unrelated content
- [ ] Primary CTAs use solid/filled button style, not ghost or text
- [ ] Low-contrast elements are genuinely secondary, not accidentally muted

**Common failures to look for:**
- Multiple equal-weight CTAs on the same screen
- Headings only 2–4px larger than body text
- Everything bolded "for emphasis"

---

## Section 2: Typography

- [ ] All font sizes are from the defined type scale (no ad-hoc values)
- [ ] Body text is 16px minimum on all screen sizes
- [ ] Body text line height is 1.5–1.6
- [ ] Heading line height is tighter (1.1–1.25)
- [ ] Large headings (24px+) use negative letter spacing
- [ ] All-caps labels use positive letter spacing
- [ ] Body text container has `max-width` applied (≤ 65–75ch)
- [ ] No more than 2 typefaces in use
- [ ] No text wrapping in single-line components (badge, tag, nav item) where wrapping would break layout
- [ ] Long-form content uses comfortable line height (1.6–1.75)

**Common failures:**
- Body text at 14px
- Default browser line height on paragraph text (1.2)
- Long lines with no max-width — text spans full page width

---

## Section 3: Color

- [ ] All colors come from the token system — no raw hex values in components
- [ ] Body text on backgrounds passes 4.5:1 contrast ratio
- [ ] Large text on backgrounds passes 3:1 contrast ratio
- [ ] Interactive element borders/icons pass 3:1 contrast
- [ ] Status colors are semantic: red = destructive, green = success, amber = warning
- [ ] Color is not the only indicator of status (always paired with icon or label)
- [ ] Only one accent color used for primary interactive elements
- [ ] Dark mode surfaces use near-black (not pure `#000`) and near-white text (not pure `#fff`)
- [ ] Shadow scale is consistent — no per-component custom shadows
- [ ] No decorative gradients in product UI components

**Common failures:**
- Multiple accent colors (blue buttons, green links, teal badges)
- 3:1 contrast failure on secondary text
- Pure black backgrounds in dark mode

---

## Section 4: Spacing and Layout

- [ ] All spacing values are from the 8pt grid scale
- [ ] No magic numbers (e.g., `margin: 13px`, `padding: 22px`)
- [ ] Page container has `max-width` + `margin: auto` + horizontal padding
- [ ] Card grids use `auto-fill minmax()`, not fixed column counts
- [ ] Component density is consistent throughout (not mixed compact/spacious)
- [ ] Related elements are visually closer than unrelated elements
- [ ] Form labels are grouped with their inputs
- [ ] Section headers have more vertical space above than below
- [ ] Action buttons are visually separated from the content they act on
- [ ] No two elements are "almost aligned" — they either align or they don't

**Common failures:**
- Mixed spacing values: `12px`, `14px`, `18px`, `22px` in the same component
- Card grid with fixed 3-column layout that breaks at intermediate widths
- Labels floating equidistant from input above and unrelated content below

---

## Section 5: Interaction States

- [ ] All buttons have hover, focus, active, and disabled states
- [ ] All inputs have hover, focus, error, disabled states
- [ ] Async buttons show loading state and are disabled during pending requests
- [ ] Every data list/table has a loading skeleton
- [ ] Every data list/table has an empty state with guidance
- [ ] Every async operation has an error state with clear messaging
- [ ] Form success is communicated (redirect + toast, or inline success)
- [ ] Selected/active nav items are visually distinct (not color only)
- [ ] Checkboxes and toggles have selected state visuals
- [ ] No hover state that exceeds 200ms duration

**Common failures:**
- Button that submits, shows no loading state, and can be double-clicked
- Empty table renders just column headers with empty rows
- Error state shows raw JavaScript error object

---

## Section 6: Accessibility

- [ ] Focus indicator visible on all interactive elements (never `outline: none` without replacement)
- [ ] Focus ring has 3:1 contrast against its background
- [ ] Tab order is logical (matches visual reading order)
- [ ] All interactive elements operable with keyboard only
- [ ] All images have `alt` text (empty alt for decorative images)
- [ ] All form inputs have associated `<label>` elements (not just placeholder)
- [ ] Error messages associated with inputs via `aria-describedby`
- [ ] Icon-only buttons have `aria-label`
- [ ] Modal/dialog traps focus inside when open
- [ ] Modal/dialog returns focus to trigger on close
- [ ] Skip navigation link is present and functional
- [ ] `prefers-reduced-motion` respected (no animation when set)
- [ ] Touch targets are minimum 44×44px
- [ ] No color-only status differentiation
- [ ] Live regions (`aria-live`) used for dynamically inserted content

**Common failures:**
- No visible focus styles (agent adds `outline: none` globally)
- Icon-only close buttons with no aria-label
- Modal with no focus trap — tabbing escapes to background content

---

## Section 7: Responsive Design

- [ ] No horizontal overflow at 375px viewport width
- [ ] Navigation is usable at mobile sizes (hamburger, bottom nav, or drawer)
- [ ] Body text stays at 16px minimum on mobile
- [ ] Touch targets are 44×44px on mobile
- [ ] Tables have mobile solution (cards or scroll with sticky column)
- [ ] Sidebar collapses or hides correctly at mobile sizes
- [ ] Primary CTA is visible without scrolling on single-focus screens at mobile
- [ ] Images scale correctly — no overflow or distortion
- [ ] Text does not overflow containers at any breakpoint
- [ ] Layout tested at 375px, 768px, 1024px, 1280px

**Common failures:**
- Sidebar stacks vertically on mobile, creating an unusable layout
- Table scrolls horizontally with no visual affordance
- 3-column card grid that breaks to 1 column at 600px with awkward transition

---

## Section 8: Content and Copy

- [ ] Page titles clearly communicate purpose
- [ ] CTAs use verb-first, action-oriented labels ("Create project", not "Project creation")
- [ ] Error messages are written in plain language and tell users what to do
- [ ] Empty state copy guides users toward action
- [ ] Confirmation dialogs describe the consequence, not just "Are you sure?"
- [ ] Loading labels match the action in progress ("Saving..." not "Loading...")
- [ ] Form field labels are descriptive — not cryptic abbreviations
- [ ] Help text/hints are provided where input format is non-obvious
- [ ] No lorem ipsum in shipped code

**Common failures:**
- Generic "Error occurred" messages with no guidance
- "Submit" button (action-less verb)
- Confirmation dialog: "Are you sure? Yes / No" — no context

---

## Section 9: Component Consistency

- [ ] All buttons use the same set of variants with no ad-hoc variations
- [ ] Corner radius is consistent across comparable components
- [ ] Border color and thickness consistent across forms, cards, and dividers
- [ ] Icon set is consistent (not mixing icon libraries)
- [ ] Icon sizes are consistent in context (all nav icons same size, all inline icons same size)
- [ ] Card shadow scale is consistent
- [ ] All form inputs look and behave the same across the product
- [ ] Modals all share the same header/footer/body layout

**Common failures:**
- One button has `rounded-md`, another has `rounded-lg`, another has `rounded-full`
- Mixing Heroicons and Lucide icons in the same interface
- Three different card styles with no clear system

---

## Section 10: Performance signals

- [ ] No images without `width`/`height` attributes (causes layout shift)
- [ ] Images use appropriate format (WebP for photos, SVG for icons/logos)
- [ ] No unoptimized large images visible in the network tab
- [ ] Font loading does not cause visible FOUT (flash of unstyled text)
- [ ] No excessive DOM nesting (> 12 levels deep is a smell)
- [ ] Animations use `transform` and `opacity` only — not properties that trigger layout

**Note:** Full performance audit is beyond the scope of a UI critique — this section covers visible/obvious issues only.

---

## Quick-pass checklist (5-minute review)

When time is limited, prioritize these:

1. Is the primary action on each screen obvious?
2. Do all interactive elements have visible focus states?
3. Does it work without a mouse (keyboard only)?
4. Does it work at 375px mobile width?
5. Are there loading/empty/error states?
6. Are all text contrasts ≥ 4.5:1?
7. Are spacing values consistent and from a scale?
8. Do all form fields have labels?
9. Are icon-only buttons labeled for screen readers?
10. Does removing the mouse hover interactions break any user flow?
