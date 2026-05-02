# Module: Component Mapper

Map UI requirements to specific components — identifying which exist in the design system, which need custom implementation, and how they compose together.

---

## Purpose

Avoid redundant component creation. Enforce the "use before building" rule. Produce a clear component inventory before implementation starts.

---

## Component decision tree

For each UI element identified in screen architecture:

```
Does the design system have this component?
  └─ Yes → Use it as-is
  └─ No → Can existing components compose to create it?
           └─ Yes → Compose them
           └─ No → Does the closest system component cover 80% of the need?
                    └─ Yes → Extend it with props/variant
                    └─ No → Build custom (document why)
```

---

## Component inventory template

For each project, produce this table before coding:

| Component | Design system source | Custom? | States | Used on screens |
|---|---|---|---|---|
| Button | shadcn/ui Button | No | default, hover, focus, disabled, loading | All |
| Input | shadcn/ui Input | No | default, focus, error, disabled | Contact, Auth |
| Dialog | shadcn/ui Dialog (Radix) | No | open, closed | Projects |
| Toast | shadcn/ui Sonner | No | success, error | All |
| Badge | shadcn/ui Badge | No | — | Projects |
| NavBar | Custom | Yes | default, mobile-open | All |
| ProjectCard | Custom | Yes | default, hover | Projects, Home |
| HeroSection | Custom | Yes | — | Home |
| EmptyState | Custom | Yes | — | Projects |
| ErrorBoundary | Custom | Yes | — | All |

---

## Component library reference

### shadcn/ui components (copy-own, Radix-based)

```
Layout:      Separator, ScrollArea, AspectRatio, Resizable
Input:       Input, Textarea, Checkbox, Radio Group, Select, Switch, Slider, Toggle
Button:      Button, Toggle, ToggleGroup
Form:        Form (react-hook-form integration), Label
Display:     Avatar, Badge, Calendar, Card, Table, Progress
Feedback:    Alert, Toast (Sonner), Skeleton
Overlay:     Dialog, Sheet, Drawer, Popover, Tooltip, HoverCard, AlertDialog, ContextMenu
Navigation:  NavigationMenu, Breadcrumb, Tabs, Pagination, Command
```

### Radix UI Primitives (unstyled, accessible)

When you need an accessible interaction primitive without shadcn/ui's styling, use Radix directly:
```
@radix-ui/react-dialog
@radix-ui/react-dropdown-menu
@radix-ui/react-select
@radix-ui/react-tooltip
@radix-ui/react-accordion
@radix-ui/react-tabs
@radix-ui/react-popover
@radix-ui/react-checkbox
@radix-ui/react-switch
@radix-ui/react-slider
@radix-ui/react-navigation-menu
```

### Component to always build custom
- Navigation bar (too product-specific)
- Page-level layouts
- Empty states
- Skeleton loading variants matched to specific content
- Product-domain-specific complex widgets (kanban board, timeline, etc.)

---

## Component documentation pattern

For each custom component, document before building:

```markdown
## ComponentName

**Purpose:** [One sentence — what user problem does this solve?]

**Props:**
| Prop | Type | Default | Description |
|---|---|---|---|
| variant | 'default' \| 'featured' | 'default' | Visual style |
| isLoading | boolean | false | Show loading skeleton |

**States:** default, hover, loading

**Used on:** Projects page, Home page

**Design notes:**
- Must maintain consistent card height in grid
- Image uses aspect-ratio: 16/9
- Max title length: 2 lines (add line-clamp-2)

**Accessibility:**
- Entire card is clickable (wrapper as link or button)
- Hover state does not remove any text
- Focus ring on card border
```

---

## Anti-patterns: component anti-creation

Never create a new component when:

| Scenario | Correct action |
|---|---|
| Want a slightly different button color | Update token value or use existing variant |
| Want text with an icon next to it | Compose existing Icon + Text, not a new component |
| Want a div with a border and padding | That's a `<Card>` |
| Want a larger version of a component | Add `size="lg"` prop to existing component |
| Want a different spacing within a card | Adjust props or use Tailwind utilities on the wrapper |
| Want a loading state version of a list | Use existing `Skeleton` component in place of list items |

Build custom only when:
1. No combination of existing components achieves the needed behavior
2. The custom behavior is used in 2+ screens (one-off → inline is fine)
3. The component encapsulates domain logic that belongs together

---

## Composition examples

### Custom: FilteredProjectGrid
```tsx
// Composition: Tabs (shadcn) + grid layout + ProjectCard (custom)
function FilteredProjectGrid({ projects }) {
  const [filter, setFilter] = useState('all');
  const filtered = filter === 'all' ? projects : projects.filter(p => p.type === filter);

  return (
    <div>
      <Tabs value={filter} onValueChange={setFilter}>
        <TabsList>
          <TabsTrigger value="all">All</TabsTrigger>
          <TabsTrigger value="frontend">Frontend</TabsTrigger>
          <TabsTrigger value="backend">Backend</TabsTrigger>
        </TabsList>
      </Tabs>
      {filtered.length === 0 ? (
        <EmptyState
          title="No projects match this filter"
          description="Try selecting a different category."
          action={<Button onClick={() => setFilter('all')}>Clear filter</Button>}
        />
      ) : (
        <div className="grid grid-cols-[repeat(auto-fill,minmax(280px,1fr))] gap-6 mt-6">
          {filtered.map(project => (
            <ProjectCard key={project.id} project={project} />
          ))}
        </div>
      )}
    </div>
  );
}
```

### Custom: StatusBadge (extends shadcn Badge)
```tsx
// Extension: shadcn Badge with semantic variant mapping
const statusVariants = {
  active:   'success',
  inactive: 'secondary',
  pending:  'warning',
  error:    'destructive',
} as const;

function StatusBadge({ status }: { status: keyof typeof statusVariants }) {
  return (
    <Badge variant={statusVariants[status]}>
      {status.charAt(0).toUpperCase() + status.slice(1)}
    </Badge>
  );
}
```
