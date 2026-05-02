# Prompt: Visual Polish Pass

Use this prompt to systematically improve the visual quality of an existing UI implementation. Run after functional completion.

---

## Instructions for use

1. Have the existing codebase open (or provide file contents)
2. Optionally specify which files or components to focus on
3. Send prompt to Claude Code

---

## Prompt template

```
You are a senior design engineer performing a visual polish pass on an existing UI codebase.

Your goal is NOT to refactor, add features, or change functionality. Your goal is to bring the UI to production quality by enforcing the following rules systematically.

CODEBASE: [Current directory / specify files to review]

---

POLISH CHECKLIST — fix all failures:

SPACING
- Find and fix all spacing values outside the 8pt grid scale (4, 8, 12, 16, 24, 32, 48, 64, 96px)
- Common bugs to look for: margin: 13px, padding: 22px, gap: 7px, margin: 15px
- Replace with the nearest scale value

TYPOGRAPHY
- Verify all font-size values are from the defined scale (12, 14, 16, 18, 20, 24, 30, 36, 48px)
- Body text: font-size 16px (1rem), line-height 1.5 minimum
- Heading line height: 1.1–1.25 (tighter than body)
- Apply negative letter-spacing to headings at 24px+ (tracking-tight)
- Apply wide letter-spacing to all-caps labels only

COLOR
- Find all hardcoded hex/rgb/hsl values in component files
- Move them to the token system (CSS variables or Tailwind config)
- Verify only one color is used for primary interactive elements

VISUAL HIERARCHY
- Apply the 3-second test: can you identify the primary action immediately?
- Primary CTAs: solid/filled style, clear visual weight advantage
- Section headers: adequate space above (more than below)
- Body text: max-width 65ch applied to all prose containers

INTERACTIVE STATES
- Every button: hover (bg change), focus (visible ring), active (slight depress), disabled (opacity-50)
- Every input: hover (border change), focus (ring), error (border-destructive + error message), disabled
- Async buttons: loading state (spinner + label) + disabled during pending
- Clickable cards: hover state (shadow increase or subtle transform)

ANIMATION
- Hover transitions: 100–150ms ease-out
- All transitions use defined easing (ease-out for enter, ease-in for exit)
- No animation exceeds 300ms for standard interactions
- Verify prefers-reduced-motion is handled

CONSISTENCY
- Audit border radius across all components — should be from a defined scale
- Audit box-shadow across all components — should be from a defined scale
- Verify icon library is consistent (not mixed)
- Verify all cards in the same grid have identical structure

WHITESPACE
- Page sections have adequate vertical padding (min 64px for desktop sections)
- Cards have consistent internal padding
- Modals have consistent padding (24px minimum)

---

PROCESS:
1. Audit each category above
2. List all issues found with file and line number
3. Fix each issue systematically
4. After fixing: run a final visual check at 375px and 1280px
5. Produce a summary: what was fixed, what was deferred, what requires design input

Do NOT:
- Add features
- Change component APIs
- Refactor code structure
- Move files

Only change: visual properties (spacing, color, typography, animation, interactive states).
```

---

## Focused variant: spacing only

For a targeted spacing audit:

```
Perform a spacing audit of the codebase. 

Find every CSS spacing value (margin, padding, gap) that is not a multiple of 4px.
List each occurrence with file, line number, current value, and recommended replacement.
Then fix all occurrences.

Valid values: 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96px (or rem equivalents).
```

## Focused variant: interactive states only

```
Audit all interactive elements for complete state coverage.

For each button, link, input, and clickable element in the codebase:
1. Does it have a visible hover state?
2. Does it have a visible focus-visible state?
3. Does it have a visible active/pressed state?
4. Does it have a disabled state if applicable?
5. Does it have a loading state if it triggers async operations?

List all missing states with component name and file path.
Then implement all missing states.
```
