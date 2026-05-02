# Prompt: Accessibility Review

Use this prompt to audit and fix accessibility issues in an existing UI implementation.

---

## Full accessibility audit prompt

```
You are a senior accessibility engineer auditing a UI codebase for WCAG 2.1 AA compliance.

Perform a systematic audit and fix all violations. Your target: zero WCAG 2.1 AA violations.

CODEBASE: [Current directory / specify files]

---

AUDIT CHECKLIST:

1. FOCUS STYLES
   - Search all CSS for `outline: none`, `outline: 0`, `:focus { outline: none }`, `:focus-visible { outline: none }`
   - Any found are violations — remove them and add visible focus styles:
     :focus-visible {
       outline: 2px solid var(--accent, #2563eb);
       outline-offset: 2px;
     }

2. FORM LABELS
   - Every <input>, <select>, <textarea> must have an associated <label>
   - label[for="x"] matching input[id="x"], or <label> wrapping the input
   - Placeholder text is NOT a label — verify labels exist alongside placeholders
   - List every input without a label

3. ERROR MESSAGES
   - Form error messages must be associated via aria-describedby
   - Inputs with errors must have aria-invalid="true"
   - Error elements must have role="alert" or be in an aria-live region
   - Check all form validation implementations

4. ICON-ONLY INTERACTIVE ELEMENTS
   - Find all <button> and <a> elements containing only icons (no visible text)
   - Each must have aria-label describing the action
   - Icons inside these elements should have aria-hidden="true"

5. IMAGES
   - Every <img> must have alt attribute
   - Informative images: alt describes the content
   - Decorative images: alt="" (empty string)
   - Background images with meaning: handled by text alternative in adjacent markup

6. KEYBOARD NAVIGATION
   - Verify tab order is logical (matches visual reading order)
   - Check for tabindex > 0 — these are almost always bugs
   - Verify all interactive elements are keyboard-operable
   - Modal/Dialog: must trap focus inside when open; Esc must close; focus must return to trigger

7. COLOR CONTRAST
   - Check all text colors against their background colors
   - Minimum ratios: 4.5:1 for normal text, 3:1 for large text (18pt+ or 14pt+ bold)
   - UI components (button borders, input borders): 3:1 minimum
   - Report any failing combinations with current and required ratio

8. COLOR AS ONLY INDICATOR
   - Find any status indicators, errors, or differentiators that rely on color alone
   - Must always pair color with icon, pattern, or text label
   - Check: status badges, form error borders, navigation active states, chart legends

9. SEMANTIC HTML
   - Page has one <h1>
   - Heading levels are sequential (no h1 → h3 skipping)
   - Page has <main>, <nav>, <header>, <footer> landmarks
   - Buttons trigger actions; links navigate
   - Data tables use <th scope="col/row">

10. REDUCED MOTION
    - Check for @media (prefers-reduced-motion: reduce) handling
    - If missing, add:
      @media (prefers-reduced-motion: reduce) {
        *, *::before, *::after {
          animation-duration: 0.01ms !important;
          transition-duration: 0.01ms !important;
        }
      }

11. TOUCH TARGETS
    - Verify all interactive elements have minimum 44×44px clickable area
    - Pay attention to icon buttons, nav items, and small badges/chips with actions
    - Use padding to expand hit area without changing visual size

12. LIVE REGIONS
    - Dynamic content inserted after page load must be announced
    - Status messages: aria-live="polite"
    - Critical errors: role="alert"
    - Loading state changes: aria-live="polite"

---

PROCESS:
1. Systematically check each category above
2. List all violations found with: category, file, line number, description, fix required
3. Prioritize and fix all critical and serious violations
4. Fix moderate violations
5. Document any issues that require design input to resolve

SEVERITY LEVELS:
- Critical: Prevents keyboard/screen reader access — fix immediately
- Serious: Significantly impairs accessibility — fix immediately
- Moderate: Creates difficulty — fix before shipping
- Minor: Best practice — fix if time permits

OUTPUT:
- Violations list with severity
- Fixed code for each violation
- Any remaining items requiring human review
```

---

## Quick audit prompt (5-minute scan)

```
Quick accessibility scan — find the most common violations only:

1. Search for `outline: none` in all CSS files — list every occurrence
2. Find all <input> and <textarea> elements without an associated <label>
3. Find all <button> elements with no text content and no aria-label
4. Find all <img> elements without alt attribute
5. Check if @media (prefers-reduced-motion: reduce) exists in the codebase

List all violations found. Do not fix yet — just audit.
```

---

## Keyboard test prompt

```
Create a keyboard navigation test plan for this application:

1. List all interactive elements that should be keyboard-reachable, in logical tab order
2. For each interactive element, specify: expected keyboard behavior
3. Identify any elements that use custom interaction patterns (not native HTML) and verify they implement correct ARIA roles and keyboard behavior
4. Check if modal/dialog components have focus trapping implemented
5. Verify skip navigation link exists and works

Flag any keyboard accessibility issues found in the implementation.
```
