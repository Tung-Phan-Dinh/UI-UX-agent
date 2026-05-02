# Accessibility

Accessibility is not a compliance feature. It is correctness. An inaccessible interface is a broken interface for a significant portion of users. Approximately 15% of the global population has some form of disability. Building accessible UI from the start is significantly cheaper than retrofitting.

---

## Minimum standard: WCAG 2.1 AA

WCAG 2.1 AA is the legal minimum in most jurisdictions and the practical baseline for any interface intended for public use. These requirements are non-negotiable.

---

## 1. Color contrast

| Text type | Minimum ratio |
|---|---|
| Normal text (< 18pt or < 14pt bold) | **4.5:1** |
| Large text (≥ 18pt or ≥ 14pt bold) | **3:1** |
| UI components (button borders, input borders, icons) | **3:1** |
| Focus indicators | **3:1** against adjacent color |
| Disabled elements | No requirement |

**Practical rule:** Body text (`text-sm`, `text-base`) on `white`: use `#595959` minimum, `#3d3d3d` preferred. On dark backgrounds: `#bdbdbd` minimum.

---

## 2. Keyboard navigation

All interactive elements must be reachable and operable with keyboard only.

**Tab order rules:**
- Tab order must be logical — follows the visual reading order
- Never use `tabindex > 0` — it creates unpredictable tab sequences
- Use `tabindex="0"` to add non-interactive elements to tab order when needed
- Use `tabindex="-1"` for elements that need programmatic focus but not tab access

**Required keyboard behavior by component:**

| Component | Keyboard behavior |
|---|---|
| Button / Link | `Enter` and `Space` activate |
| Checkbox | `Space` toggles |
| Radio group | `Arrow keys` move within group; `Tab` exits group |
| Select / Dropdown | `Enter`/`Space` opens; arrow keys navigate; `Esc` closes |
| Modal / Dialog | `Esc` closes; focus trapped inside while open |
| Tabs | Arrow keys move between tabs; `Tab` moves to tab panel content |
| Accordion | `Enter`/`Space` toggles; `Tab` moves between headers |
| Slider | Arrow keys change value; `Home`/`End` go to min/max |
| Date picker | Arrow keys navigate dates; `Esc` closes |
| Combobox | `Alt+Down` opens; Arrow keys navigate; `Esc` closes |

---

## 3. Focus management

**Focus must always be visible.** This is the most commonly broken accessibility rule.

```css
/* WRONG — never do this */
:focus { outline: none; }
*:focus { outline: 0; }

/* CORRECT — replace with custom visible indicator */
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

/* Or a high-contrast focus ring */
:focus-visible {
  box-shadow: 0 0 0 2px var(--bg-primary), 0 0 0 4px var(--accent);
}
```

**Focus management for dynamic content:**

| Scenario | Required behavior |
|---|---|
| Modal opens | Move focus to first focusable element inside modal, or to modal container |
| Modal closes | Return focus to the trigger element that opened it |
| Route change (SPA) | Move focus to page heading or main landmark |
| Alert/error appears | Announce via `role="alert"` or move focus to error message |
| Dynamic content inserted | Announce with `aria-live` region if critical |
| Step wizard advances | Move focus to new step heading |

**Focus trap for modals:**
```tsx
// Use Radix UI Dialog, Headless UI Dialog, or focus-trap-react
// Never implement focus trapping manually without a tested library
import { Dialog } from '@radix-ui/react-dialog';
```

---

## 4. Semantic HTML

Correct semantic HTML is the most efficient accessibility implementation — it gives browsers and screen readers structure without additional ARIA attributes.

| Use case | Correct element |
|---|---|
| Main navigation | `<nav aria-label="Main">` |
| Main content | `<main>` |
| Page header | `<header>` |
| Page footer | `<footer>` |
| Section with heading | `<section aria-labelledby="heading-id">` |
| Standalone article | `<article>` |
| Aside content | `<aside>` |
| Data table | `<table>` with `<thead>`, `<tbody>`, `<th scope="col/row">` |
| Navigation list | `<ul>` inside `<nav>` |
| Ordered steps | `<ol>` |
| Form | `<form>` with `<fieldset>` + `<legend>` for groups |
| Button that does something | `<button>` |
| Link that navigates | `<a href="...">` |
| Interactive widget | `<button>` or `<div role="button">` with full keyboard support |

**Never use `<div>` or `<span>` for interactive elements** without full keyboard and ARIA implementation. Use `<button>` for actions and `<a>` for navigation.

---

## 5. ARIA — when and how

Use ARIA to supplement HTML when semantic markup alone is insufficient. Follow the ARIA authoring practices guide.

**First rule of ARIA:** Don't use ARIA if a native HTML element or attribute provides the semantics.

```tsx
/* Wrong — adds aria-role to a button that already has button role */
<button aria-role="button">Submit</button>

/* Correct */
<button>Submit</button>

/* Wrong — div acting as button */
<div onClick={submit}>Submit</div>

/* Correct — either use button or add full keyboard + aria support */
<div
  role="button"
  tabIndex={0}
  onClick={submit}
  onKeyDown={(e) => e.key === 'Enter' && submit()}
>Submit</div>

/* Even better */
<button onClick={submit}>Submit</button>
```

### Essential ARIA patterns

**Live regions (for dynamic content):**
```tsx
/* Polite — announced when user is idle */
<div aria-live="polite" aria-atomic="true">
  {statusMessage}
</div>

/* Assertive — interrupts immediately (use only for critical errors) */
<div role="alert">
  {criticalError}
</div>
```

**Form errors:**
```tsx
<div>
  <label htmlFor="email">Email</label>
  <input
    id="email"
    type="email"
    aria-describedby={hasError ? "email-error" : undefined}
    aria-invalid={hasError}
  />
  {hasError && (
    <span id="email-error" role="alert">
      Please enter a valid email address.
    </span>
  )}
</div>
```

**Loading states:**
```tsx
<button aria-busy={isLoading} disabled={isLoading}>
  {isLoading ? 'Saving...' : 'Save'}
</button>
```

**Icon-only buttons:**
```tsx
/* Without visible label — must have aria-label */
<button aria-label="Close dialog">
  <XIcon aria-hidden="true" />
</button>

/* Icon + visible text — icon is decorative */
<button>
  <XIcon aria-hidden="true" />
  Close
</button>
```

---

## 6. Forms

Forms are the highest-risk area for accessibility failures.

**Required:**
- Every `<input>` has an associated `<label>` via `for`/`id` or wrapping
- Placeholder text is supplementary, never a replacement for a label
- Error messages are programmatically associated with their input (`aria-describedby`)
- Required fields are indicated — both visually and with `required` / `aria-required`
- Form validation errors: focus moves to first error or `role="alert"` announces the errors

```tsx
<div>
  <label htmlFor="username">
    Username <span aria-label="required">*</span>
  </label>
  <input
    id="username"
    name="username"
    type="text"
    required
    aria-required="true"
    aria-describedby="username-hint username-error"
    placeholder="e.g. johndoe"
  />
  <span id="username-hint" className="text-muted">
    3–20 characters, letters and numbers only.
  </span>
  {error && (
    <span id="username-error" role="alert" className="text-destructive">
      {error}
    </span>
  )}
</div>
```

---

## 7. Images and media

| Type | Requirement |
|---|---|
| Informative image | `alt` text that conveys the same information |
| Decorative image | `alt=""` (empty alt) |
| Image of text | `alt` must include the text in the image |
| Complex image (chart, diagram) | Extended description via `aria-describedby` or adjacent text |
| Icon (standalone) | `aria-label` or adjacent visible label |
| Icon (decorative) | `aria-hidden="true"` |
| Video | Captions required; transcript strongly recommended |
| Audio | Transcript required |

---

## 8. Touch targets

Minimum touch target size: **44×44 CSS pixels** (WCAG 2.5.5 AAA recommends this; WCAG 2.5.8 AA requires 24×24 with spacing).

Practical rule: **44×44px minimum** for all interactive elements.

```css
/* Ensure adequate touch target even if visual size is smaller */
.small-button {
  position: relative;
  min-width: 44px;
  min-height: 44px;
  padding: 10px 12px;
}

/* Or use padding to expand hit area without expanding visual size */
.icon-button {
  padding: 10px;  /* Visual icon is 24px, hit area becomes 44px */
}
```

---

## 9. Color independence

Color must never be the only means of conveying information.

| Wrong | Correct |
|---|---|
| Red border = error | Red border + error icon + error message text |
| Green text = success | Green text + checkmark icon or "Success" label |
| Blue = required field | Blue + asterisk (*) with visual legend |
| Active nav item is blue | Active nav item is blue + bold + has indicator bar |
| Chart lines differ only by color | Chart lines differ by color + pattern/dash style + labels |

---

## 10. Skip navigation

For keyboard users, a "skip to main content" link must be the first focusable element on every page.

```tsx
<a
  href="#main-content"
  className="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:px-4 focus:py-2 focus:rounded"
>
  Skip to main content
</a>

<main id="main-content">
  {/* Page content */}
</main>
```

---

## Testing accessibility

| Method | Tool | What it catches |
|---|---|---|
| Automated scan | axe-core / browser DevTools | ~30–40% of issues |
| Keyboard testing | No mouse | Tab order, focus visibility, keyboard operation |
| Screen reader | NVDA (Windows), VoiceOver (Mac/iOS), TalkBack (Android) | ARIA, labels, live regions |
| Zoom test | 200% browser zoom | Text overflow, layout breakage |
| Contrast check | WebAIM contrast checker | Color contrast ratios |
| Reduced motion | OS accessibility settings | Motion media query |

**Automated scan alone is insufficient.** Always supplement with keyboard testing at minimum.

---

## Practical rules for agents

1. Never write `outline: none` or `outline: 0` without a visible replacement focus style.
2. Every `<input>` gets a `<label>`. Placeholder text is not a label.
3. Every error message is associated with its field via `aria-describedby`.
4. All icon-only interactive elements have `aria-label`.
5. Decorative icons get `aria-hidden="true"`.
6. Modal/dialog: trap focus inside, return focus to trigger on close.
7. Color: never the only indicator of status or meaning.
8. Touch targets: 44×44px minimum.
9. `prefers-reduced-motion`: all non-essential animation disabled.
10. After implementation: run axe-core scan AND do a keyboard-only walkthrough.
