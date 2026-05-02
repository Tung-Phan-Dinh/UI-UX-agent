# Typography System

Typography is the primary information vehicle in most interfaces. Good typography is invisible — users read without friction. Bad typography is visible in the worst way: content feels dense, hard to scan, or incoherent. An AI agent implementing UI must apply a consistent typography system, not ad-hoc font values.

---

## Type scale

Most interfaces need 4–6 distinct type sizes. More than 6 is almost always a symptom of missing architecture.

### Standard scale (Tailwind-compatible)

| Token | Size | Line height | Typical use |
|---|---|---|---|
| `text-xs` | 12px | 1.5 | Badge text, captions, metadata |
| `text-sm` | 14px | 1.5 | Secondary body, form labels, nav items, tooltips |
| `text-base` | 16px | 1.5–1.6 | **Primary body text** — never go smaller |
| `text-lg` | 18px | 1.4 | Lead paragraph, large card body |
| `text-xl` | 20px | 1.3 | Card headings, small section titles |
| `text-2xl` | 24px | 1.25 | Section headings |
| `text-3xl` | 30px | 1.2 | Page headings |
| `text-4xl` | 36px | 1.15 | Major page titles |
| `text-5xl` | 48px | 1.1 | Hero headings (landing pages, portfolios) |
| `text-6xl` | 60px | 1.05 | Display-only hero text |

**Rules:**
- Never introduce a font size that falls between these tokens (e.g., 22px, 26px).
- Body text must be 16px minimum on all screen sizes.
- Display text (5xl+) is for landing pages and portfolios only, not product UI.

---

## Font weight

| Token | Weight | Use |
|---|---|---|
| `font-normal` | 400 | Body text, descriptions |
| `font-medium` | 500 | Labels, secondary emphasis, active nav |
| `font-semibold` | 600 | Card titles, section headers, UI labels |
| `font-bold` | 700 | Page headings, primary emphasis |
| `font-extrabold` | 800 | Display headings, hero (use sparingly) |

**Rules:**
- Use a maximum of 3 weight steps in a single interface context.
- Pair heavier weight with larger text at the same hierarchy level.
- If a font only has 400 and 700, do not compensate by over-bolding.
- Variable fonts (e.g., Inter, Geist) give fine-grained weight control — use them.

---

## Line height (leading)

Line height is among the most impactful and most neglected typography property. Default browser line height (1.2) is correct for headings, wrong for body text.

| Context | Ratio | Tailwind | Notes |
|---|---|---|---|
| Display headings (48px+) | 1.0–1.05 | `leading-none` | Tighter = more impactful |
| Section headings (24–36px) | 1.1–1.25 | `leading-tight` to `leading-snug` | |
| UI labels / buttons | 1.2–1.3 | `leading-tight` | Not meant for reading |
| Body text | 1.5–1.6 | `leading-relaxed` | Always use for paragraph text |
| Long-form / articles | 1.65–1.75 | `leading-loose` | Extra breathing room |

**Never use the default browser line height (1.2) for body text.** It creates dense, hard-to-read paragraphs.

---

## Letter spacing (tracking)

| Context | Value | Tailwind | Notes |
|---|---|---|---|
| Display headings (large) | −0.03em to −0.05em | `tracking-tighter` | Tighter at large sizes |
| Section headings | −0.01em to 0 | `tracking-tight` | Slight tightening |
| Body text | 0 | `tracking-normal` | Never adjust |
| All-caps labels / badges | +0.05em to +0.1em | `tracking-wide` | Required for legibility |

**Rules:**
- Wide tracking (+) on body text is a readability failure.
- Tight tracking (−) is only appropriate on large headings.
- All-caps text requires wide tracking — default tracking makes all-caps text difficult to read.

---

## Line length (measure)

Optimal reading line length: **60–75 characters** including spaces.

- Short lines (< 45ch): choppy rhythm, tiring to read
- Optimal (60–75ch): comfortable scanning pace
- Long lines (> 80ch): eye loses track of line start, reading fatigue

**Implementation:**
```css
/* Apply to prose containers, not the entire layout */
.prose { max-width: 65ch; }

/* Tailwind */
<div class="max-w-prose"> ... </div>  /* 65ch */
<div class="max-w-2xl"> ... </div>    /* 672px — use for slightly wider body */
```

Apply `max-w-prose` to article content, form descriptions, and long labels. Do not apply it to layout containers.

---

## Font selection

### Single-font stacks (recommended for most interfaces)

| Font | Character | Best for |
|---|---|---|
| **Inter** | Neutral, geometric, highly legible | SaaS, dashboards, product UI |
| **Geist** | Clean, modern, slight personality | Developer tools, technical products |
| **DM Sans** | Friendly, slightly rounded | Consumer apps, onboarding |
| **Plus Jakarta Sans** | Distinctive, modern | SaaS, design-forward products |
| **Outfit** | Geometric, minimal | Landing pages, portfolios |
| **Manrope** | Technical yet readable | Developer-facing products |

### Font pairing rules (if using two fonts)
1. Pair typefaces with strong visual contrast — geometric sans + humanist sans, serif + sans.
2. Never pair two fonts from the same sub-category (two geometrics, two transitional serifs).
3. Never use more than 2 typefaces in a product interface. Exceptions exist in explicitly branded design systems.
4. The "display" font (headings) should be the distinctive one; the "text" font (body) should be neutral.

### System font stack (zero loading cost)
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue',
             Arial, sans-serif;
```
Use when performance is critical or when the product should feel "native" to the OS.

---

## Responsive typography

**Body text:** Keep at 16px base on all screen sizes. Scaling below 16px on mobile is a readability failure.

**Heading text:** Scale down at smaller breakpoints.

### Heading scale by breakpoint (example)
| Heading | Mobile | Tablet | Desktop |
|---|---|---|---|
| Page title (h1) | `text-2xl` (24px) | `text-3xl` (30px) | `text-4xl` (36px) |
| Hero heading | `text-3xl` (30px) | `text-4xl` (36px) | `text-5xl` (48px) |
| Section heading (h2) | `text-xl` (20px) | `text-2xl` (24px) | `text-2xl` (24px) |

### Fluid typography (for headings only)
```css
font-size: clamp(1.875rem, 4vw + 0.5rem, 3rem);
/* 30px → scales with viewport → 48px */
```

Use `clamp()` for display/hero headings when you want smooth scaling without breakpoint jumps. Not appropriate for body text.

---

## Semantic markup

Typography should map to correct HTML semantics:

| Visual | HTML |
|---|---|
| Page title | `<h1>` |
| Section heading | `<h2>` |
| Sub-section heading | `<h3>` |
| Card title | `<h3>` or `<h4>` depending on context |
| Body paragraph | `<p>` |
| Inline emphasis | `<strong>` (weight) or `<em>` (italic meaning) |
| Supplementary info | `<small>` |

Do not choose heading levels by visual size — choose by document outline position. Adjust size with CSS, not by using a lower heading level to get a smaller size.

---

## Practical rules for agents

1. **Set the font scale before building any component.** Commit to it. Do not introduce ad-hoc sizes.
2. **Body text:** 16px, line-height 1.5–1.6, max-width 65ch.
3. **Headings:** Apply negative tracking at 24px+. Apply tight line height.
4. **Bold:** Reserve for headings and genuine emphasis. If more than 20% of text is bold, something is wrong.
5. **Wide tracking (+):** All-caps labels only. Never on body text.
6. **One or two fonts maximum.** Usually one is enough.
7. **Never set custom font sizes outside the defined scale.** Pick the nearest token.
8. **All-caps labels always need `tracking-wide`** — default tracking makes them illegible.
