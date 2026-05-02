# Interaction States

Every interactive component exists in multiple states. Implementing only the default (happy path) state is shipping an incomplete component. States are not features — they are requirements.

---

## State coverage model

For any given interactive component, identify which states apply and implement all of them before calling it done.

| State | Applies to | Description |
|---|---|---|
| **Default** | Everything | Normal, idle state |
| **Hover** | Interactive elements | Mouse over |
| **Focus** | All focusable elements | Keyboard focus / accessibility |
| **Active / Pressed** | Buttons, links | During click/press |
| **Disabled** | Inputs, buttons, controls | Action not available |
| **Loading** | Buttons, forms, data containers | Async operation in progress |
| **Empty** | Lists, tables, dashboards, feeds | No data to display |
| **Error** | Forms, data fetchers, async operations | Something went wrong |
| **Success** | Forms, actions | Action completed |
| **Selected** | Items in lists, checkboxes, tabs | Item is chosen |
| **Expanded / Collapsed** | Accordions, dropdowns, trees | Open/closed toggle |
| **Skeleton** | Content areas | Pre-loaded placeholder |

---

## 1. Default state

The resting state. This is what you implement first and what most components show most of the time.

No special implementation guidance — but it must be defined as the explicit baseline from which all other states are derived.

---

## 2. Hover state

Every interactive element must have a visible hover state. Users expect visual feedback before clicking.

**Rules:**
- Hover state must be visually distinct from default — not just a cursor change.
- Transition duration: 100–150ms.
- Buttons: darken background or add shadow.
- Links: underline or color shift.
- Cards (clickable): subtle shadow increase or background shift.
- List items: background highlight.

```css
.button:hover {
  background-color: var(--accent-hover);
  transition: background-color 120ms ease-out;
}

.clickable-card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-1px);
  transition: box-shadow 150ms ease-out, transform 150ms ease-out;
}

.nav-item:hover {
  background-color: var(--bg-secondary);
}
```

---

## 3. Focus state

Required for accessibility. Every focusable element must show a clearly visible focus indicator.

```css
/* Global focus style */
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
  border-radius: var(--radius-sm);
}

/* Double-ring pattern (higher visibility) */
:focus-visible {
  outline: none;
  box-shadow:
    0 0 0 2px var(--bg-primary),
    0 0 0 4px var(--accent);
}
```

**Rules:**
- Focus style must have 3:1 contrast against the adjacent background color.
- Never use `:focus` without `:focus-visible` — `:focus-visible` prevents focus rings on mouse click while preserving them for keyboard users.
- Focus ring is always visible, even inside modals, drawers, and overlays.

---

## 4. Active / Pressed state

The brief moment during a click or tap. Provides tactile-like feedback.

```css
.button:active {
  transform: translateY(1px);        /* slight sink */
  box-shadow: var(--shadow-xs);      /* flatten shadow */
  transition-duration: 60ms;         /* faster than hover */
}

.button:active .button-icon {
  transform: scale(0.95);
}
```

Duration: 60–80ms — short enough to feel responsive, long enough to register.

---

## 5. Disabled state

Indicates an action is not currently available. Should look non-interactive but remain visually legible.

```css
.button:disabled,
.button[aria-disabled="true"] {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;  /* Prevent hover effects */
}

/* For inputs */
.input:disabled {
  background-color: var(--bg-secondary);
  color: var(--text-muted);
  cursor: not-allowed;
}
```

**Accessibility notes:**
- Use `disabled` attribute on native elements (automatically sets `aria-disabled`).
- For elements that should remain keyboard-focusable but non-interactive: use `aria-disabled="true"` instead of `disabled`, and handle in the event handler.
- Include a tooltip or nearby text explaining why the element is disabled when the reason is not obvious.
- Disabled contrast does not need to meet WCAG minimums — but should still be distinguishable from enabled.

---

## 6. Loading state

For any operation that takes > 100ms, show a loading indicator. For operations that are synchronous, no loader is needed.

### Button loading state
```tsx
function SubmitButton({ isLoading, children }) {
  return (
    <button disabled={isLoading} aria-busy={isLoading}>
      {isLoading ? (
        <>
          <Spinner className="w-4 h-4 mr-2" aria-hidden="true" />
          <span>Saving...</span>
        </>
      ) : children}
    </button>
  );
}
```

**Rules:**
- Disable the button during loading to prevent duplicate submissions.
- Show a spinner and a loading label (not just a spinner).
- Maintain button width during state change to prevent layout shift.

### Data container loading state
Use skeleton screens for content areas:
```tsx
function UserList({ users, isLoading }) {
  if (isLoading) return <UserListSkeleton count={5} />;
  // ...
}

function UserListSkeleton({ count }) {
  return (
    <ul>
      {Array.from({ length: count }).map((_, i) => (
        <li key={i} className="flex items-center gap-3 p-4">
          <div className="skeleton w-10 h-10 rounded-full" />
          <div className="flex-1 space-y-2">
            <div className="skeleton h-4 w-32" />
            <div className="skeleton h-3 w-48" />
          </div>
        </li>
      ))}
    </ul>
  );
}
```

**Skeleton vs. spinner:**
- Skeleton: preferred for content areas with known layout structure
- Spinner: appropriate for buttons, small inline areas, unknown-layout content

---

## 7. Empty state

When there is no data to display, the empty state must tell the user:
1. What is empty and why
2. What they can do about it (when applicable)

**Empty state anatomy:**
```
   [Illustration or Icon]

   [Clear heading: "No projects yet"]

   [Brief explanation: "Create your first project to get started."]

   [Primary action: "Create project"]  ←— not always needed
```

```tsx
function EmptyState({ icon, title, description, action }) {
  return (
    <div className="flex flex-col items-center justify-center py-16 px-4 text-center">
      <div className="text-muted mb-4 opacity-50">{icon}</div>
      <h3 className="text-lg font-semibold mb-1">{title}</h3>
      <p className="text-sm text-muted mb-6 max-w-sm">{description}</p>
      {action}
    </div>
  );
}
```

**Empty state types:**
- **First use:** User hasn't created anything yet → guide them to start
- **Zero search results:** No matches for current query → suggest clearing filters or adjusting search
- **Filtered to zero:** Applied filters removed all results → offer to clear filters
- **Permission:** User can't see content due to permissions → explain why
- **Error caused empty:** Failed to load → show error state instead (different problem)

---

## 8. Error state

Error states must do three things:
1. Tell the user **what** went wrong
2. Tell the user **what to do** about it
3. **Not lose their data** (form inputs, unsaved work)

### Form validation errors
```tsx
<div>
  <label htmlFor="email">Email</label>
  <input
    id="email"
    className={cn("input", error && "border-destructive")}
    aria-invalid={!!error}
    aria-describedby={error ? "email-error" : undefined}
  />
  {error && (
    <p id="email-error" className="text-sm text-destructive mt-1" role="alert">
      {error}
    </p>
  )}
</div>
```

### Network/API errors
```tsx
function ErrorState({ error, onRetry }) {
  return (
    <div className="rounded-lg border border-destructive/20 bg-destructive/5 p-4">
      <p className="text-sm font-medium text-destructive">
        {error.message || "Something went wrong"}
      </p>
      {onRetry && (
        <button onClick={onRetry} className="mt-2 text-sm underline">
          Try again
        </button>
      )}
    </div>
  );
}
```

**Error message rules:**
- Write in plain language — no error codes or stack traces exposed to users
- Be specific: "Invalid email address" > "Validation failed"
- Be actionable: tell the user what to do to fix it
- For 5xx errors: "Something went wrong on our end. Please try again."
- For 4xx errors: specific to what the user did wrong
- Never say "Error" with no additional information

---

## 9. Success state

Confirm that an action completed. The confirmation should be:
- Proportional to the action (destructive action = prominent confirmation; form save = brief toast)
- Transient for minor actions (auto-dismiss after 4s)
- Persistent for major actions (until explicitly dismissed)

```tsx
// Minor action: toast notification
toast.success("Changes saved.");

// Major action: inline success message
<Alert variant="success">
  <CheckIcon />
  <AlertTitle>Password updated</AlertTitle>
  <AlertDescription>
    Your password has been changed. You'll receive a confirmation email.
  </AlertDescription>
</Alert>

// Form submit: redirect with success toast on next page
router.push('/dashboard');
toast.success("Project created successfully.");
```

---

## 10. Selected / active state

For items in lists, tabs, navigation, checkboxes, or any selectable set.

```css
/* Nav item active */
.nav-item[aria-current="page"] {
  background-color: var(--accent-subtle);
  color: var(--accent);
  font-weight: 500;
}

/* List item selected */
.list-item[aria-selected="true"] {
  background-color: var(--accent-subtle);
  border-color: var(--accent);
}
```

Selected state must use two visual signals — not just color change.

---

## State matrix by component

| Component | Hover | Focus | Active | Disabled | Loading | Empty | Error | Success | Selected |
|---|---|---|---|---|---|---|---|---|---|
| Button | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | — | — |
| Input | ✓ | ✓ | — | ✓ | ✓ | — | ✓ | ✓ | — |
| Checkbox | ✓ | ✓ | ✓ | ✓ | — | — | — | — | ✓ |
| Select | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| Data table | — | ✓ | — | — | ✓ | ✓ | ✓ | — | ✓ |
| Card (clickable) | ✓ | ✓ | ✓ | — | ✓ | — | — | — | ✓ |
| Nav item | ✓ | ✓ | — | — | — | — | — | — | ✓ |
| Form | — | — | — | — | ✓ | — | ✓ | ✓ | — |
| Dropdown | ✓ | ✓ | — | — | ✓ | ✓ | — | — | — |

---

## Practical rules for agents

1. Before writing a component: list all applicable states. Implement all of them.
2. A component with no loading state cannot be used with async data — add it.
3. A component with no error state cannot handle failures — add it.
4. A component with no empty state will show a blank screen — add it.
5. Loading buttons: disabled + aria-busy + loading label + spinner.
6. Error messages: specific, plain language, actionable.
7. Empty states: explain the situation + provide a path forward.
8. Focus state: always visible, always 3:1 contrast minimum.
9. Disabled state: cursor-not-allowed + visual distinction from enabled.
