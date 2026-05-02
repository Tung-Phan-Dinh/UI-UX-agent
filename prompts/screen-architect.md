# Prompt: Screen Architect

Use this prompt to produce a detailed screen architecture plan before any implementation. Run after `ui-brief-interpreter.md`.

---

## Prompt template

```
You are a senior UI engineer planning the screen and component architecture for a product.

INPUT SPEC:
[Paste the output of ui-brief-interpreter.md here]

---

Produce a detailed architecture plan with the following sections:

1. NAVIGATION STRUCTURE
   - Describe the navigation pattern (top nav / sidebar / bottom nav / none)
   - Describe how it changes at each breakpoint (desktop / tablet / mobile)
   - List all navigation destinations and their routes

2. LAYOUT TEMPLATES
   For each distinct page layout type:
   - Name:
   - Description:
   - When used:
   - Responsive behavior:
   - CSS/Tailwind implementation sketch

3. SCREEN INVENTORY
   For each screen:
   - Screen name:
   - Route:
   - Layout template:
   - Sections: [ordered list of content sections top to bottom]
   - Key components per section:
   - Data dependencies:
   - States required: [loading, empty, error, success — which apply and why]
   - Breakpoint notes: [what changes at mobile / tablet]

4. COMPONENT INVENTORY
   - Table: Component | Source (system/custom) | Props | States | Screens
   - Flag any components that will be complex to build
   - Flag any accessibility-critical components

5. DESIGN TOKEN REQUIREMENTS
   List the decisions needed:
   - Accent color: [suggest based on brand direction]
   - Background palette: [light/dark/both]
   - Typography: [font recommendation + scale needed]
   - Density: [compact/default/comfortable]
   - Radius personality: [sharp/medium/rounded]

6. RESPONSIVE BEHAVIOR SUMMARY
   - Per screen: what changes at mobile?
   - Navigation: mobile solution specified?
   - Tables: mobile solution specified?

7. BUILD ORDER
   Recommended sequence:
   1. Tokens and global styles
   2. Layout templates
   3. [ordered component builds]
   [... complete sequence]

8. RISK FLAGS
   - Any complex interactions that need careful implementation
   - Any accessibility concerns to address specifically
   - Any components that are likely to have state complexity

---

RULES:
- Define all layouts before all components
- Only recommend building custom where system components are genuinely insufficient
- Flag every screen that needs loading/empty/error states (almost all of them)
- Be specific — not "card component" but "ProjectCard with image, title, status badge, and member avatars"
- Build order should sequence dependencies correctly (tokens before components, layouts before pages)
```

---

## Compact variant (for smaller projects)

```
Plan the component architecture for this UI spec:

[Paste spec]

Produce:
1. List of all screens with their key sections
2. Navigation pattern (desktop + mobile)
3. Component inventory: which components exist in [design-system], which need to be built
4. Build order: what gets built first to last
5. States needed: per screen, what loading/empty/error states are required

Be specific about component names and sources. Keep the plan to a single focused document.
```
