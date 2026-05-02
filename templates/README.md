# Templates

Fill-in-the-blank templates for structured project documentation. Use these to ensure AI agents have complete context before starting work.

---

## Templates

| Template | Purpose | Used when |
|---|---|---|
| [`design-brief.md`](design-brief.md) | Capture all project requirements | Starting any new UI project |
| [`screen-spec.md`](screen-spec.md) | Document a single screen in detail | Before implementing a complex screen |
| [`component-spec.md`](component-spec.md) | Spec a component before building | Before implementing complex/reused components |
| [`design-review.md`](design-review.md) | Structured UI review and critique | At review checkpoints or before ship |

---

## Usage flow

```
New project:      design-brief.md → ui-brief-interpreter.md → screen-architect.md → full-implementation.md
Complex screen:   screen-spec.md  → full-implementation.md (with screen spec attached)
Complex component: component-spec.md → component-planner.md (with spec attached)
Review:           design-review.md (fill out, share findings with agent)
```
