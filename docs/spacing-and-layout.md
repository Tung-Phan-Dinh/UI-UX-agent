# Spacing and Layout

Disciplined spacing is the single most effective lever for making a UI look polished and intentional. The difference between an amateur and a professional interface is frequently just consistent spacing applied by rule rather than by eye.

---

## The 8pt base grid

All spacing values must be multiples of 4px. Most values should be multiples of 8px. This is not arbitrary — it ensures visual rhythm and aligns to device pixel grids.

### Spacing scale

| Token | Value | Use |
|---|---|---|
| `space-0.5` | 2px | Minimum pixel gap, fine dividers |
| `space-1` | 4px | Tight icon-text gap, badge padding |
| `space-2` | 8px | Compact element padding, row gap in dense tables |
| `space-3` | 12px | Input padding (compact), tag padding |
| `space-4` | 16px | Standard component padding, card gap |
| `space-5` | 20px | Comfortable padding |
| `space-6` | 24px | Section content padding |
| `space-8` | 32px | Section gap (compact) |
| `space-10` | 40px | Section gap (standard) |
| `space-12` | 48px | Between sections |
| `space-16` | 64px | Large section break |
| `space-20` | 80px | Hero padding, major section gap |
| `space-24` | 96px | Maximum section gap |

**Rule:** `margin: 22px` is a bug. `padding: 13px` is a bug. If a value is not in this scale, it must not appear in the codebase.

---

## Component density

Define the interface density level before building any components. Do not mix densities without deliberate intent.

| Density | Padding | Gap | Use case |
|---|---|---|---|
| **Compact** | 4–8px | 4px | Admin tools, data tables, code editors, terminal-style UIs |
| **Default** | 12–16px | 8px | Standard product UI, dashboards |
| **Comfortable** | 16–24px | 12–16px | Consumer apps, onboarding flows |
| **Spacious** | 24–48px | 24px | Portfolio, landing pages, marketing |

If a dashboard card uses compact density and a modal uses comfortable density without reason, the interface reads as inconsistent.

---

## Content width constraints

Always constrain content width on large screens. Unbounded line length is a readability failure.

| Content type | Max width | Tailwind class |
|---|---|---|
| Body text / prose | 65ch (~520px) | `max-w-prose` |
| Single column form | 480–640px | `max-w-lg` to `max-w-xl` |
| Centered content column | 640–768px | `max-w-2xl` |
| Standard content area | 1024–1280px | `max-w-5xl` to `max-w-6xl` |
| Full-width layout container | 1280–1440px | `max-w-7xl` |
| Wide / data-heavy layout | 1536px+ | `max-w-screen-2xl` |

```css
/* Standard page container */
.container {
  width: 100%;
  max-width: 1280px;
  margin-inline: auto;
  padding-inline: 1.5rem; /* 24px — reduce to 1rem on mobile */
}

/* Body text container */
.prose-container {
  max-width: 65ch;
}
```

---

## Layout patterns

### Standard app layout (sidebar + main)
```
┌─────────────────────────────────────────┐
│  Header / Top nav (60–64px height)      │
├──────────────┬──────────────────────────┤
│              │                          │
│  Side nav    │    Main content area     │
│  240–280px   │    (scrollable)          │
│              │                          │
│  (fixed or   │                          │
│   sticky)    │                          │
└──────────────┴──────────────────────────┘
```

Sidebar widths:
- `240px` — standard sidebar with text labels
- `280px` — sidebar with sub-items or longer labels
- `64px` — collapsed icon-only sidebar
- `0px` (hidden) — mobile, use drawer overlay

### Card grid
Use CSS Grid with `auto-fill` or `auto-fit` for responsive card layouts. Never use fixed column counts that break at intermediate viewport sizes.

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem; /* 24px */
}

/* Denser grid */
.card-grid-compact {
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1rem; /* 16px */
}
```

### Dashboard layout
```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 1.5rem;
}

.stat-card  { grid-column: span 3; } /* 4 per row */
.chart-wide { grid-column: span 8; }
.chart-narrow { grid-column: span 4; }
.table-full { grid-column: span 12; }
```

### Two-column split (form + preview, content + sidebar)
```css
.split-layout {
  display: grid;
  grid-template-columns: 1fr 380px; /* main / fixed sidebar */
  gap: 2rem;
}

@media (max-width: 1024px) {
  .split-layout {
    grid-template-columns: 1fr;
  }
}
```

---

## Vertical rhythm

Consistent vertical spacing between sections creates a readable, organized page.

**Rules:**
1. Between top-level sections: use the same spacing value consistently (`space-16` to `space-24`).
2. Between items within a section: smaller and consistent (`space-4` to `space-8`).
3. Heading space: always more space above than below (heading "belongs" to the content below it).
4. Paragraphs: `space-4` (16px) gap between consecutive paragraphs.

```css
/* Section-level spacing */
.section + .section {
  margin-block-start: 5rem; /* 80px */
}

/* Heading attachment (more above, less below) */
.heading {
  margin-block-start: 2rem;  /* 32px above */
  margin-block-end: 0.5rem;  /* 8px below */
}
```

---

## The proximity principle in practice

Elements that are related should be visually closer than elements that are not related. This is the most commonly violated spacing rule in AI-generated UI.

**Bad:**
```
[Form label]    [Form input]    [Form label]    [Form input]    [Submit]
   ← same spacing between everything →
```

**Good:**
```
[Form label]
[Form input]

                              ← larger gap ←

[Form label]
[Form input]

                              ← even larger gap ←

                    [Cancel]  [Submit]
```

Labels belong with their inputs. Related groups belong together. Action buttons are visually separated from the content they act on.

---

## Component padding reference

| Component | Padding | Notes |
|---|---|---|
| Button (sm) | `6px 12px` | Minimum viable hit target |
| Button (default) | `10px 16px` | Standard |
| Button (lg) | `14px 24px` | Prominent CTA |
| Input (sm) | `6px 10px` | Dense forms |
| Input (default) | `8px 12px` | Standard |
| Input (lg) | `10px 16px` | Large inputs |
| Card (compact) | `16px` | Data cards, dashboards |
| Card (default) | `24px` | Standard content cards |
| Card (spacious) | `32px` | Marketing-style cards |
| Modal | `24px` (sm), `32px` (default) | Dialog content area |
| Dropdown item | `8px 12px` | |
| Badge | `2px 8px` | |
| Tooltip | `6px 10px` | |
| Toast | `12px 16px` | |
| Table cell (compact) | `8px 12px` | Dense tables |
| Table cell (default) | `12px 16px` | Standard tables |

---

## Alignment rules

1. **Left-align:** body text, form labels, input content, list items, card content.
2. **Center-align:** modal content (sometimes), hero/landing page content, error/empty state content, single-sentence callouts.
3. **Right-align:** numbers in tables (for column scanning), action buttons at the end of a row.
4. **Never:** mixed alignment on equivalent items in the same list or table column.
5. **Vertical alignment:** icon-to-text pairs must be `align-items: center`.
6. **Grid snap:** use a grid overlay to verify elements align. "Close enough" is wrong.

---

## Practical rules for agents

1. Every spacing value must be a token from the defined scale. No exceptions.
2. Set density level before building. Do not mix densities without a clear reason.
3. All page containers get `max-width` + `margin: auto` + horizontal padding.
4. Prose/body text gets `max-w-prose` (65ch).
5. Card grids: always use `auto-fill minmax(Npx, 1fr)` — never fixed column counts.
6. Section headers: more space above than below, always.
7. Related content: close together. Unrelated content: larger gap.
8. After building: scan for magic numbers. Every one is a bug.
