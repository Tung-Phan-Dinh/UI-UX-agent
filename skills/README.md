# Skills

Agent skill specifications and modular sub-skills for UI/UX engineer agents.

---

## Main skill

**[`ui-ux-engineer.md`](ui-ux-engineer.md)** — The complete skill spec. Use this as:
- A Claude Code skill file
- A system prompt for Codex or other agents
- A reference document when setting up any AI coding agent for UI work

It includes: system prompt, input contract, output contract, 11-step workflow, non-negotiable rules, failure modes, and references to sub-skill modules.

---

## Sub-skill modules

Sub-skills are focused instruction sets for individual phases of the workflow. Invoke them when:
- Running one phase independently (e.g., just a polish pass on existing code)
- Providing targeted context to an agent working on a specific problem
- Building a multi-agent pipeline where different agents handle different phases

| Module | Purpose |
|---|---|
| [`modules/brief-interpreter.md`](modules/brief-interpreter.md) | Extract structured UX requirements from a design brief |
| [`modules/screen-architect.md`](modules/screen-architect.md) | Plan screen structure, components, and navigation |
| [`modules/token-planner.md`](modules/token-planner.md) | Define complete design token system |
| [`modules/component-mapper.md`](modules/component-mapper.md) | Map UI requirements to components (existing vs. custom) |
| [`modules/accessibility-enforcer.md`](modules/accessibility-enforcer.md) | A11y implementation rules and verification |
| [`modules/responsive-checker.md`](modules/responsive-checker.md) | Responsive layout rules and breakpoint plan |
| [`modules/visual-polish.md`](modules/visual-polish.md) | Final polish pass checklist and rules |
| [`modules/qa-verifier.md`](modules/qa-verifier.md) | Build verification and QA protocol |

---

## Usage patterns

### Full project (new build)
Use `ui-ux-engineer.md` end-to-end.

### Polish pass on existing UI
Use `modules/visual-polish.md` + `modules/accessibility-enforcer.md`.

### Architecture planning only
Use `modules/brief-interpreter.md` + `modules/screen-architect.md` + `modules/token-planner.md`.

### Accessibility audit only
Use `modules/accessibility-enforcer.md` standalone.

### Responsive fix
Use `modules/responsive-checker.md` standalone.
