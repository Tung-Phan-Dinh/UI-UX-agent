# Visual Hierarchy

Visual hierarchy is the system that controls where users look first, second, and third on a screen. Without deliberate hierarchy, every element competes equally for attention — users are overwhelmed and miss critical content.

---

## The four tools of hierarchy

These four properties, used in combination, control visual priority.

### 1. Size
- Larger elements attract attention first.
- The ratio must be meaningful. 20px vs 18px reads as "same level." 24px vs 14px reads as "different level."
- Recommended minimum ratio between adjacent hierarchy levels: 1.4× (e.g., 24px heading above 17px subheading).
- Do not create a heading that is only 2–4px larger than its adjacent body text.

### 2. Weight
- Bold text is read before regular-weight text at the same size and color.
- Bold is meaningful only when it contrasts with surrounding non-bold text.
- If 80% of text is bold, nothing is bold. Reserve weight for genuinely important content.
- Always pair heavier weight with heading text and lighter weight with body text at the same hierarchy level.

### 3. Contrast
- High-contrast elements (near-black on white, pure white on dark) are read first.
- Secondary content uses medium contrast (slate-600 on white, slate-400 on dark).
- Metadata uses low contrast (slate-400 on white) — signals "less important."
- Critical information must always be high-contrast. Never use low-contrast text for errors, prices, statuses, or primary labels.

### 4. Space (proximity and whitespace)
- Elements with more surrounding space read as more important.
- Elements close together read as related.
- The space above a heading should be larger than the space below it — this "attaches" the heading to the content below it and separates it from the content above.
- Crowding all elements at the same spacing reduces the visual importance of everything equally.

---

## Reading patterns

Understanding how users scan pages enables correct content placement.

### F-Pattern (content-dense pages)
Used on news feeds, article lists, search results, documentation.
```
→→→→→→→→→→→→→→→→
↓
→→→→→→→→→
↓
→
↓
→
```
- Most important content: **top-left**
- Right edge and bottom content receive minimal attention
- Labels and primary information should be left-aligned
- Navigation, primary CTAs, and key data: left side or top

### Z-Pattern (sparse, focused pages)
Used on landing pages, login screens, cards, confirmation dialogs.
```
→→→→→→→→→→→→→→
              ↙
    ←←←←←←←
  ↙
→→→→→→→→→→→→→→
```
- Top-left → top-right → bottom-left → bottom-right
- Primary CTA placement: **bottom-right** of the Z endpoint
- Hero sections, pricing cards, and confirmation dialogs follow this pattern well

### Implications for common layouts
- Dashboard cards: most critical metric top-left of each card
- Tables: primary column left-aligned, actions right-aligned
- Hero sections: headline top-left, CTA bottom-right of the hero
- Forms: labels above inputs (not beside), submit at bottom of form flow

---

## Hierarchy levels

Define exactly **three functional levels** of visual hierarchy for most interfaces. More levels usually indicate an information architecture problem, not a design solution.

| Level | Role | Visual characteristics |
|---|---|---|
| **Primary** | Page title, hero, main CTA | Largest size, heaviest weight, highest contrast, most surrounding space |
| **Secondary** | Section headers, key data, sub-CTAs | Clearly smaller than primary, still noticeably larger than body |
| **Body** | Main content, form labels, descriptions | Base size (16px), normal weight, comfortable contrast |
| **Metadata** | Timestamps, IDs, counts, captions | Smaller size, reduced contrast — never for critical information |

Metadata is not a hierarchy level — it is supplementary. Critical information should never live at metadata contrast or size.

---

## Creating hierarchy without color

Color should reinforce hierarchy, not create it. A hierarchy that relies on color alone fails for colorblind users and in low-contrast environments.

**Hierarchy-first checklist:**
1. Does size alone communicate the priority order?
2. Does weight alone communicate the priority order?
3. Does whitespace alone communicate the groupings?

If yes to all three, adding color enhances rather than defines hierarchy. If no, the hierarchy is broken regardless of color choices.

---

## Common hierarchy failures and fixes

| Failure | Symptom | Fix |
|---|---|---|
| **Flat hierarchy** | Everything same size and weight | Add at least 1.4× size contrast between levels |
| **Bold spam** | Most text is bold or colored | Reserve emphasis for genuinely critical content only |
| **Buried CTA** | Primary button blends into the page | Solid fill, higher contrast, more surrounding space |
| **Symmetric sections** | All sections have same visual weight | Give priority sections larger headings, more top space |
| **Overcrowding** | Too many elements compete for attention | Cut, collapse, or move to progressive disclosure |
| **Color-only hierarchy** | Red/blue used to indicate importance | Use size and weight first; color reinforces, never alone |
| **Equal spacing everywhere** | No grouping signals between related content | Increase spacing between groups, reduce within groups |
| **Ambiguous heading size** | Heading only 2px larger than body text | Enforce minimum 1.4× ratio between adjacent levels |

---

## Practical verification

**The 3-second test:** After implementing a screen, look at it for 3 seconds. Can you identify the primary purpose, primary action, and most important content in that time? If not, hierarchy has failed.

**The squint test:** Squint until the content is blurred. The visual weight map should still show the correct priority order — important things should appear visually heavier/brighter.

**The greyscale test:** Convert the screenshot to greyscale. Does the hierarchy still hold? If not, the hierarchy depends on color alone.

---

## Rules for agents

1. Before building a screen: identify the single most important element. It gets the largest size, heaviest weight, and most whitespace.
2. Never allow three adjacent elements to have the same visual weight, size, and contrast.
3. Heading space: more above than below — always.
4. Body text: left-aligned, max 65–75ch width.
5. CTAs: if primary, use filled button with the highest visual weight on the page.
6. After implementing: apply the 3-second test. If it fails, revise before calling done.
