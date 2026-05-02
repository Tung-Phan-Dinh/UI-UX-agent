# Module: Accessibility Enforcer

A checklist-driven enforcement module for WCAG 2.1 AA compliance. Apply during implementation AND as a final verification pass.

---

## Pre-implementation checklist

Before building, confirm:
- [ ] Focus styles are defined in global CSS
- [ ] Color token contrast ratios have been verified
- [ ] Component library choice provides accessible primitives (Radix, Headless UI, React Spectrum)
- [ ] Touch target size requirement documented (44×44px)

---

## Implementation enforcement rules

### Focus styles — always

```css
/* This is required in every project */
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* For dark surfaces or when outline is insufficient */
:focus-visible {
  outline: none;
  box-shadow: 0 0 0 2px var(--color-bg), 0 0 0 4px var(--color-accent);
}
```

Never:
```css
/* These are accessibility failures — never write them */
* { outline: none; }
:focus { outline: 0; }
button:focus { outline: none; }
```

### Form labels — always

```tsx
/* Required — every input has a label */
<label htmlFor="email">Email address</label>
<input id="email" type="email" />

/* Acceptable — wrapping label */
<label>
  Email address
  <input type="email" />
</label>

/* Wrong — placeholder is not a label */
<input type="email" placeholder="Email address" />
```

### Error messages — always associated

```tsx
<div>
  <label htmlFor="email">Email</label>
  <input
    id="email"
    aria-describedby={error ? "email-error" : undefined}
    aria-invalid={!!error}
  />
  {error && (
    <p id="email-error" role="alert">
      {error}
    </p>
  )}
</div>
```

### Icon-only buttons — always labeled

```tsx
/* Wrong */
<button onClick={close}><XIcon /></button>

/* Correct */
<button aria-label="Close dialog" onClick={close}>
  <XIcon aria-hidden="true" />
</button>
```

### Images — always have alt

```tsx
/* Informative image */
<img src="/avatar.jpg" alt="John Smith's profile photo" />

/* Decorative image — empty alt */
<img src="/decoration.svg" alt="" />

/* Icon that is decorative */
<SearchIcon aria-hidden="true" />

/* Icon that is standalone (no visible label) */
<SearchIcon aria-label="Search" role="img" />
```

### Modal focus management — always

```tsx
/* Always use Radix UI Dialog or equivalent */
import * as Dialog from '@radix-ui/react-dialog';

/* Never build a custom modal from scratch */
/* Building a correct focus trap manually is error-prone */
```

Required modal behavior:
- Focus moves to first focusable element (or dialog root) on open
- Focus is trapped inside the dialog
- Esc key closes the dialog
- Focus returns to trigger element on close

### Live regions — for dynamic content

```tsx
/* Status messages */
<div aria-live="polite" aria-atomic="true" className="sr-only">
  {statusMessage}
</div>

/* Critical alerts — use role="alert" instead */
<div role="alert">
  {criticalError}
</div>

/* Loading state */
<div aria-live="polite">
  {isLoading ? 'Loading results...' : `${count} results found`}
</div>
```

---

## Keyboard interaction patterns

Implement these patterns exactly:

| Component | Required keyboard behavior |
|---|---|
| Button | `Enter` and `Space` activate |
| Link | `Enter` activates |
| Checkbox | `Space` toggles |
| Radio group | `↑`/`↓` or `←`/`→` moves between options; `Space` selects |
| Tab panel | `←`/`→` moves between tabs; `Tab` moves into panel |
| Accordion | `Enter`/`Space` toggles; `Tab` moves between headers |
| Dropdown menu | `Enter`/`Space`/`↓` opens; `↑`/`↓` navigates; `Enter` selects; `Esc` closes |
| Combobox | `↓`/`Alt+↓` opens list; `↑`/`↓` navigates; `Enter` selects; `Esc` closes |
| Date picker | Arrow keys navigate; `Enter` selects; `Esc` closes |
| Slider | `←`/`→`/`↑`/`↓` changes value; `Home`/`End` go to min/max |
| Dialog | `Esc` closes; focus trapped inside |
| Toast | Persists until timeout or explicit dismiss; focus is NOT moved to toast |

---

## Color contrast verification

Required before shipping:

| Check | Tool |
|---|---|
| Body text (16px+) | Must be ≥ 4.5:1 |
| Small text (< 16px) | Must be ≥ 4.5:1 |
| Large text (≥ 24px or bold 18.67px+) | Must be ≥ 3:1 |
| Button text | Must be ≥ 4.5:1 against button background |
| Input border | Must be ≥ 3:1 against adjacent background |
| Focus ring | Must be ≥ 3:1 against adjacent color |
| Icon (meaningful) | Must be ≥ 3:1 |

Verification: Chrome DevTools > Elements > computed styles > contrast ratio, OR WebAIM Contrast Checker.

---

## Touch target verification

All interactive elements:
- Minimum 44×44 CSS pixels for the clickable/tappable area
- Can be larger than the visual element via padding

```css
/* Icon button: 24px icon, 44px target */
.icon-button {
  padding: 10px;  /* 24 + 20 = 44px total */
}

/* Small badge/chip with click action */
.chip {
  min-height: 44px;
  padding: 10px 12px;
}
```

---

## Semantic HTML audit

Verify these elements are used correctly:

| Check | Required |
|---|---|
| Page has `<main>` | Yes |
| Page has `<nav>` for navigation | Yes |
| `<h1>` appears once per page | Yes |
| Heading levels are sequential (no h1 → h3) | Yes |
| Data tables use `<th>` with `scope` | Yes |
| Lists use `<ul>` or `<ol>` | Yes |
| Buttons are `<button>`, links are `<a>` | Yes |
| Forms use `<form>` with submit | Yes |

---

## Reduced motion verification

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Test: In OS settings, enable "Reduce Motion" → reload page → all animations should stop.

---

## Post-implementation verification

Run in this order:

1. **axe-core automated scan**
   - Chrome DevTools → Lighthouse → Accessibility
   - Or: install axe DevTools browser extension and run full page scan
   - Target: zero violations

2. **Keyboard walkthrough**
   - Unplug mouse (or disable trackpad)
   - Tab through every interactive element on every screen
   - Verify: every element reachable, every element operable, focus always visible

3. **Focus order check**
   - Tab order must match visual reading order
   - No focus jumping to unexpected positions

4. **Screen reader test (optional but recommended)**
   - NVDA on Windows + Firefox
   - VoiceOver on Mac + Safari
   - Test primary user flows: navigation, form completion, error handling

5. **Zoom test**
   - Set browser zoom to 200%
   - Verify: no horizontal overflow, no truncated text, no broken layout

6. **Color contrast check**
   - Use browser DevTools or WebAIM
   - Spot-check primary text, secondary text, buttons, inputs, focus rings
