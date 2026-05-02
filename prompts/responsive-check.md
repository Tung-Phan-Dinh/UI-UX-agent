# Prompt: Responsive Check

Use this prompt to audit and fix responsive layout issues in an existing UI.

---

## Full responsive audit prompt

```
You are a senior frontend engineer auditing a UI for responsive design quality.

Perform a systematic audit and fix all responsive issues. The target: no layout failures at any standard viewport width.

CODEBASE: [Current directory / specify files]

BREAKPOINTS TO TARGET:
- 375px (mobile portrait — iPhone SE)
- 428px (mobile portrait — large phone)
- 768px (tablet portrait)
- 1024px (tablet landscape / small laptop)
- 1280px (standard desktop)

---

AUDIT CHECKLIST:

1. HORIZONTAL OVERFLOW
   - Find elements that could cause horizontal scrolling at 375px
   - Check for: fixed width elements wider than viewport, images without max-width
   - Check for: absolute positioned elements exceeding container bounds
   - Fix: add max-width: 100%, overflow: hidden, or responsive sizing

2. NAVIGATION ON MOBILE
   - Does a hamburger menu, bottom nav, or drawer exist for mobile navigation?
   - Is the desktop nav hidden at mobile sizes?
   - Can all navigation destinations be reached on mobile?
   - If missing: implement a mobile navigation pattern (hamburger drawer preferred)

3. DATA TABLES
   - Do tables have a mobile solution?
   - Options: horizontal scroll with visual affordance, card-per-row layout, condensed columns
   - Default recommendation: card layout below md: breakpoint
   - If missing: implement card layout for mobile

4. TYPOGRAPHY SCALING
   - Verify body text never scales below 16px on any breakpoint
   - Verify headings scale down appropriately on mobile
   - Check for heading text that overflows its container on mobile
   - Fix: add responsive font size classes (text-2xl md:text-3xl xl:text-4xl)

5. SIDEBAR BEHAVIOR
   - Does the sidebar hide or collapse on mobile?
   - Is there a way to access sidebar content on mobile (drawer, menu)?
   - Check for: sidebar that stacks vertically on mobile, creating a broken layout
   - Fix: hide sidebar at mobile, add Sheet/Drawer component for mobile access

6. TOUCH TARGETS
   - Are all interactive elements at least 44×44px?
   - Check buttons, nav items, icon buttons, form controls
   - On mobile, spacing between tappable elements should be at least 8px
   - Fix: add padding to reach 44px minimum hit area

7. GRID LAYOUTS
   - Are card grids using fixed column counts? (grid-cols-3 — breaks on mobile)
   - Convert to auto-fill minmax() or add responsive column overrides
   - Verify 1-column layout at 375px, 2-column at 640px, 3-column at 1024px (approximately)

8. IMAGES
   - All images have max-width: 100% and height: auto
   - Images inside flex/grid containers don't overflow (add min-width: 0 to flex children)
   - Hero images scale correctly on mobile

9. MODALS ON MOBILE
   - Modals at 375px: do they fit the screen?
   - Consider full-screen on mobile or max-height with scroll
   - Check that modal content doesn't overflow horizontally

10. SPACING ADJUSTMENTS
    - Container horizontal padding reduces on mobile (px-4 → px-6 → px-8)
    - Section vertical padding reduces on mobile
    - Check for large fixed padding/margin values that waste space on mobile

---

PROCESS:
1. Audit each category above
2. List all issues found with: file, line number, description of failure
3. Fix each issue
4. After fixing: mentally simulate the layout at 375px, 768px, 1280px
5. Produce summary

OUTPUT:
- Issues list with file/line references
- Fixed code
- Any issues requiring design decisions (note as deferred)
```

---

## Quick mobile check prompt

```
Quick responsive audit — check for the most common mobile layout failures:

1. Find all `grid-cols-[2|3|4|5|6]` Tailwind classes without a responsive prefix (missing sm:/md:)
2. Find all fixed-width elements wider than 375px: width: [400-9999]px, min-width: [400-9999]px
3. Find all images without max-width or width="100%" or class containing "max-w"
4. Find the navigation — does it have mobile handling? Look for hamburger menu, drawer, or bottom nav
5. Find all <table> elements — do they have mobile alternatives?

List all findings. Do not fix — just report.
```

---

## Sidebar mobile fix prompt

```
The current layout has a sidebar that breaks on mobile. Fix it.

Current: The sidebar is always visible, causing layout issues on screens below 1024px.

Required:
1. Hide the sidebar at < 1024px
2. Add a hamburger menu button in the top navigation bar (visible only at < 1024px)
3. Implement a Sheet/Drawer component that slides in from the left and contains the sidebar content
4. The drawer should close when a navigation item is clicked
5. The drawer should close on Esc key or overlay click

Use shadcn/ui's Sheet component or equivalent.
The hamburger button needs an accessible label: aria-label="Open navigation menu"
```
