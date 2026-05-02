# Module: Visual Polish

A systematic, checklist-driven pass to apply after a UI is functionally complete. Polish is not subjective — it is the result of enforcing specific rules consistently.

---

## When to run this

Run visual polish after:
- All components are implemented
- All states are complete
- All responsive layouts are working
- Build passes

Do NOT run this early — it addresses surface quality, not structural problems.

---

## The polish pass sequence

Run these checks in order. Mark each as pass or fail, fix failures before proceeding.

---

### Pass 1: Spacing audit

Every spacing value in the codebase must be from the 8pt scale.

**How to check:**
- Open DevTools, inspect padding and margin values on every component
- Look for values like `13px`, `22px`, `7px`, `15px` — these are bugs
- Use a CSS linter rule if available (`stylelint-declaration-block-no-ignored-properties`)

**Common culprits:**
```css
/* These are all bugs */
margin-top: 13px;
padding: 5px 9px;
gap: 7px;
margin-bottom: 22px;
```

**Fix:**
```css
/* Replace with nearest scale value */
margin-top: 12px;   /* space-3 */
padding: 6px 8px;   /* space-1.5 + space-2 */
gap: 8px;           /* space-2 */
margin-bottom: 24px; /* space-6 */
```

---

### Pass 2: Typography audit

- [ ] Every font-size uses a token from the defined scale
- [ ] Body text: `font-size: 1rem (16px)`, `line-height: 1.5`
- [ ] Headings: correct tracking (negative at 24px+)
- [ ] All-caps text: `letter-spacing: 0.05em` or wider
- [ ] No body text with wide letter spacing
- [ ] Body text max-width: `max-w-prose` or equivalent
- [ ] Headings have tighter line height than body text

**Check:** Search codebase for `font-size:` values. Any value not in `[12, 14, 16, 18, 20, 24, 30, 36, 48, 60]px` is a bug.

---

### Pass 3: Color audit

- [ ] No raw hex/rgb values in component files (only tokens/CSS variables)
- [ ] All interactive element text passes 4.5:1 contrast
- [ ] All body text passes 4.5:1 contrast
- [ ] Only one color used for primary interactive elements (accent)
- [ ] Status colors are semantic (red=destructive, green=success, amber=warning)
- [ ] Dark mode surfaces are near-black, not pure black

**Check:** Search component files for `#`, `rgb(`, `hsl(` values. All should live in the token file only.

---

### Pass 4: Alignment audit

Misalignment is one of the most visible quality signals.

- [ ] All text in the same section is left-aligned (or consistently center-aligned)
- [ ] Icon-to-text pairs are vertically centered (`align-items: center`)
- [ ] Form labels align with their inputs
- [ ] Card content aligns consistently across all cards in a grid
- [ ] Action buttons in rows are consistently aligned
- [ ] Numbers in data columns are right-aligned

**Check:** Use a 12-column grid overlay (browser extension or DevTools) and verify elements snap to it.

---

### Pass 5: Interactive state completeness

For every interactive element:
- [ ] Hover: background change, color shift, or transform applied
- [ ] Focus: visible focus ring (not just browser default)
- [ ] Active/pressed: brief visual depression (transform or opacity)
- [ ] Disabled: `opacity-50` or equivalent, `cursor-not-allowed`
- [ ] Loading (if async): spinner + label, button disabled

**Check:** Tab to each interactive element. Click each. Verify all three states are visually distinct from default.

---

### Pass 6: Animation quality

- [ ] Hover transitions: 100–150ms ease-out
- [ ] Entering elements: ease-out, 150–250ms
- [ ] Exiting elements: ease-in, 100–200ms
- [ ] No animation exceeds 350ms (non-intentional)
- [ ] Loading spinner uses `linear` easing
- [ ] No purely decorative animation on static content
- [ ] `prefers-reduced-motion: reduce` removes all non-essential animation

**Check:** Set OS to "Reduce Motion" and verify no animation runs.

---

### Pass 7: Component consistency

- [ ] All buttons use the same variants — no one-off styles
- [ ] Border radius is consistent: same value used for buttons, inputs, cards
- [ ] Shadow scale is consistent: no per-component custom shadows
- [ ] Icon set is uniform — no mixed libraries
- [ ] Icon sizes are consistent in context
- [ ] Form input height is consistent across all inputs
- [ ] All cards within a grid have identical structure and padding

**Check:** Screenshot every button variant. They should all look like they came from the same system.

---

### Pass 8: Whitespace and breathing room

- [ ] Content has adequate vertical padding (not crammed to the edge)
- [ ] Sections are clearly separated by space or divider
- [ ] Modals have consistent padding (24px minimum)
- [ ] Cards have consistent padding
- [ ] The page does not feel claustrophobic at desktop widths

**The squint test:** Squint until content is blurry. The page should feel balanced and spacious, not dense.

---

### Pass 9: Copy quality

- [ ] CTAs are verb-first and action-oriented ("Create project", not "Project creation")
- [ ] Page titles clearly communicate page purpose
- [ ] Error messages tell users what happened AND what to do
- [ ] Empty state messages guide users toward action
- [ ] Confirmation dialogs describe consequences, not just "Are you sure?"
- [ ] No placeholder copy / lorem ipsum in UI
- [ ] No truncated labels (badge text, nav items must fit on one line)

---

### Pass 10: Final visual comparison

Compare the final implementation against:
- The design brief or wireframe
- The design tokens defined in `token-planner`
- The critique checklist in `docs/critique-checklist.md`

At this point: **take a screenshot and look at it as a product, not as code.** Apply the 3-second test:
- Can you identify the primary action within 3 seconds?
- Does the hierarchy feel intentional?
- Does it look like it was designed as a system?

If the answer to any is no: return to the relevant pass and fix.

---

## Common polish failures and quick fixes

| Failure | Quick fix |
|---|---|
| Cramped sections | Add `py-16` or `py-20` to section wrappers |
| Mismatched button styles | Audit all button instances; standardize variants |
| Muddy color palette | Remove all non-token color values; consolidate to accent |
| Weak heading hierarchy | Increase heading size contrast (body: 16px, heading: 24px minimum) |
| Text too wide | Add `max-w-prose` or `max-w-2xl` to content containers |
| No hover state on clickable cards | Add `hover:shadow-md hover:-translate-y-0.5 transition-all` |
| Invisible focus rings | Add global `:focus-visible` styles |
| Inconsistent border radius | Set `--radius` token; apply consistently |
| Bland empty states | Add an icon + descriptive copy + CTA button |
| Loading state missing | Add loading skeleton or spinner to async data |
