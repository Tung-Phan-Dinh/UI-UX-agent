# Component Thinking

Component architecture determines how consistently a UI can be built, how well it can be maintained, and how effectively design intent is preserved across a product. Poor component architecture leads to inconsistent UI, duplicated code, and design drift.

---

## Core principle: reuse before creating

Before creating a new component, verify:
1. Does the design system have a component that does this?
2. Can an existing component be composed to achieve this?
3. Can an existing component be extended via props/variants?

Only build a new component when none of these are possible.

---

## When to use existing system vs. build custom

| Use existing system | Build custom |
|---|---|
| Button, input, select, checkbox, radio, switch, slider | Product-specific complex widget |
| Modal, dialog, drawer, popover, tooltip | Highly specialized interaction |
| Tabs, accordion, dropdown menu | Unique domain-specific component |
| Toast / notification | Brand-specific visual treatment |
| Badge, tag, chip | Insufficient because of product specifics |
| Data table | Performance requirements beyond library |

**Rule:** Never build a custom button. The only reason to build a custom button is that you are building the design system itself.

---

## Atomic design as a mental model

Use atomic design as a thinking framework, not a rigid folder structure.

| Level | Description | Examples |
|---|---|---|
| **Tokens** | Raw design values | Colors, spacing, type scale, shadows, radii |
| **Atoms** | Single-purpose, unstyled or lightly styled | Button, Input, Label, Badge, Icon, Divider |
| **Molecules** | Combination of atoms with single responsibility | Form field (label + input + error), Search bar (input + button), Card header |
| **Organisms** | Complex UI blocks with business meaning | Navigation, Data table, Product card, Settings form |
| **Templates** | Page-level layout without real content | Dashboard layout, Settings layout |
| **Pages** | Templates with real data | Actual dashboard screen |

The value of this model is in clarifying **responsibility boundaries** — not in dictating folder structure.

---

## Component API design

A well-designed component API is:
- **Consistent** — follows the same conventions as other components in the system
- **Composable** — works well with other components
- **Minimal** — exposes only what callers need to control
- **Predictable** — props do what their names suggest

### Variant pattern
Use a `variant` prop for semantic variations:
```tsx
type ButtonVariant = 'default' | 'secondary' | 'destructive' | 'ghost' | 'link';
type ButtonSize = 'sm' | 'default' | 'lg' | 'icon';

interface ButtonProps {
  variant?: ButtonVariant;
  size?: ButtonSize;
  isLoading?: boolean;
  leftIcon?: ReactNode;
  rightIcon?: ReactNode;
  children: ReactNode;
}
```

### Avoid boolean prop explosion
```tsx
/* Bad — booleans for every variant */
<Button primary large rounded disabled loading />

/* Good — enum variants */
<Button variant="default" size="lg" isLoading />
```

### Slot / composition pattern (Radix UI style)
For flexible composition without prop drilling:
```tsx
<Card>
  <CardHeader>
    <CardTitle>Team Members</CardTitle>
    <CardDescription>Manage your team.</CardDescription>
  </CardHeader>
  <CardContent>...</CardContent>
  <CardFooter>
    <Button>Add member</Button>
  </CardFooter>
</Card>
```

Each subcomponent is independently customizable. The parent is not responsible for every possible layout.

### Polymorphic components
When a component's tag should change:
```tsx
/* asChild pattern (Radix) */
<Button asChild>
  <a href="/dashboard">Dashboard</a>
</Button>

/* or `as` prop pattern */
<Text as="h1">Page title</Text>
<Text as="p">Body text</Text>
```

---

## Component states as props

Every interactive component must expose all relevant states:

```tsx
interface InputProps {
  value: string;
  onChange: (value: string) => void;
  error?: string;        // Error state + message
  disabled?: boolean;    // Disabled state
  readOnly?: boolean;    // Read-only state
  isLoading?: boolean;   // Loading state (async validation, etc.)
  required?: boolean;    // Required state (visual + ARIA)
  hint?: string;         // Hint text (not error)
  label: string;         // Associated label
}
```

---

## Component boundaries

### Single responsibility
Each component does one thing. If a component requires 15 props, it is probably multiple components.

### Business logic vs. presentation
Separate data-fetching and business logic from rendering:
```tsx
/* Container (data) */
function UserProfilePage() {
  const { user, isLoading, error } = useUser(id);
  return <UserProfile user={user} isLoading={isLoading} error={error} />;
}

/* Presentation (render) */
function UserProfile({ user, isLoading, error }: Props) {
  if (isLoading) return <UserProfileSkeleton />;
  if (error) return <ErrorState message={error.message} />;
  return <div>...</div>;
}
```

### Feature isolation
Group components by feature, not by type. Exceptions for truly shared primitives.
```
features/
  dashboard/
    DashboardPage.tsx
    DashboardChart.tsx
    DashboardStats.tsx
  settings/
    SettingsPage.tsx
    ...
components/
  ui/          ← design system primitives (Button, Input, etc.)
```

---

## Design tokens in components

Components consume semantic tokens, never primitive values.

```tsx
/* Wrong */
<div style={{ backgroundColor: '#2563eb', padding: '10px 16px' }}>

/* Wrong */
<div className="bg-blue-600 py-2.5 px-4">

/* Correct — semantic token via CSS variable or Tailwind theme */
<div className="bg-accent text-accent-foreground py-2.5 px-4">
```

Tokens are what makes a component reusable across themes and dark mode — hardcoded values break this.

---

## Component documentation (when building a system)

For each component in a design system, document:
1. **Purpose:** What problem does this component solve?
2. **Variants:** List all variants with when to use each
3. **Props:** All props, their types, defaults, and descriptions
4. **States:** All visual states (default, hover, focus, disabled, loading, error)
5. **Accessibility:** Required ARIA, keyboard behavior, focus management
6. **Do / Don't:** At least 2 correct uses and 2 incorrect uses

Use Storybook for interactive documentation and visual regression testing.

---

## Anti-patterns to avoid

| Anti-pattern | Problem | Fix |
|---|---|---|
| One monolithic form component | Impossible to reuse, test, or maintain | Decompose into field atoms + form molecules |
| Props that modify layout from the outside | Breaks encapsulation | Use CSS Grid/Flex at the layout level |
| Components with 20+ props | Complexity signal — not a component, a framework | Split into composition pattern |
| Inline styles for values that should be tokens | Breaks theming | Use CSS custom properties or Tailwind tokens |
| Re-implementing `<button>` | Loses native accessibility | Use `<button>` |
| `forwardRef` everywhere without reason | Premature abstraction | Only use when ref is needed |
| Custom modal without focus trap | Broken accessibility | Use Radix Dialog or Headless UI Dialog |
| `z-index` values scattered across components | z-index wars | Use a defined z-index scale |

---

## Practical rules for agents

1. Before creating a component: search for an existing one first.
2. Before creating a variant: check if the existing component can be extended.
3. Components have explicit prop types — never `any`, never implicit.
4. Components render all required states (see [`interaction-states.md`](interaction-states.md)).
5. Token values only — no hardcoded colors, spacing, or shadow values.
6. Separate data-fetching from presentation in non-trivial components.
7. Modals and focus-critical UI: use Radix UI or Headless UI primitives.
8. After building: verify each component renders correctly in all its states.
