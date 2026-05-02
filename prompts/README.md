# Prompts

Reusable prompt templates for Claude Code, Codex, and similar AI coding agents. Each prompt is self-contained and optimized for consistent, high-quality UI output.

---

## Workflow sequence

For a complete project build, run in this order:

```
1. templates/design-brief.md         (fill out)
2. prompts/ui-brief-interpreter.md   (convert brief to spec)
3. prompts/screen-architect.md       (plan screens and components)
4. prompts/full-implementation.md    (build the UI)
5. prompts/visual-polish-pass.md     (polish pass)
6. prompts/accessibility-review.md   (a11y audit)
7. prompts/responsive-check.md       (responsive audit)
```

---

## Prompt index

| Prompt | Purpose | When to use |
|---|---|---|
| [`full-implementation.md`](full-implementation.md) | Complete UI from spec | Starting a new UI build |
| [`ui-brief-interpreter.md`](ui-brief-interpreter.md) | Convert rough brief to structured spec | Before planning or building |
| [`screen-architect.md`](screen-architect.md) | Plan screen and component architecture | After interpreting brief, before coding |
| [`component-planner.md`](component-planner.md) | Spec and build a single component | Before implementing complex components |
| [`visual-polish-pass.md`](visual-polish-pass.md) | Systematic polish of existing UI | After functional completion |
| [`accessibility-review.md`](accessibility-review.md) | A11y audit and fix | Before shipping; any time |
| [`responsive-check.md`](responsive-check.md) | Responsive layout audit and fix | After layout work; before shipping |

---

## Tips for effective prompts

1. **Context matters.** Attach relevant files when running these prompts.
2. **Stack specificity.** Always specify the exact stack (framework, CSS, component library version).
3. **One concern at a time.** The focused variants in each prompt (quick audit, fix only, etc.) often produce better results than a full audit on a large codebase.
4. **Iterate.** Run a quick audit first, then a fix pass, then verify.
