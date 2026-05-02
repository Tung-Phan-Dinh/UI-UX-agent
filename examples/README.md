# Examples

Worked examples demonstrating how the templates, prompts, and skills work in practice.

---

## Contents

| File | What it demonstrates |
|---|---|
| [`brief-to-spec.md`](brief-to-spec.md) | Complete walkthrough: raw brief → interpreted spec → screen architecture |
| [`portfolio-site/design-spec.md`](portfolio-site/design-spec.md) | Complete design spec ready for implementation — all tokens, screens, components, and states defined |

---

## How to use these examples

**As learning material:** Read through to understand what a good spec looks like and how the interpretation process works.

**As implementation input:** The `portfolio-site/design-spec.md` is complete enough to hand directly to `prompts/full-implementation.md`. It demonstrates what a "done" spec looks like.

**As templates for your own specs:** Use the structure of these examples as a model when filling out `templates/design-brief.md` and `templates/screen-spec.md`.

---

## What makes a good spec

From these examples, a good spec:
1. Defines tokens before screens
2. Specifies responsive behavior per section, not just "mobile responsive"
3. Lists all states for each screen (loading, empty, error)
4. Specifies animation with specific values (not just "animate nicely")
5. Lists every component with its source (system vs. custom)
6. Is complete enough that a capable agent could build it without follow-up questions
