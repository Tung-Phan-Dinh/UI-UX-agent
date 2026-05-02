# UI/UX Principles for AI Coding Agents

These are not abstract design philosophy. They are practical constraints that prevent common AI-generated UI failure modes. Each principle includes the failure mode it prevents and concrete implementation rules.

---

## 1. Clarity first

The primary action on every screen must be immediately obvious. If a user must hunt for what to do next, the UI has failed regardless of how it looks.

**Implementation rules:**
- One primary CTA per view. If you seem to need two, one is probably secondary.
- Primary actions: filled/solid buttons. Secondary: outlined or ghost. Tertiary: text links.
- Critical content is never below the fold without a visual signal that content continues.
- Do not place multiple elements at the same visual weight — something must dominate.
- Page titles answer "where am I?" before the user asks.

**Common failure mode:** Agent generates a screen with 4 equal-weight buttons and no obvious next step.

---

## 2. Visual hierarchy through systematic contrast

Users read screens in priority order, not uniformly left-to-right top-to-bottom. Visual hierarchy controls reading order — without it, users are overwhelmed or miss critical content.

**The four tools of hierarchy:**
- **Size:** Larger = more important. Make the ratio meaningful, not ambiguous.
- **Weight:** Bold text draws the eye first. Use sparingly.
- **Contrast:** Higher contrast = more attention drawn. Low contrast = secondary.
- **Space:** Whitespace groups and separates. More space around an element = more visual importance.

**Implementation rules:**
- A heading must be noticeably larger than body text — not ambiguously close (20px vs 18px reads as same level).
- Never place three adjacent elements at the same type weight, size, and contrast.
- Section headings get more space above them than below.
- The most important element on each screen gets the strongest visual treatment.

**Common failure mode:** Everything uses the same visual weight — no clear reading order exists.

---

## 3. Consistency — tokens, components, patterns

Inconsistent UI reads as broken or unfinished. Consistency is not stylistic preference — it is a trust signal that the interface was built with intention.

**What must be consistent:**
- Spacing: always use the defined scale (8pt base). Magic numbers are bugs.
- Typography: always use defined type tokens. Ad-hoc font sizes indicate missing system.
- Color: always use semantic tokens. Raw hex values in components indicate broken architecture.
- Components: same button looks and behaves the same everywhere in the product.
- Interaction: hover/focus/active states are consistent across all interactive elements.
- Icons: single icon set, consistent size and weight.

**Implementation rules:**
- Define tokens before building any components.
- Before creating a new component, verify no existing one fits.
- Before using a new color value, check the token system first.
- If you add a new variant, it should be justified by a real use-case difference, not styling preference.

**Common failure mode:** Buttons have 6 different corner radii, 3 different spacing values, and 2 different font sizes across the same interface.

---

## 4. Accessibility by default

Accessibility is not a compliance checkbox or a late-stage retrofit. It is correctness. Inaccessible UI is buggy UI.

**Non-negotiable minimums (WCAG 2.1 AA):**
- Text contrast: 4.5:1 for normal text, 3:1 for large text (18pt+ regular or 14pt+ bold)
- Interactive element contrast: 3:1 against adjacent colors
- All interactive elements keyboard-reachable and fully operable
- Focus indicator always visible — never `outline: none` without a visible replacement
- Touch targets minimum 44×44px
- Meaningful alt text on informative images; empty alt on decorative images
- Form inputs have associated `<label>` elements — placeholder text is not a label
- Error messages associated with inputs via `aria-describedby`
- Color is never the only differentiator for meaningful information
- `prefers-reduced-motion` respected — all non-essential animation disabled

See [`docs/accessibility.md`](accessibility.md) for detailed requirements and patterns.

**Common failure mode:** Agent sets `outline: none` on focused elements; all interactive elements unreachable by keyboard.

---

## 5. State completeness

Every component that can exist in a non-default state must implement all relevant states. A component is not done until its states are implemented. Missing states are bugs.

**Required states for any interactive interface:**
- **Loading** — data is being fetched; action is in progress
- **Empty** — no data exists (first use, zero search results, everything deleted)
- **Error** — network failure, validation failure, permission denied
- **Success** — action completed successfully
- **Disabled** — action not available in current context

**Implementation rules:**
- Identify required states before writing component code.
- Empty states must guide the user toward an action — not just render "No data found."
- Loading states must prevent duplicate submissions — disable interactive elements during pending requests.
- Error states must specify what went wrong AND what the user should do next.
- Skeleton loading is preferred over spinner for layout-heavy content.

**Common failure mode:** Agent implements the happy path and ships. Empty state renders a blank screen; errors show raw exception messages.

---

## 6. Responsive design as a design problem

Mobile/tablet layout failures are design failures, not CSS problems. They happen when responsive behavior is not planned before implementation.

**For every screen, decide before coding:**
- What is the primary action at each breakpoint?
- What content is deprioritized or hidden at small sizes?
- How does navigation change?
- What stacks vs. stays side-by-side?
- Are all touch targets reachable on mobile?

**Non-negotiable responsive rules:**
- Minimum touch target: 44×44px
- Body text minimum size on mobile: 16px
- Horizontal scrolling on mobile: never (unless an intentional carousel)
- Navigation must work on mobile — hamburger, bottom nav, or drawer
- Primary CTA must be reachable on mobile without scrolling (for single-focus screens)

See [`docs/responsive-design.md`](responsive-design.md) for patterns.

**Common failure mode:** Agent builds desktop-first, adds `@media (max-width: 768px)` as an afterthought, and ships a broken mobile experience.

---

## 7. Progressive disclosure

Do not present all complexity at once. Complexity that is not immediately needed should be revealed only when needed.

**Patterns for progressive disclosure:**
- Collapsed sections / accordions for advanced settings
- Tooltips / popovers for supplementary information
- Modals or drawers for secondary workflows that don't need to replace the current screen
- Pagination or virtual scroll instead of all rows rendered at once
- "More options" or contextual menus for rarely-used actions

**Anti-patterns to eliminate:**
- Settings pages listing 40+ options with no grouping or hierarchy
- Tables with 12+ columns visible by default
- Forms that ask for information the user doesn't need at this step
- Dashboards that show 8 charts of equal importance simultaneously

**Common failure mode:** Agent generates a single form with every configurable option, all visible, all equally prominent.

---

## 8. Feedback and signals

Every significant user action needs a response. Users who cannot determine whether their action worked will try again, give up, or lose trust.

**Feedback by latency:**
- **< 100ms (immediate):** Hover states, button press animation, focus ring — purely visual
- **< 300ms:** Button loading state, optimistic UI update
- **< 1s:** Toast/notification for completed action
- **> 1s:** Progress indicator, status message, estimated time

**Rules:**
- Button click during async action: immediately show loading state and disable button
- Form submission: show inline success message or redirect; never silent success
- Validation errors: shown inline, adjacent to the failing field, immediately on blur or submit
- Destructive actions: require confirmation before executing
- Background operations: provide a status indicator or notification on completion

**Common failure mode:** Form submits silently. User clicks again. Operation runs twice.

---

## 9. Recognizable patterns over novelty

Standard interaction patterns have been learned by billions of users. Inventing a novel pattern creates a learning overhead that is almost never worth the cost.

**Defaults to use without questioning:**
- Top navigation bar or left sidebar for app navigation
- Modal dialogs for focused tasks requiring confirmation
- Drawers (sheet, panel) for context-adding secondary views
- Toast notifications for non-blocking, transient feedback
- Inline validation for form errors
- Breadcrumbs for deep hierarchical navigation
- Tabs for switching between same-level content sections
- Dropdown/select for choosing one option from many

**When novelty is justified:** Only when a standard pattern would substantially harm the UX for this specific use case, AND the novel pattern is simple enough to learn from one interaction.

**Common failure mode:** Agent invents a custom navigation paradigm that requires a user to discover how it works before they can use the product.

---

## 10. Polish is systematic, not aesthetic

Polish is not a feeling or a style preference. It is the result of specific rules applied consistently. An agent can achieve it by enforcing constraints — not by having "good taste."

**The polish checklist:**
- [ ] 8pt spacing grid applied to all margins, padding, and gaps
- [ ] All text uses defined type scale tokens (no ad-hoc sizes)
- [ ] No two adjacent elements are visually misaligned
- [ ] Hover, focus, and active states implemented for all interactive elements
- [ ] All colors come from the token system
- [ ] Animation is purposeful (feedback, orientation) and not decorative
- [ ] Pages and sections have adequate breathing room — not crowded
- [ ] Consistent border-radius scale — not a different radius per component
- [ ] Consistent shadow scale — not a different shadow per component
- [ ] Copy is concise, action-oriented, and grammatically correct

**Common failure mode:** Functional but cramped, misaligned, visually noisy UI that looks like it was assembled from parts rather than designed as a system.

---

## Summary

| Principle | Key constraint | Primary failure mode |
|---|---|---|
| Clarity | One primary action per view | Multiple equal-weight CTAs |
| Hierarchy | Size × weight × contrast × space | Everything same weight |
| Consistency | Tokens and components everywhere | Ad-hoc values, varied radii |
| Accessibility | WCAG 2.1 AA minimum | No focus states, poor contrast |
| State completeness | All states before done | Missing loading/empty/error |
| Responsiveness | Plan breakpoints first | Mobile as afterthought |
| Progressive disclosure | Surface complexity when needed | Settings dump |
| Feedback | Every action gets a response | Silent operations |
| Familiar patterns | Default to standard | Invented navigation |
| Polish | Enforced rules | Cramped, misaligned, noisy |
