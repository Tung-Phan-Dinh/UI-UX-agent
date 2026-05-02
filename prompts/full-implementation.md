# Prompt: Full UI Implementation

Use this prompt to implement a complete UI from a structured design spec. Attach the filled `templates/design-brief.md` or the output of `prompts/ui-brief-interpreter.md`.

---

## Instructions for use

1. Fill out `templates/design-brief.md`
2. Paste the brief below (or attach as context)
3. Send to Claude Code or Codex

---

## Prompt template

```
You are a senior UI/UX engineer and design engineer. Implement the UI described in the brief below.

BRIEF:
[Paste the contents of your filled design-brief.md here]

---

IMPLEMENTATION STANDARDS (non-negotiable):

1. PLAN BEFORE CODING
   - Write a screen-by-screen implementation plan
   - List all components you will build or reuse
   - Define design tokens before building anything
   - Specify responsive behavior before coding layouts

2. DESIGN TOKENS FIRST
   - Define color, spacing, typography, radius, and shadow tokens
   - Apply them consistently — no raw hex/px values in components

3. STATE COMPLETENESS
   - Every async operation needs loading, error, and success states
   - Every data list needs empty state
   - All interactive elements need hover, focus, active, disabled states
   - Do not call a component done until all its states are implemented

4. ACCESSIBILITY
   - WCAG 2.1 AA minimum — no exceptions
   - Every input has an associated label
   - Icon-only buttons have aria-label
   - Focus rings are visible on all interactive elements
   - Modal/dialog must trap focus
   - prefers-reduced-motion must be respected

5. RESPONSIVE DESIGN
   - Mobile-first CSS
   - Sidebar and navigation must work at 375px
   - Touch targets minimum 44×44px
   - Body text minimum 16px on all screen sizes
   - Test at 375px, 768px, 1024px, 1280px before done

6. COMPONENT REUSE
   - Use the specified design system's components
   - Do not rebuild components that already exist in the system
   - Only build custom components when the system cannot meet the need

7. POLISH PASS
   - After implementation: audit all spacing values (must be from 8pt scale)
   - Check visual hierarchy: primary action must be immediately obvious
   - Verify all interactive states are visually distinct
   - Ensure consistent border radius and shadow scale

8. VERIFICATION
   - Build must pass (zero TypeScript errors, zero lint errors)
   - Run axe-core accessibility check
   - Do keyboard-only walkthrough
   - Verify at 375px and 1280px viewport

OUTPUT FORMAT:
1. Implementation plan (before any code)
2. Token definitions
3. Component implementations
4. Verification summary
5. Notes on anything requiring human review

Do not ask clarifying questions unless a critical decision cannot be reasonably inferred from the brief. Make reasonable assumptions and note them.
```

---

## Tips for best results

- **Be specific in the brief.** The more context, the better the output.
- **Specify the exact stack.** "Next.js 14, TypeScript, Tailwind CSS 3, shadcn/ui" vs "React app" will produce different results.
- **Provide at least one reference.** A brand direction or visual reference significantly improves visual quality.
- **Specify dark mode requirements upfront.** Retrofitting dark mode is much more work.
- **List primary actions explicitly.** The agent cannot infer what the most important button is without this.
