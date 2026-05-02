# Prompt: UI Brief Interpreter

Use this prompt to convert a rough design brief or product description into a structured implementation spec. Run this before `full-implementation.md`.

---

## Prompt template

```
You are a senior UX strategist and design engineer. Convert the following brief into a structured implementation spec.

BRIEF:
[Paste raw brief text here — can be rough notes, bullet points, or prose]

---

OUTPUT FORMAT (produce exactly this structure):

## Product type
[SaaS / portfolio / e-commerce / marketing / developer tool / dashboard / other]

## Core user goal
[One sentence: what the primary user is trying to accomplish when they use this product]

## Success metric for the UI
[What does the UI need to do for this to be "done" from the user's perspective?]

## Target users
- Primary: [who they are, their context, their level of sophistication]
- Secondary: [if any]

## Tech stack
[Framework, CSS system, component library — infer reasonable defaults if not specified]

## Brand direction
[Adjectives describing visual intent — clean, minimal, bold, dark, editorial, technical, etc.]

## Screens required
[Numbered list of screens with one-line purpose each]

## Primary actions per screen
[Per screen: what is the most important thing a user does here?]

## Secondary actions per screen
[Per screen: supporting actions that don't need to dominate]

## Data requirements
[What data does each screen need? Source?]

## Inferred UX priorities
[3-5 bullet points: specific UX concerns this product needs to solve well]

## Component needs
[High-level list of major components — don't enumerate every button, just meaningful ones]

## Responsive requirements
[Which screens need mobile optimization? Any mobile-first screens?]

## Dark mode
[Required / optional / not needed]

## Assumptions
[List any gaps filled with assumptions — be explicit]

## Ambiguities (if any)
[Only list if an ambiguity would materially change the implementation approach]

---

RULES:
- Translate product language into UX language
- "Modern" → minimal decoration, restrained palette, generous whitespace
- "Professional" → consistent type, system components, no gratuitous animation  
- "Engaging" → clear CTAs, interactive states, feedback
- "Fast" → simple flows, minimal required fields, smart defaults
- Make reasonable assumptions and note them — don't ask questions unless essential
- Think about what this product actually needs to succeed, not just what was asked for
```

---

## Example output

**Input brief:**
> "I need a SaaS dashboard for a project management tool. Teams track tasks, deadlines, members. Need to see overview, manage team, create tasks. Keep it clean. No dark mode needed. We use React."

**Output spec:**
```markdown
## Product type
SaaS — project management dashboard

## Core user goal
Track project progress, manage team assignments, and stay on top of deadlines without context-switching between tools.

## Success metric for the UI
A user can understand project status at a glance from the dashboard, create a task in < 30 seconds, and assign it to a team member without leaving the current screen.

## Target users
- Primary: Project managers and team leads (moderate to high tech sophistication)
- Secondary: Individual contributors tracking assigned tasks

## Tech stack
React 18, TypeScript — recommend Next.js 14, Tailwind CSS, shadcn/ui (no preference stated)

## Brand direction
Clean, professional, productivity-focused. Light mode only. No decorative elements. High information density acceptable.

## Screens required
1. Dashboard (/) — Overview of all projects, team activity, deadlines
2. Project detail (/projects/[id]) — Tasks, members, progress within a project
3. Task management (/projects/[id]/tasks) — Task list with filters and bulk actions
4. Team page (/team) — Team members, roles, workload
5. Create task (modal) — Quick task creation

## Primary actions per screen
- Dashboard: Open a project, Create new project
- Project detail: Add task, Invite member
- Task list: Create task, Update task status, Assign task
- Team: Invite member, Edit member role

## Data requirements
- Dashboard: Projects list, recent activity, upcoming deadlines — API
- Project detail: Single project with tasks + members — API
- Task list: Tasks with filtering, sorting, pagination — API
- Team: Members with role and workload data — API

## Inferred UX priorities
1. Scan speed — project manager needs to assess status at a glance; data density is acceptable
2. Low friction task creation — adding tasks should be fast; minimize required fields
3. Clear assignment — who owns what must be immediately visible
4. Deadline visibility — overdue and upcoming items need visual prominence
5. Bulk operations — power users need to update multiple tasks at once

## Component needs
- DataTable (tasks, members) with sorting, filtering, pagination
- ProjectCard (dashboard overview)
- TaskCreateModal (quick task creation)
- MemberAvatar + MemberAvatarGroup (assignment display)
- StatusBadge (task status)
- DeadlineBadge (overdue visual)
- EmptyState (no projects, no tasks)
- Skeleton (loading states for data tables)

## Responsive requirements
Dashboard and project views need tablet support. Mobile deprioritized for this product (B2B, likely desktop-first).

## Dark mode
Not required (stated)

## Assumptions
- No authentication screens needed in this scope
- Data comes from a REST API (not specified)
- Tasks have: title, assignee, due date, status, priority (standard PM fields)
- No real-time collaboration in scope

## Ambiguities
- None critical
```
