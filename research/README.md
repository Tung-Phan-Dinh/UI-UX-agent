# Research

Source material, notes, and extended research that informed this repository.

---

## Contents

| File | Contents |
|---|---|
| [`uiux_ai_agent_research.txt`](../uiux_ai_agent_research.txt) | Seed research document — original survey of agent capabilities, principles, and GitHub references |

---

## Research summary

The seed research established:

1. **What an AI UI agent needs to be good at** — not just code generation but structured taste, constraints, and verification
2. **Core UI/UX principles** — practical constraints, not abstract philosophy
3. **Agent workflow model** — 10-step implementation process from brief to verification
4. **GitHub ecosystem map** — agent frameworks, design systems, tooling, and accessibility tools relevant to AI-assisted UI work
5. **Recommended stack** — shadcn/ui + Radix + Tailwind + Motion + axe-core + Storybook + Playwright

This repository takes those findings and develops them into:
- Detailed, implementation-ready documentation (docs/)
- Reusable skill spec with sub-modules (skills/)
- Self-contained prompts for each workflow phase (prompts/)
- Structured templates for project briefs and specs (templates/)
- Curated references with explicit reasoning (references/)
- Worked examples (examples/)

---

## Research gaps (areas for future expansion)

These topics were identified but not fully developed in the current version:

1. **Design system evaluation criteria** — how to choose between shadcn/ui, Mantine, MUI for a specific project type
2. **Multi-agent UI workflows** — how to split brief interpretation, implementation, and QA across multiple specialized agents
3. **Figma-to-code pipeline** — integrating Figma Code Connect into agent workflows
4. **Visual regression testing** — setting up Chromatic or Percy for automated screenshot diffing
5. **Performance budgets for UI** — specific thresholds (LCP, CLS, INP) and how agents should enforce them
6. **Design tokens at scale** — managing tokens across multiple products and themes
7. **Agent-specific failure analysis** — systematic study of what specific models (Claude 3.5, GPT-4, Gemini) get wrong about UI
