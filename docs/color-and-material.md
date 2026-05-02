# Color and Material

Color communicates meaning, establishes hierarchy, and defines the visual identity of an interface. The goal is not to look colorful — it is to communicate clearly and consistently. Most color problems in AI-generated UI come from ad-hoc value usage rather than a missing understanding of color theory.

---

## Color system architecture

Build color in three layers. Components consume layer 2. Layer 1 is never used directly in components.

### Layer 1: Primitive tokens
Raw color values. Full palette. Named by color and shade level.
```css
--color-slate-50: #f8fafc;
--color-slate-100: #f1f5f9;
/* ... */
--color-slate-900: #0f172a;
--color-slate-950: #020617;
--color-blue-500: #3b82f6;
--color-blue-600: #2563eb;
/* etc. */
```

### Layer 2: Semantic tokens
Purpose-named values referencing primitives. These are what components consume.
```css
/* Light mode */
--bg-primary: var(--color-slate-50);
--bg-secondary: var(--color-slate-100);
--bg-elevated: #ffffff;
--text-primary: var(--color-slate-900);
--text-secondary: var(--color-slate-600);
--text-muted: var(--color-slate-400);
--border-default: var(--color-slate-200);
--border-strong: var(--color-slate-300);
--accent: var(--color-blue-600);
--accent-hover: var(--color-blue-700);
--accent-subtle: var(--color-blue-50);
--destructive: var(--color-red-600);
--destructive-subtle: var(--color-red-50);
--success: var(--color-green-600);
--success-subtle: var(--color-green-50);
--warning: var(--color-amber-600);
--warning-subtle: var(--color-amber-50);
```

### Layer 3: Component tokens (optional for larger systems)
```css
--button-primary-bg: var(--accent);
--button-primary-text: #ffffff;
--button-primary-hover-bg: var(--accent-hover);
--input-border: var(--border-default);
--input-focus-ring: var(--accent);
```

**Rule:** If a component uses a color that isn't in the semantic token layer, that is a missing token — add it to the system, do not hardcode the value.

---

## Contrast requirements (WCAG 2.1 AA)

| Element type | Minimum contrast ratio |
|---|---|
| Normal text (< 18pt regular or < 14pt bold) | **4.5:1** |
| Large text (≥ 18pt regular or ≥ 14pt bold) | **3:1** |
| UI components (button borders, input borders, focus rings) | **3:1** against adjacent color |
| Graphical elements (chart lines, icons) | **3:1** |
| Disabled elements | No minimum (but must appear visually distinct) |
| Decorative graphics | No requirement |

### Practical baseline values (light mode, white background)

| Hex | Contrast on white | Use |
|---|---|---|
| `#1a1a1a` | ~17:1 | Primary text |
| `#3d3d3d` | ~10:1 | Strong secondary text |
| `#595959` | ~7:1 | Standard secondary text |
| `#737373` | ~4.7:1 | Minimum for body text |
| `#767676` | ~4.5:1 | Minimum WCAG AA — absolute floor |
| `#8f8f8f` | ~3:1 | Minimum for large text only |
| `#b0b0b0` | ~1.9:1 | Decorative only — never for text |

**Verification tool:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) or browser DevTools inspector.

---

## The accent color rule

Most interfaces need **exactly one accent color** for interactive elements. Additional colors are semantic (error, success, warning) — not additional accent variants.

**Accent is used for:**
- Primary buttons and CTAs
- Text links
- Focus rings / focus indicators
- Active navigation states
- Selected states (checkboxes, radio buttons, toggle-on)

**What accent is NOT used for:**
- Decorative backgrounds
- Card borders
- Section dividers
- Marketing sections in product UI

**Common failure:** 4 different "accent" colors used across an interface — blue buttons, teal links, green badges, orange highlights. This fragments attention and destroys the hierarchy signal.

---

## Semantic status colors

Always use these semantic assignments. Do not use brand accent colors for system states.

| Semantic | Standard hue | Use case |
|---|---|---|
| **Destructive** | Red (600 light / 400 dark) | Delete, remove, irreversible action |
| **Success** | Green (600 light / 400 dark) | Completed, confirmed, positive status |
| **Warning** | Amber (600 light / 400 dark) | Needs attention, approaching limit, incomplete |
| **Info** | Blue (600 light / 400 dark) — lighter than accent | Informational, neutral status |
| **Neutral** | Slate / Gray | Secondary, disabled, metadata |

**Rule:** Color is never the only indicator of status. Always pair color with an icon, label, or text — for colorblind accessibility.

---

## Dark mode

Dark mode is not color inversion. It is a separate surface hierarchy system.

### Core principles

1. **Never use pure black (`#000000`) for backgrounds.** Use dark grays with slight hue.
2. **Never use pure white (`#ffffff`) for primary text in dark mode.** Use near-white.
3. **Shadows do not work in dark mode** — use subtle border and lightness variations for elevation.
4. **Saturated colors (vibrant red, blue, green) often appear too bright in dark mode** — desaturate or lighten slightly.

### Recommended dark surface palette
```css
--bg-primary:   hsl(240, 5%, 7%);   /* #0f0f12 — base background */
--bg-secondary: hsl(240, 4%, 10%);  /* #181820 — sidebar, secondary panel */
--bg-elevated:  hsl(240, 4%, 13%);  /* #1f1f28 — cards, raised surfaces */
--bg-overlay:   hsl(240, 4%, 17%);  /* #282836 — modals, higher elevation */

--text-primary:   hsl(240, 5%, 96%); /* #f3f3f6 — primary text */
--text-secondary: hsl(240, 4%, 64%); /* #a0a0aa — secondary text */
--text-muted:     hsl(240, 3%, 44%); /* #6f6f77 — labels, metadata */

--border-default: hsl(240, 4%, 18%); /* #2a2a34 — standard borders */
```

### Dark mode elevation (borders replace shadows)
```css
/* Instead of box-shadow in dark mode, use: */
.card {
  border: 1px solid var(--border-default);
  background: var(--bg-elevated);
}
.modal {
  border: 1px solid var(--border-strong);
  background: var(--bg-overlay);
}
```

---

## Gradient rules

Most AI-generated gradients look cheap. Use them with extreme restraint.

### When gradients work
- Hero sections with intentional brand identity (subtle, dark-to-dark)
- Background texture at low opacity
- Icon/avatar background fills

### When gradients fail
- Card backgrounds competing with content for attention
- Button fills (almost always looks dated)
- Multi-color rainbows across UI elements
- Gradients that reduce text contrast

### Safe gradient formula
```css
/* Subtle hero background */
background: linear-gradient(
  135deg,
  hsl(225, 30%, 8%) 0%,
  hsl(245, 20%, 6%) 100%
);

/* Safe mesh-gradient-style bg (dark mode) */
background:
  radial-gradient(ellipse 60% 40% at 70% 20%, hsla(220, 70%, 20%, 0.4) 0%, transparent 100%),
  radial-gradient(ellipse 50% 50% at 20% 80%, hsla(270, 50%, 15%, 0.3) 0%, transparent 100%),
  hsl(225, 25%, 7%);
```

---

## Shadow and elevation

Use a defined shadow scale. Never create per-component shadow values.

```css
--shadow-xs:  0 1px 2px 0 rgb(0 0 0 / 0.05);
--shadow-sm:  0 1px 3px 0 rgb(0 0 0 / 0.10), 0 1px 2px -1px rgb(0 0 0 / 0.06);
--shadow-md:  0 4px 6px -1px rgb(0 0 0 / 0.10), 0 2px 4px -2px rgb(0 0 0 / 0.06);
--shadow-lg:  0 10px 15px -3px rgb(0 0 0 / 0.10), 0 4px 6px -4px rgb(0 0 0 / 0.06);
--shadow-xl:  0 20px 25px -5px rgb(0 0 0 / 0.10), 0 8px 10px -6px rgb(0 0 0 / 0.06);
--shadow-2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
```

| Shadow | Use |
|---|---|
| `xs` | Subtle card lift, input fields |
| `sm` | Cards, buttons (optional) |
| `md` | Dropdowns, popovers |
| `lg` | Modals, drawer overlays |
| `xl` | High-priority modal, floating panels |
| `2xl` | Hero sections, fullscreen overlays |

---

## Common color mistakes

| Mistake | Why it fails |
|---|---|
| 5+ accent colors | Fragments attention, destroys hierarchy signal |
| Text contrast below 4.5:1 | Accessibility failure; also genuinely hard to read |
| Pure `#000000` backgrounds | Harsh, unnatural; slight hue (slate, zinc) reads better |
| Pure `#ffffff` text on dark | Too stark; near-white (95–97% lightness) reads more comfortably |
| Color-only status indicators | Fails for colorblind users |
| Gradient buttons | Usually looks dated or cheap |
| Mixing neutral hue families | Cool gray + warm gray creates muddy inconsistency |
| Brand color repurposed as destructive | Semantic confusion; users learn red = danger — break this at cost |
| Saturated color on dark mode unchanged from light | Appears too vivid, harsh in low-light context |
