# Example: Brief → Spec → Architecture

A worked example showing the complete flow from raw design brief through interpreted spec to screen architecture. Use this to understand how the templates and prompts work together.

---

## Step 1: Raw brief (input)

> "I want a SaaS tool for freelancers to manage their projects and invoices. You'd be able to see all your projects, track time on them, create invoices, and send them to clients. Mobile matters a lot because freelancers are often on the go. Keep it clean and professional, not startuppy. React, probably Tailwind."

---

## Step 2: Interpreted spec (output of `ui-brief-interpreter.md`)

```
PRODUCT TYPE
SaaS — freelance business management tool

CORE USER GOAL
Track time and create invoices for projects without switching between multiple tools, ideally while on a mobile device.

SUCCESS METRIC FOR THE UI
A freelancer can create an invoice and send it to a client in under 3 minutes from any screen size.

TARGET USERS
- Primary: Freelance designers, developers, consultants — high mobile usage, time-sensitive
- Secondary: Small agency owners managing multiple clients

TECH STACK
React (Next.js 14 recommended), TypeScript, Tailwind CSS 3, shadcn/ui

BRAND DIRECTION
Clean, professional, trustworthy. Not playful or "startup." Neutral palette with one accent. 
Conservative radius (not pill-shaped). Light mode primary (professional context).

SCREENS REQUIRED
1. Dashboard (/) — Overview of active projects, recent time entries, unpaid invoices
2. Projects (/projects) — All projects with status, client, total hours
3. Project detail (/projects/[id]) — Time entries, project info, invoice link
4. Invoices (/invoices) — All invoices with status (draft, sent, paid, overdue)
5. Invoice detail (/invoices/[id]) — Full invoice view, status, send action
6. Create invoice (/invoices/new) — Invoice builder
7. Time tracking (modal/drawer) — Quick timer + manual entry

PRIMARY ACTIONS PER SCREEN
- Dashboard: Start timer, View unpaid invoices
- Projects: Open project, Create project
- Project detail: Log time, Create invoice from project
- Invoices: Create invoice, Mark as paid, Send invoice
- Invoice detail: Send, Download PDF, Mark as paid
- Create invoice: Add line items, Set client, Send

DATA REQUIREMENTS
- Projects: id, name, client, status, hourly rate, total hours — API
- Time entries: id, project, duration, description, date — API
- Invoices: id, project, client, line items, total, status, sent_date — API
- Timer: running state in local storage or app state

INFERRED UX PRIORITIES
1. Mobile-first — freelancers often log time and check invoices on mobile
2. Quick time entry — logging time should be 2 taps, not a form
3. Invoice quality — invoice output (PDF/view) reflects the freelancer's brand
4. Status clarity — overdue invoices need high visual urgency
5. Minimal data entry — smart defaults reduce friction (rate from project, client from project)

COMPONENT NEEDS
- Project card with status badge and hours
- TimeEntryRow and TimeEntryForm
- InvoiceRow with status badge (paid/sent/draft/overdue)
- InvoiceLineItem editor
- Timer widget (start/stop, running display)
- StatusBadge (semantic: draft=secondary, sent=info, paid=success, overdue=destructive)
- EmptyState variants (no projects, no invoices, no time entries)

RESPONSIVE REQUIREMENTS
Mobile-first on all screens. Timer and time logging are primary mobile use cases.
Invoice creation can be desktop-only (complex form) if necessary, but prefer mobile support.

DARK MODE
Optional toggle — not primary.

ASSUMPTIONS
- Auth is out of scope
- PDF generation is server-side (API endpoint)
- No real-time sync required
- Client management is minimal (name, email only in this scope)
```

---

## Step 3: Screen architecture (output of `screen-architect.md`)

```
NAVIGATION STRUCTURE
- Desktop: Left sidebar (240px), sticky
  - Logo + nav links: Dashboard, Projects, Invoices, Settings
  - Footer: Timer widget (persistent)
- Tablet: Collapsed sidebar (64px icons)
- Mobile: Bottom navigation bar (4 items: Home, Projects, Invoices, Timer)
  - Bottom nav is preferred over hamburger for this use case (frequent switching)

LAYOUT TEMPLATES
1. AppLayout — sidebar + main content (desktop/tablet); main + bottom nav (mobile)
2. ContentLayout — max-w-5xl centered with page header
3. FormLayout — max-w-2xl centered single column (invoice creation)

SCREEN INVENTORY

Dashboard (/)
- Layout: AppLayout > ContentLayout
- Sections:
  1. Stats row: Active projects, Hours this month, Unpaid invoice total
  2. Active projects (3 cards)
  3. Recent time entries (5 rows)
  4. Unpaid invoices (3 rows, overdue highlighted)
- Components: StatCard, ProjectCard (compact), TimeEntryRow, InvoiceRow
- States: Loading skeleton per section, Empty state per section

Projects (/projects)
- Layout: AppLayout > ContentLayout
- Sections:
  1. Page header + Create project button
  2. Filter tabs (All / Active / Completed)
  3. Project list (card grid, 2-col desktop, 1-col mobile)
- Components: ProjectCard, FilterTabs, EmptyState
- States: Loading (skeleton), Empty (no projects → "Create your first project"), Filtered empty

Project detail (/projects/[id])
- Layout: AppLayout > ContentLayout
- Sections:
  1. Project header (name, client, status, rate, actions)
  2. Stats: total hours, total value, invoice count
  3. Time entries table (date, description, duration)
  4. Related invoices
- Components: ProjectHeader, StatCard, TimeEntryTable, TimeEntryRow, InvoiceRow
- States: Loading, Empty time entries, Empty invoices

Invoices (/invoices)
- Layout: AppLayout > ContentLayout
- Sections:
  1. Stats row (draft, sent, paid totals)
  2. Filter tabs (All / Draft / Sent / Paid / Overdue)
  3. Invoice table
- Components: InvoiceTable, InvoiceRow, StatusBadge, EmptyState
- States: Loading, Empty, Filtered empty

Invoice detail (/invoices/[id])
- Layout: AppLayout > FormLayout
- Sections: Invoice preview (client info, line items, total, status)
- Components: InvoicePreview, StatusBadge, ActionBar
- States: Loading, Sending (action state)

Create invoice (/invoices/new)
- Layout: AppLayout > FormLayout
- Sections: Client info, Project select, Line items, Total, Notes, Actions
- Components: ClientInput, ProjectSelect, LineItemEditor, InvoiceSummary
- States: Form validation errors, Submitting

COMPONENT INVENTORY
Button (shadcn), Input (shadcn), Select (shadcn), Textarea (shadcn)
Table / TableRow (shadcn)
Badge (shadcn) → StatusBadge (custom wrapper)
Card (shadcn) → StatCard, ProjectCard (custom content)
Dialog (shadcn) → TimeEntryModal
Sheet (shadcn) → MobileTimerDrawer
Tabs (shadcn) → FilterTabs wrapper
Skeleton (shadcn) → per-section loading

Custom (build):
- TimerWidget (running display + start/stop)
- LineItemEditor (add/remove/edit invoice line items)
- InvoicePreview (formatted invoice display)
- EmptyState (configurable icon/title/description/action)

RESPONSIVE BEHAVIOR SUMMARY
Mobile (< 768px):
- Bottom navigation bar (4 items)
- Dashboard stats: 2×2 grid (not 4×1 row)
- Project cards: 1-column
- Time entry table → card list
- Invoice table → card list
- Timer: Sheet drawer from bottom

BUILD ORDER
1. Design tokens (colors, spacing, typography, radius)
2. AppLayout (sidebar + bottom nav)
3. Button, Badge, StatusBadge, Skeleton
4. StatCard, EmptyState
5. Dashboard screen (uses StatCard, ProjectCard compact, rows)
6. ProjectCard (used in dashboard + projects page)
7. Projects page + FilterTabs
8. TimeEntryRow + TimeEntryTable
9. Project detail screen
10. InvoiceRow + InvoiceTable
11. Invoices page
12. Invoice detail + InvoicePreview
13. Create invoice + LineItemEditor
14. TimerWidget + TimeEntryModal
15. Responsive pass: all screens at 375px
16. Polish pass
17. Accessibility pass
```

---

## What this example demonstrates

1. **Brief → spec → architecture is a waterfall, not a loop.** Each step produces a structured output that feeds the next step.
2. **The spec adds UX thinking the brief didn't contain.** "Mobile-first because freelancers are on the go" was not in the brief — it was inferred from the product context.
3. **Bottom nav vs. hamburger is a design decision made at the architecture stage, not the implementation stage.** This kind of decision should never be made by default — it should be deliberate.
4. **Component inventory drives build order.** Everything that appears in multiple screens is built first.
5. **States are planned per screen, not discovered during implementation.**
