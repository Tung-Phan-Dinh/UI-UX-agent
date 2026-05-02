# Component Specification Template

Use this template to specify a component before building it. Fill out before writing any implementation code.

---

## Component: [ComponentName]

**Type:** [Atom / Molecule / Organism / Layout / Page]

**Design system source:** [shadcn/ui [ComponentName] / Radix [name] / Custom — built from scratch]

**Purpose:** [One sentence — what user problem does this solve?]

**Used on:** [Screen 1, Screen 2, ...]

---

## When to use / not use

| Use | Do not use |
|---|---|
| [correct use case] | [incorrect use case] |
| | |

---

## Props

```typescript
interface [ComponentName]Props {
  // Required props
  children: React.ReactNode;  // Description
  
  // Variants
  variant?: 'default' | 'secondary' | 'destructive' | 'ghost';
  size?: 'sm' | 'default' | 'lg';
  
  // State
  isLoading?: boolean;
  disabled?: boolean;
  
  // Events
  onClick?: () => void;
  
  // Style extension
  className?: string;
  
  // ARIA
  'aria-label'?: string;
}
```

**Props table:**

| Prop | Type | Default | Required | Description |
|---|---|---|---|---|
| `children` | `ReactNode` | — | Yes | |
| `variant` | `'default' \| 'secondary' \| 'destructive' \| 'ghost'` | `'default'` | No | |
| `size` | `'sm' \| 'default' \| 'lg'` | `'default'` | No | |
| `isLoading` | `boolean` | `false` | No | |
| `disabled` | `boolean` | `false` | No | |

---

## Visual variants

| Variant | When to use | Visual treatment |
|---|---|---|
| `default` | Primary actions | [description] |
| `secondary` | Secondary actions | [description] |
| `destructive` | Dangerous/irreversible actions | Red + strong contrast |
| `ghost` | Tertiary, low-emphasis actions | No background, subtle hover |

| Size | Dimensions | Font size | Use |
|---|---|---|---|
| `sm` | H: 32px, px: 12px | 12px | Compact contexts |
| `default` | H: 40px, px: 16px | 14px | Standard use |
| `lg` | H: 48px, px: 24px | 16px | Primary CTAs |

---

## States

| State | Trigger | Visual treatment |
|---|---|---|
| Default | Resting | [describe] |
| Hover | Mouse over | [describe — transition duration and property] |
| Focus | Keyboard focus | Focus ring: 2px accent, 2px offset |
| Active | During click/tap | Slight scale down or translate |
| Disabled | `disabled={true}` | opacity-50, cursor-not-allowed |
| Loading | `isLoading={true}` | Spinner + text, button disabled |

---

## Accessibility

**ARIA role:** `button` (native — no override needed)

**Required attributes:**
- When icon-only: `aria-label` required
- When loading: `aria-busy="true"`
- When disabled: `disabled` or `aria-disabled="true"`

**Keyboard behavior:**
- `Enter` — activates
- `Space` — activates

**Focus management:**
- Receives focus via tab
- No special focus management needed

---

## Responsive behavior

- [ ] Component changes at mobile sizes
  - Changes: [describe]
- [x] Component is same at all sizes

---

## Implementation checklist

- [ ] TypeScript interface defined and exported
- [ ] All variants implemented
- [ ] All states implemented
- [ ] Accessibility attributes applied
- [ ] Tailwind tokens only (no hardcoded values)
- [ ] Tested in Storybook or browser
- [ ] Dark mode tested

---

## Do / Don't

**Do:**
```tsx
<Button variant="default" size="lg" onClick={handleCreate}>
  Create project
</Button>

<Button variant="destructive" onClick={handleDelete}>
  Delete account
</Button>
```

**Don't:**
```tsx
// Don't use loading without disabling
<Button isLoading={true} onClick={handleSave}>
  Save  {/* still clickable — wrong */}
</Button>

// Don't invent styles outside variant system
<Button className="bg-purple-600 text-white">  {/* breaks consistency */}
  Custom
</Button>
```

---

## Related components

- **[RelatedComponent]:** [when to use that instead]
- **[RelatedComponent]:** [how they compose]
