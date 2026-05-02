# Module: Responsive Checker

Rules and verification protocol for responsive layout behavior. Apply during implementation and as a final verification pass.

---

## Pre-implementation plan

Before writing responsive CSS, document this per screen:

| Screen | Mobile layout | Tablet layout | Desktop layout |
|---|---|---|---|
| Home | Single column, stacked hero | 2-col featured | 3-col grid |
| Dashboard | Single column, no sidebar | Compact sidebar | Full sidebar |
| Projects | Single column card list | 2-col grid | 3-col grid |

---

## Breakpoint reference

```css
/* Mobile-first breakpoints */
/* sm: 640px — small screens */
/* md: 768px — tablets */
/* lg: 1024px — large tablets / small laptop */
/* xl: 1280px — desktop */
/* 2xl: 1536px — large desktop */
```

**Rule:** Write base styles for mobile. Override for larger screens.

---

## Layout transformation rules

### Rule 1: Sidebars

```tsx
// Desktop: visible sidebar | Mobile: drawer overlay
<div className="flex min-h-screen">
  {/* Sidebar — hidden on mobile, flex on desktop */}
  <aside className="hidden lg:flex lg:w-64 lg:flex-col lg:fixed lg:inset-y-0">
    <SidebarContent />
  </aside>

  {/* Mobile drawer */}
  <Sheet open={sidebarOpen} onOpenChange={setSidebarOpen}>
    <SheetContent side="left" className="w-64 p-0">
      <SidebarContent />
    </SheetContent>
  </Sheet>

  {/* Main content — offset for sidebar on desktop */}
  <main className="flex-1 lg:pl-64">
    <TopBar onMenuClick={() => setSidebarOpen(true)} />
    {children}
  </main>
</div>
```

### Rule 2: Card grids

```css
/* Never use fixed column counts */
/* Bad */
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* breaks at 600px */
}

/* Good — adapts to available space */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}
```

### Rule 3: Data tables

Mobile: convert table rows to stacked cards.

```tsx
function UserTable({ users }) {
  return (
    <>
      {/* Desktop table */}
      <table className="hidden md:table w-full">
        <thead>
          <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Role</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          {users.map(user => (
            <tr key={user.id}>
              <td>{user.name}</td>
              <td>{user.email}</td>
              <td>{user.role}</td>
              <td>...</td>
            </tr>
          ))}
        </tbody>
      </table>

      {/* Mobile card list */}
      <div className="md:hidden space-y-3">
        {users.map(user => (
          <div key={user.id} className="rounded-lg border p-4 space-y-2">
            <div className="flex items-center justify-between">
              <span className="font-medium">{user.name}</span>
              <Badge>{user.role}</Badge>
            </div>
            <p className="text-sm text-muted-foreground">{user.email}</p>
            <div className="flex gap-2 pt-1">...</div>
          </div>
        ))}
      </div>
    </>
  );
}
```

### Rule 4: Typography scaling

```html
<!-- Hero heading: small on mobile, large on desktop -->
<h1 class="text-3xl sm:text-4xl xl:text-5xl font-bold tracking-tight">
  Heading text
</h1>

<!-- Body text: always 16px, never scale down -->
<p class="text-base leading-relaxed">
  Body content stays the same across all breakpoints.
</p>
```

### Rule 5: Navigation

```tsx
function Navigation() {
  const [open, setOpen] = useState(false);

  return (
    <header className="sticky top-0 z-50 border-b bg-background/80 backdrop-blur">
      <div className="container flex h-16 items-center justify-between">
        <Logo />

        {/* Desktop nav */}
        <nav className="hidden md:flex items-center gap-6">
          <NavLinks />
          <Button>Get started</Button>
        </nav>

        {/* Mobile menu button */}
        <button
          className="md:hidden"
          onClick={() => setOpen(true)}
          aria-label="Open navigation menu"
        >
          <MenuIcon aria-hidden="true" />
        </button>
      </div>

      {/* Mobile drawer */}
      {open && (
        <div className="md:hidden border-t">
          <nav className="container py-4 flex flex-col gap-4">
            <NavLinks />
            <Button className="w-full">Get started</Button>
          </nav>
        </div>
      )}
    </header>
  );
}
```

### Rule 6: Two-column splits

```css
/* Split: stacks on mobile, side-by-side on desktop */
.split {
  display: grid;
  grid-template-columns: 1fr;  /* mobile: stacked */
  gap: 1.5rem;
}
@media (min-width: 1024px) {
  .split {
    grid-template-columns: 1fr 380px;  /* desktop: content + panel */
  }
}
```

---

## Responsive verification protocol

Test at each viewport:

### 375px (iPhone SE / small phone)
- [ ] No horizontal overflow (no scroll bar)
- [ ] Navigation accessible (hamburger or bottom nav works)
- [ ] All text readable at 16px minimum
- [ ] Touch targets minimum 44×44px
- [ ] Primary CTA visible without scrolling
- [ ] Cards/items stack vertically
- [ ] Form inputs usable with mobile keyboard
- [ ] No overlapping elements

### 768px (iPad / tablet portrait)
- [ ] Layout adapts (2 columns or sidebar start to appear)
- [ ] Navigation transitions appropriately
- [ ] Text still comfortable

### 1024px (iPad landscape / small laptop)
- [ ] Full navigation visible or partially visible
- [ ] Multi-column layouts appear
- [ ] Sidebars present

### 1280px (standard desktop)
- [ ] Full layout visible
- [ ] Content width bounded (not stretching full screen)
- [ ] Sidebar fully visible

---

## Common responsive failures

| Failure | How to detect | Fix |
|---|---|---|
| Horizontal overflow on mobile | `overflow-x: hidden` masking scroll | Find element wider than viewport; use `w-full` or `max-w-full` |
| Fixed-width element | `width: 320px` on a flex child | Use `min-width: 0` on flex children; avoid fixed widths |
| Navigation not accessible on mobile | Resize to 375px | Add hamburger menu + drawer |
| Table breaks mobile layout | Resize to 375px | Convert to card layout below `md:` |
| Images overflow | Image without `max-width: 100%` | Add `max-w-full h-auto` |
| Text too small on mobile | Check computed size | Scale headings down; body stays 16px |
| Buttons too small to tap | Measure computed height | Ensure `min-h-[44px]` on all buttons |
| Multi-column grid not adapting | Fixed `grid-cols-3` | Switch to `auto-fill minmax()` |
