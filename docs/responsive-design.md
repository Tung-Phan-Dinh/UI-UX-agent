# Responsive Design

Responsive design is a design problem that must be solved before implementation begins. Adding `@media` queries after the fact is not responsive design — it is triage. A responsive plan specifies how layouts, navigation, content, and interactions change at each breakpoint.

---

## Breakpoint system

Standard breakpoints (Tailwind CSS defaults — use these unless there is a specific reason not to):

| Prefix | Min width | Typical device context |
|---|---|---|
| *(none)* | 0px | Mobile portrait |
| `sm` | 640px | Mobile landscape / small tablet |
| `md` | 768px | Tablet |
| `lg` | 1024px | Tablet landscape / small laptop |
| `xl` | 1280px | Laptop / desktop |
| `2xl` | 1536px | Large desktop |

**Mobile-first:** Write base styles for mobile, then override for larger screens. This is not just convention — it produces smaller CSS and forces the design to work on the most constrained context first.

```css
/* Mobile-first */
.container {
  padding: 1rem;         /* mobile */
}
@media (min-width: 768px) {
  .container {
    padding: 1.5rem;     /* tablet+ */
  }
}
@media (min-width: 1280px) {
  .container {
    padding: 2rem;       /* desktop */
  }
}

/* Tailwind equivalent */
<div class="p-4 md:p-6 xl:p-8">
```

---

## What changes at each breakpoint

Plan this before writing code.

### Mobile (< 640px)
- Single column layout
- Navigation: hamburger menu, bottom nav, or full-screen drawer
- Sidebar: hidden; accessible via drawer or separate screen
- Typography: slightly smaller headings; body stays 16px
- Touch targets: 44×44px minimum
- Horizontal scroll: never (unless intentional carousel)
- Tables: collapsed to cards or horizontal scroll with sticky first column
- Modals: full-screen or bottom sheet

### Tablet (640px–1024px)
- 1–2 column layout
- Navigation: may show icon sidebar or collapsed navigation
- Cards: 2-column grid
- Sidebars: may collapse to icon-only
- Typography: medium heading sizes

### Desktop (1024px+)
- Full layout: sidebar + main content
- Multi-column grids (3–4 columns for cards)
- All navigation visible
- Full typography scale

---

## Navigation patterns by screen size

### Desktop: persistent sidebar
```
┌──────┬─────────────────────┐
│ Nav  │   Content           │
│ 240px│                     │
└──────┴─────────────────────┘
```

### Tablet: collapsible sidebar (icon-only)
```
┌────┬──────────────────────┐
│ N  │   Content            │
│ 64px│                     │
└────┴──────────────────────┘
```

### Mobile: drawer overlay
```
┌─────────────────────────┐
│ ☰  Header               │
├─────────────────────────┤
│                         │
│   Content               │
│                         │
└─────────────────────────┘

When ☰ tapped:
┌────────────────┬────────┐
│  Nav drawer    │ Overlay│
│  (full height) │ dimmed │
└────────────────┴────────┘
```

### Mobile alternative: bottom navigation bar
```
┌─────────────────────────┐
│   Content               │
│                         │
├─────────────────────────┤
│ Home │ Search │ Profile │
└─────────────────────────┘
```

Bottom nav is preferred for apps with 3–5 primary navigation destinations. Max 5 items.

---

## Layout transformation rules

### Sidebar + content → stacked
```css
.layout {
  display: flex;
  flex-direction: column;    /* mobile: stacked */
}
@media (min-width: 1024px) {
  .layout {
    flex-direction: row;     /* desktop: side-by-side */
  }
}
```

### Card grid → single column
```css
.card-grid {
  grid-template-columns: 1fr;   /* mobile: single column */
}
@media (min-width: 640px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Or use auto-fill for more flexibility */
.card-grid {
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
}
```

### Table → card list (on mobile)
For data tables on mobile, convert to card-per-row layout:
```tsx
// Desktop: <table> with full columns
// Mobile: each row becomes a card with label: value pairs
function ResponsiveTable({ rows }) {
  return (
    <>
      {/* Desktop table */}
      <table className="hidden md:table">...</table>
      {/* Mobile cards */}
      <div className="md:hidden space-y-4">
        {rows.map(row => (
          <div key={row.id} className="card">
            <div><span className="label">Name</span>{row.name}</div>
            <div><span className="label">Status</span>{row.status}</div>
            ...
          </div>
        ))}
      </div>
    </>
  );
}
```

---

## Typography at breakpoints

```css
/* Base (mobile) */
.hero-heading { font-size: 1.875rem; } /* 30px */
.page-heading  { font-size: 1.5rem; }  /* 24px */
.section-heading { font-size: 1.25rem; } /* 20px */

/* Tablet */
@media (min-width: 768px) {
  .hero-heading { font-size: 2.25rem; } /* 36px */
  .page-heading  { font-size: 1.875rem; } /* 30px */
  .section-heading { font-size: 1.5rem; } /* 24px */
}

/* Desktop */
@media (min-width: 1280px) {
  .hero-heading { font-size: 3rem; }    /* 48px */
  .page-heading  { font-size: 2.25rem; } /* 36px */
  .section-heading { font-size: 1.875rem; } /* 30px */
}

/* Body text: always 16px minimum */
```

---

## Spacing at breakpoints

Horizontal padding on page containers should decrease on smaller screens:

```css
.container {
  padding-inline: 1rem;    /* 16px mobile */
}
@media (min-width: 640px) {
  .container {
    padding-inline: 1.5rem; /* 24px tablet */
  }
}
@media (min-width: 1280px) {
  .container {
    padding-inline: 2rem;   /* 32px desktop */
  }
}
```

---

## Images and media

```css
/* Responsive images — never overflow their container */
img {
  max-width: 100%;
  height: auto;
}

/* Responsive video */
.video-wrapper {
  position: relative;
  padding-top: 56.25%; /* 16:9 */
}
.video-wrapper iframe,
.video-wrapper video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
```

---

## Hidden/visible by breakpoint

Use hide/show strategically to prioritize content:

```html
<!-- Hide on mobile, show on desktop -->
<aside class="hidden lg:block">Sidebar content</aside>

<!-- Show on mobile only -->
<div class="lg:hidden">Mobile-specific CTA</div>

<!-- Replace: different layout component at different sizes -->
<DesktopNav class="hidden md:flex" />
<MobileMenuButton class="md:hidden" />
```

**Rules:**
- Hidden content is still rendered and accessible to screen readers by default — use `aria-hidden` or `display: none` when content is semantically irrelevant at that size.
- Do not hide primary navigation on mobile without providing an alternative.
- Do not hide the primary CTA on any breakpoint.

---

## Testing responsive behavior

1. **Browser DevTools responsive mode:** Check at 375px, 428px (common phones), 768px, 1024px, 1280px.
2. **Real device test:** iOS Safari and Android Chrome frequently behave differently from DevTools emulation.
3. **Keyboard test on mobile viewport:** Tab order and focus visibility must still work.
4. **Content overflow check:** Rotate to landscape on mobile; confirm nothing overflows horizontally.
5. **Image/video check:** Confirm all media scales correctly.

---

## Practical rules for agents

1. Write mobile styles first (no media query wrapper), then override for larger screens.
2. Every screen must have a defined navigation pattern for mobile before building.
3. Tables on mobile: use a card/row pattern, not horizontal scroll with no affordance.
4. Body text never shrinks below 16px on any breakpoint.
5. The primary CTA must be visible and reachable on every breakpoint without scrolling (on single-focus screens).
6. Touch targets: 44×44px minimum on all screen sizes.
7. Test all breakpoints: 375px, 768px, 1024px, 1280px minimum.
8. Never use `!important` to override responsive styles — it signals a broken architecture.
