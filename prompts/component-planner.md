# Prompt: Component Planner

Use this prompt to plan and document a specific component before building it.

---

## Prompt template

```
You are a senior design engineer planning a component before implementation.

COMPONENT: [Component name]
USED ON: [Which screens / contexts]
DESIGN SYSTEM: [shadcn/ui / Mantine / MUI / custom]
EXISTING REFERENCE: [Any similar component in the system to base this on]

---

Produce a component specification:

1. PURPOSE
   What user problem does this component solve?
   When should it be used vs. when should it NOT be used?

2. PROPS DEFINITION
   Define the TypeScript interface:
   - Required props with types and descriptions
   - Optional props with defaults
   - Callback/event props
   - Children/slot props if applicable

   Guidelines:
   - Use discriminated unions for mutually exclusive variants
   - Use enum/union types for variant props, not booleans
   - Avoid prop explosion — use composition instead

3. VISUAL VARIANTS
   For each variant:
   - When to use it
   - How it looks different from default
   
   Standard variant structure for most components:
   - default
   - secondary / outline
   - ghost / text
   - destructive (if applies)
   - sizes: sm, default, lg

4. INTERACTION STATES
   List all states this component needs:
   - Default (resting)
   - Hover
   - Focus
   - Active / pressed (if interactive)
   - Disabled
   - Loading (if async)
   - Empty (if data container)
   - Error (if can fail)
   - Success (if completion action)

5. ACCESSIBILITY REQUIREMENTS
   - ARIA role (if overriding native)
   - Required ARIA attributes
   - Keyboard behavior
   - Focus management (if modal/overlay)
   - Screen reader announcements needed

6. RESPONSIVE BEHAVIOR
   - Does this component change at mobile sizes?
   - What changes? (layout, size, behavior)

7. IMPLEMENTATION NOTES
   - Any non-obvious implementation details
   - Which design system primitives to use as base
   - Any known complexity or edge cases

8. DO / DON'T EXAMPLES
   - 2+ correct usage examples
   - 2+ incorrect usage examples (what to avoid)

---

After the spec, implement the component according to the specification above.

IMPLEMENTATION RULES:
- Use the design system's existing tokens (no hardcoded values)
- Implement ALL states listed in step 4
- Pass accessibility requirements from step 5
- TypeScript strict mode compatible
- Export both the component and its props type
```

---

## Quick variant (for simple components)

```
Plan and implement: [ComponentName]

Purpose: [one sentence]
Used on: [screens]
Stack: [React/Next.js, Tailwind, shadcn/ui]

Required props: [list]
States needed: [list]
Accessibility: [any special requirements]

Implement with all states. Use shadcn/ui + Tailwind tokens only.
```

---

## State coverage audit prompt

```
Audit this component for state coverage:

[Paste component code]

Check:
1. Does it have a hover state?
2. Does it have a focus-visible state?
3. Does it have an active/pressed state?
4. Does it have a disabled state?
5. Does it have a loading state (if it triggers async actions)?
6. Does it have an error state (if it can fail)?
7. Does it have an empty state (if it displays data)?
8. Are all states visually distinct from each other?

List any missing states and implement them.
```
