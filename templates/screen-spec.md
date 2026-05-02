# Screen Specification Template

Use this template to document a single screen before or during implementation. One file per screen.

---

## Screen: [Name]

**Route / path:** `/`

**Layout template:** [Full-width centered / Sidebar + content / Single column / Grid / Split panel]

**Purpose:** [One sentence — what does this screen accomplish for the user?]

---

## Visual structure

Describe the screen top-to-bottom:

```
┌────────────────────────────────────────┐
│  Navigation                            │
├────────────────────────────────────────┤
│  [Section 1: Hero / Page header]       │
│                                        │
├────────────────────────────────────────┤
│  [Section 2: Primary content]          │
│                                        │
├────────────────────────────────────────┤
│  [Section 3: Secondary content]        │
│                                        │
├────────────────────────────────────────┤
│  Footer (if applicable)                │
└────────────────────────────────────────┘
```

---

## Sections

### Section 1: [Name]

**Purpose:** 

**Components:**
- [Component 1]: [description]
- [Component 2]: [description]

**Content:**
- [What text / data appears here]

**Primary action:**

---

### Section 2: [Name]

**Purpose:**

**Components:**

**Content:**

**Primary action:**

---

## Data requirements

| Data | Type | Source | Notes |
|---|---|---|---|
| | | | |

---

## States

| State | Trigger | Display |
|---|---|---|
| **Loading** | Data fetch in progress | [skeleton / spinner / placeholder] |
| **Empty** | No data to display | [EmptyState component with specific copy] |
| **Error** | API/network failure | [error message + retry action] |
| **Success** | Action completed | [toast / redirect / inline message] |

---

## Primary actions

| Action | Element | Consequence | Confirmation required? |
|---|---|---|---|
| | | | |

---

## Responsive behavior

| Breakpoint | Layout changes |
|---|---|
| Mobile (< 640px) | |
| Tablet (640–1024px) | |
| Desktop (1024px+) | |

**Mobile-specific notes:**
- Navigation: [hamburger / bottom nav / simplified]
- Primary CTA: [visible without scroll / sticky / other]
- Content priority: [what is deprioritized on mobile]

---

## Accessibility notes

- [ ] Skip navigation target exists on this page
- [ ] Page has `<h1>` (content: )
- [ ] All interactive elements keyboard-operable
- [ ] Any dynamic content uses aria-live regions
- [ ] Any modals on this screen trap focus

---

## Edge cases

| Edge case | Behavior |
|---|---|
| User has no items yet | |
| API returns 500 | |
| User reaches this page without required auth | |
| Network is slow (> 3s load) | |

---

## Dependencies

**Depends on these components being built first:**
- 

**This screen must be built before:**
- 

---

## Open questions

(Document any unresolved decisions that affect this screen)

---

## Implementation notes

(Any implementation details, gotchas, or decisions to document for future reference)
