# Animation and Motion

Animation in UI serves three legitimate purposes: feedback (confirming an action worked), orientation (explaining a spatial change), and delight (adding a moment of quality). Everything else is distraction. Most AI-generated animation fails because it decorates rather than communicates.

---

## When to animate

| Purpose | Example | Appropriate? |
|---|---|---|
| **Feedback** | Button loading state, form submit success | Yes — essential |
| **Orientation** | Modal appearing from a trigger point, accordion expanding, page transition | Yes — aids comprehension |
| **State change** | Toggle switching, active indicator moving | Yes — clarifies what changed |
| **Delight** | Subtle hover lift, smooth scroll, micro-interaction | Yes — if restrained |
| **Decoration** | Continuous looping animation on static content | No |
| **Attention-grabbing** | Pulsing/bouncing to draw eyes to an element | Rarely — only for genuine alerts |
| **Background ambiance** | Animated gradient blobs, particle systems | No — in most product UI |

**Default stance:** no animation unless there is a reason.

---

## Duration guidelines

Duration should match the size and importance of the change.

| Category | Duration | Use case |
|---|---|---|
| **Micro** | 80–150ms | Button hover/press, tooltip appear, focus ring |
| **Small** | 150–200ms | Dropdown open, badge update, simple toggle |
| **Medium** | 200–300ms | Modal enter/exit, drawer open/close, tab change, accordion |
| **Large** | 300–450ms | Page transition, complex multi-step animation |
| **Intentional slow** | 500–800ms | Onboarding, celebration states, deliberate emphasis |

**Rules:**
- Anything under 80ms is invisible to users — don't bother.
- Anything over 500ms feels slow unless it is intentionally dramatic.
- Keep most everyday animations at 150–250ms.
- Page transitions should not exceed 350ms or the product feels sluggish.

---

## Easing curves

Easing determines whether motion feels natural or robotic.

| Easing | CSS | Use |
|---|---|---|
| **ease-out** | `cubic-bezier(0, 0, 0.2, 1)` | Elements entering the screen — fast start, gentle landing |
| **ease-in** | `cubic-bezier(0.4, 0, 1, 1)` | Elements leaving the screen — gentle start, fast exit |
| **ease-in-out** | `cubic-bezier(0.4, 0, 0.2, 1)` | Elements moving within the screen (rearranging) |
| **linear** | `linear` | Progress bars, spinners, loading indicators |
| **spring** | (Framer Motion `spring`) | Interactive elements that need physical feel — use sparingly |

**Rules:**
- Entering elements: `ease-out` (they decelerate to rest)
- Exiting elements: `ease-in` (they accelerate away)
- Do not use `ease` (CSS default) — it's a slightly asymmetric ease-in-out that varies by browser.
- Avoid `bounce` easing in product UI — it reads as playful/immature unless the brand calls for it.

---

## Specific animation patterns

### Button states
```css
/* Hover lift */
.button {
  transition: transform 120ms ease-out, box-shadow 120ms ease-out;
}
.button:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
.button:active {
  transform: translateY(0);
  transition-duration: 60ms;
}
```

### Modal enter/exit
```css
/* Modal overlay */
.overlay-enter { animation: fade-in 200ms ease-out; }
.overlay-exit  { animation: fade-out 150ms ease-in; }

/* Modal panel */
.modal-enter { animation: slide-up 220ms cubic-bezier(0, 0, 0.2, 1); }
.modal-exit  { animation: slide-down 150ms cubic-bezier(0.4, 0, 1, 1); }

@keyframes slide-up {
  from { transform: translateY(12px); opacity: 0; }
  to   { transform: translateY(0);    opacity: 1; }
}
```

### Dropdown / popover
```css
.popover-enter {
  animation: scale-in 150ms cubic-bezier(0, 0, 0.2, 1);
  transform-origin: var(--radix-popover-content-transform-origin);
}

@keyframes scale-in {
  from { transform: scale(0.95); opacity: 0; }
  to   { transform: scale(1);    opacity: 1; }
}
```

### Accordion expand
```css
/* CSS-only approach */
.accordion-content {
  overflow: hidden;
  transition: height 220ms cubic-bezier(0.4, 0, 0.2, 1);
}
/* Use Radix or Headless UI for correct height animation without JS calc */
```

### Loading spinner
```css
.spinner {
  animation: spin 700ms linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}
```

### Skeleton loading shimmer
```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--skeleton-base) 25%,
    var(--skeleton-highlight) 50%,
    var(--skeleton-base) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.4s ease infinite;
}
@keyframes shimmer {
  from { background-position: 200% 0; }
  to   { background-position: -200% 0; }
}
```

### Toast notification
- Enter from bottom or top-right, `ease-out`, 220ms
- Exit to the same direction, `ease-in`, 150ms
- Auto-dismiss with `transition: opacity 150ms ease-in`

---

## `prefers-reduced-motion`

Users who set "Reduce Motion" in their OS accessibility settings must have all non-essential animation removed. This is a WCAG 2.1 success criterion (2.3.3) and an accessibility requirement.

**Implementation (CSS):**
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

**Implementation (Framer Motion):**
```tsx
import { useReducedMotion } from 'framer-motion';

function AnimatedComponent() {
  const prefersReducedMotion = useReducedMotion();
  return (
    <motion.div
      animate={{ opacity: 1, y: 0 }}
      initial={{ opacity: prefersReducedMotion ? 1 : 0, y: prefersReducedMotion ? 0 : 12 }}
      transition={{ duration: prefersReducedMotion ? 0 : 0.22 }}
    />
  );
}
```

**What to keep for reduced-motion users:**
- Instant state changes (opacity 0↔1 with 0 duration is fine)
- Crossfades that are essential (login success → dashboard)
- Non-animation feedback (color changes, icon swaps)

**What to remove:**
- Transforms (translate, scale, rotate)
- Shimmer/pulsing skeletons → replace with static gray blocks
- Page slide transitions → instant
- Parallax effects

---

## Animation that signals quality vs. animation that signals noise

| Signals quality | Signals noise |
|---|---|
| Subtle, fast hover states | Hover states that take > 200ms |
| Elements appearing from their trigger point | Unrelated entrance animations |
| Loading state that communicates progress | Looping animations on static content |
| Smooth transition between states | Jarring jump with too much motion |
| Spring physics on draggable elements | Spring bounce on a modal |
| One deliberate entrance animation per page | Every element staggered in independently |

---

## Practical rules for agents

1. **Default: no animation.** Add animation only when it serves a communication purpose.
2. **All transitions:** use the defined duration and easing scale. No random values.
3. **Entering elements:** `ease-out`. Exiting: `ease-in`. Moving within screen: `ease-in-out`.
4. **Duration:** micro 80–150ms, standard 150–250ms, large 300ms max.
5. **Always implement `prefers-reduced-motion`.** Not optional.
6. **Loading states:** skeleton shimmer for layout content, spinner for actions.
7. **Button press:** 60ms active state, `translateY(-1px)` hover, `translateY(0)` press.
8. **Do not animate:** decorative elements, background blobs, purely aesthetic flourishes.
9. **Check: does removing this animation make the UI worse?** If no, remove it.
