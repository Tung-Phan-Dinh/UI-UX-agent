# Agent Tools — Reference

Tools, frameworks, and infrastructure for building AI coding agents focused on UI/UX implementation.

---

## Agent frameworks and workflow

### Anthropic Skills (Claude Code skills)
**GitHub:** https://github.com/anthropics/skills  
**Why it matters:** Direct reference for structuring reusable skills for Claude Code. The structural conventions in this repository follow patterns established here.

---

### everything-claude-code
**GitHub:** https://github.com/affaan-m/everything-claude-code  
**Why it matters:** Comprehensive collection of Claude Code optimization patterns, workflow ideas, and skill organization approaches. Useful for understanding how to structure agent instructions effectively.

---

### ui-ux-pro-max-skill
**GitHub:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill  
**Why it matters:** Directly relevant UI/UX AI skill reference. A domain-specific skill built for exactly this use case — useful both as a reference and as a starting point.

---

### agency-agents
**GitHub:** https://github.com/msitarzewski/agency-agents  
**Why it matters:** Specialized multi-agent architecture including frontend/design-oriented roles. Useful for understanding how to structure a team of agents where one is the UI/UX specialist.

---

### spec-kit (GitHub)
**GitHub:** https://github.com/github/spec-kit  
**Why it matters:** Spec-driven implementation patterns that force design intent to become execution constraints before coding begins. The `screen-spec.md` and `component-spec.md` templates in this repo apply similar principles.

---

## Browser automation and QA

### Playwright MCP
**GitHub:** https://github.com/microsoft/playwright-mcp  
**Stars:** 30k+  
**License:** Apache-2.0

Gives AI agents browser control via the Model Context Protocol. Enables post-build visual QA, screenshot capture, interaction testing, and accessibility checks.

**Why it matters:** Closes the verification loop — the agent can see what it built. Without this, the agent is shipping UI it cannot observe.

**Use for:**
- Automated visual regression testing
- Triggering and verifying interaction states
- Accessibility testing with axe-core via browser
- Cross-breakpoint screenshots

---

### Storybook
**GitHub:** https://github.com/storybookjs/storybook  
**Stars:** 89k+  
**License:** MIT

Component isolation, documentation, and visual review. Each component is rendered in isolation with all its states visible.

**Why it matters for agents:**
- Forces complete state implementation (you can't write a story for a state that doesn't exist)
- Provides visual regression baseline
- Documents component API for human review

**Recommended add-ons:**
- `@storybook/addon-a11y` — accessibility checks in Storybook
- `@storybook/addon-viewport` — responsive preview
- `chromatic` — visual regression CI

---

### Model Context Protocol (MCP) Servers
**GitHub:** https://github.com/modelcontextprotocol/servers  
**Why it matters:** Patterns for giving agents access to browsers, file systems, design tools, databases, and other context providers. Core infrastructure for building production-grade AI coding workflows.

---

### Awesome MCP Servers
**GitHub:** https://github.com/punkpeye/awesome-mcp-servers  
**Why it matters:** Discovery layer for MCP tools. Find browser automation, screenshot, Figma-integration, and QA tools relevant to design workflows.

---

## Design-to-code

### Figma Code Connect
**GitHub:** https://github.com/figma/code-connect  
**Why it matters:** Links Figma design components directly to code components in your codebase. Enables design-to-implementation traceability — the agent knows which code component corresponds to each design component.

---

### Penpot
**GitHub:** https://github.com/penpot/penpot  
**Stars:** 47k+  
**License:** MPL-2.0

Open-source Figma alternative with SVG-native rendering. Useful for studying design-handoff patterns and for teams that need an open-source design tool.

**Why it matters:** Demonstrates what a correct design/code collaboration workflow looks like at the tool level.

---

### figma-html (BuilderIO)
**GitHub:** https://github.com/BuilderIO/figma-html  
**Why it matters:** Web page to Figma conversion. Relevant for bridging existing implementations with design tooling.

---

## Accessibility testing

### axe-core
**GitHub:** https://github.com/dequelabs/axe-core  
**Stars:** 7k+  
**License:** MPL-2.0

The standard automated accessibility testing engine. Used by browser DevTools (Chrome, Firefox), Lighthouse, and many CI tools.

**Integration options:**
```bash
npm install @axe-core/react    # React dev mode
npm install @axe-core/playwright  # E2E testing
npm install axe-core           # Standalone
```

**Why it matters:** ~30-40% of WCAG 2.1 AA violations can be caught automatically. An agent running axe-core after build catches a significant class of accessibility failures before human review.

---

### Pa11y
**npm:** `pa11y`  
Command-line accessibility testing tool. Good for scripted multi-URL testing.

---

## Design resources reference

### design-resources-for-developers
**GitHub:** https://github.com/bradtraversy/design-resources-for-developers  
**Stars:** 65k+  
**License:** MIT

Large curated collection of design resources (colors, fonts, icons, stock photos, UI kits). Reference when building a new design token system or looking for specific visual assets.
