# Module: QA Verifier

Build verification and quality assurance protocol for AI-generated UI. Run this as the final step before declaring implementation complete.

---

## Prerequisites

Before running QA:
- [ ] All implementation is complete
- [ ] All interaction states are implemented
- [ ] Responsive pass is done
- [ ] Visual polish pass is done

---

## Step 1: Build verification

```bash
# TypeScript + build check
npm run build

# Expected: zero errors, zero warnings
# A build with warnings is not acceptable for shipped code
```

If using TypeScript strict mode:
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "noUnusedLocals": true
  }
}
```

**Rule:** TypeScript errors are not "just warnings." They indicate incomplete types or logic errors. Fix all of them.

---

## Step 2: Linting

```bash
npm run lint

# Expected: zero errors, zero warnings
```

At minimum, configure:
- ESLint with `@typescript-eslint/recommended`
- `eslint-plugin-jsx-a11y` for accessibility lint rules
- `prettier` for formatting consistency

---

## Step 3: Automated accessibility scan

### Option A: axe-core browser extension
1. Install [axe DevTools](https://www.deque.com/axe/devtools/) browser extension
2. Navigate to each page/screen
3. Run "Full Page Scan"
4. Target: 0 violations
5. Review "Needs Review" items manually

### Option B: @axe-core/react (development mode)
```tsx
// In development only
if (process.env.NODE_ENV !== 'production') {
  import('@axe-core/react').then(axe => {
    axe.default(React, ReactDOM, 1000);
  });
}
```

### Option C: Playwright + axe
```typescript
// e2e/accessibility.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('Home page has no accessibility violations', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

---

## Step 4: Keyboard navigation walkthrough

Protocol:
1. Start at the top of the page (address bar)
2. Press `Tab` repeatedly — visit every interactive element
3. At each element, verify:
   - Focus indicator is visible
   - `Enter`/`Space` activates as expected
   - Arrow keys work for interactive groups (tabs, radio, dropdown)
   - `Esc` closes modals, drawers, popovers
4. Complete each primary user flow using keyboard only

**Forms:** Complete every form with keyboard only. Submit. Verify error states, success states.

---

## Step 5: Visual review

### Viewport checks
Open browser dev tools and check at these exact widths:

| Width | Profile |
|---|---|
| 375px | iPhone SE |
| 428px | iPhone 14 Pro Max |
| 768px | iPad portrait |
| 1024px | iPad landscape / small laptop |
| 1280px | Standard laptop |
| 1440px | Desktop |

At each viewport:
- [ ] No horizontal scrollbar
- [ ] Navigation accessible
- [ ] No overlapping content
- [ ] Text readable (no overflow, no truncation of important content)

### State review
Trigger each state manually:
- [ ] Loading: initiate an async action, observe loading state
- [ ] Error: disconnect network or trigger API error, observe error state
- [ ] Empty: navigate to empty state (clear data, apply filter that returns zero)
- [ ] Success: complete a form submission, observe success feedback

### Dark mode (if applicable)
- [ ] Switch to dark mode
- [ ] Check all screens for contrast issues
- [ ] Check all screens for colors that look wrong in dark mode

---

## Step 6: Performance quick-check

Not a full performance audit — catches obvious issues:

- [ ] No images without explicit `width` and `height` (causes CLS)
- [ ] No synchronous script tags in `<head>` without `async`/`defer`
- [ ] Font loading: `next/font` or `font-display: swap`
- [ ] Images use `next/image` or `loading="lazy"` for below-fold images
- [ ] No unoptimized SVG animations running on page load

---

## Step 7: Cross-browser smoke test

At minimum:
- Chrome (latest) — primary development browser
- Safari (latest) — frequent CSS differences
- Firefox (latest) — good accessibility testing baseline

Common issues by browser:
- **Safari:** `position: sticky` inside `overflow` containers; backdrop-filter gaps; date input styling
- **Firefox:** Focus ring differences; scrollbar styling; font rendering
- **Chrome/Edge:** Generally most consistent with spec

---

## Step 8: Final summary

Produce a brief QA summary:

```markdown
## QA Summary

### Build
- TypeScript: PASS / FAIL (N errors)
- ESLint: PASS / FAIL (N errors)

### Accessibility
- axe-core scan: N violations
  - Critical: [list]
  - Serious: [list]
- Keyboard walkthrough: PASS / FAIL
  - Issues: [list if any]

### Responsive
- 375px: PASS / FAIL
- 768px: PASS / FAIL
- 1024px: PASS / FAIL
- 1280px: PASS / FAIL

### States verified
- Loading: ✓ / ✗
- Empty: ✓ / ✗
- Error: ✓ / ✗
- Success: ✓ / ✗

### Outstanding issues requiring human review
- [List anything that was deferred or requires design input]

### Known limitations
- [Any intentional gaps or out-of-scope items]
```

---

## QA failure → fix protocol

| Failure type | Action |
|---|---|
| TypeScript error | Fix the type error. Do not use `any` or `// @ts-ignore` as a fix. |
| axe-core critical violation | Fix immediately before proceeding. |
| axe-core serious violation | Fix immediately. |
| axe-core moderate violation | Fix if < 30 minutes effort; note if deferred. |
| Keyboard navigation broken | Fix — non-functional keyboard nav is a showstopper. |
| Mobile overflow at 375px | Fix — mobile layout is a requirement, not a nice-to-have. |
| Missing state (loading/empty/error) | Fix — missing states are incomplete features. |
| Build fails | Fix. Never ship a broken build. |
