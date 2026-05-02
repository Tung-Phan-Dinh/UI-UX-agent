# Accessibility Tools — Reference

Tools for testing, verifying, and enforcing web accessibility. Organized by stage in the development workflow.

---

## Automated testing

### axe-core
**GitHub:** https://github.com/dequelabs/axe-core  
**npm:** `axe-core`, `@axe-core/react`, `@axe-core/playwright`

The industry standard automated accessibility engine. Powers Chrome DevTools Accessibility panel, Lighthouse, and many CI tools.

**Coverage:** ~30–40% of WCAG 2.1 AA violations (automated tools cannot catch all issues).

```bash
# React development integration
npm install --save-dev @axe-core/react

# In your dev entry point
if (process.env.NODE_ENV === 'development') {
  const { default: axe } = await import('@axe-core/react');
  const { default: React } = await import('react');
  const { default: ReactDOM } = await import('react-dom');
  axe(React, ReactDOM, 1000);
}
```

```typescript
// Playwright integration
import AxeBuilder from '@axe-core/playwright';
const results = await new AxeBuilder({ page }).analyze();
expect(results.violations).toEqual([]);
```

---

### Lighthouse (Chrome DevTools)
Built into Chrome DevTools. Run: DevTools → Lighthouse → Categories: Accessibility → Analyze.

**Coverage:** Runs axe-core plus additional checks. Score 90+ is a reasonable minimum target.

---

### eslint-plugin-jsx-a11y
**npm:** `eslint-plugin-jsx-a11y`

Catches accessibility issues at the code level, before the browser.

```json
// .eslintrc
{
  "plugins": ["jsx-a11y"],
  "extends": ["plugin:jsx-a11y/recommended"]
}
```

Catches: missing alt text, missing labels, improper role usage, missing keyboard event handlers on non-native interactive elements.

---

### @storybook/addon-a11y
**npm:** `@storybook/addon-a11y`

Runs axe-core on every Storybook story. Shows violations in the Storybook panel. Catches issues at the component level, not just the page level.

---

## Browser extensions

### axe DevTools
**Available:** Chrome, Firefox, Edge  
**Provider:** Deque Systems

Runs a complete accessibility audit on the current page. Shows violations categorized by severity. The free version is sufficient for most development use cases.

---

### Accessibility Insights for Web
**Provider:** Microsoft  
**Available:** Chrome, Edge

Two modes:
- **FastPass:** Quick automated checks for common failures
- **Assessment:** Guided manual testing for full WCAG 2.1 compliance

Excellent for structured manual accessibility testing workflows.

---

### WAVE (Web Accessibility Evaluation Tool)
**Provider:** WebAIM  
**Available:** Chrome, Firefox, at wave.webaim.org

Visual overlay showing accessibility features and errors directly on the page. Good for quickly seeing where labels, headings, and ARIA are applied.

---

### Colour Contrast Analyser
**Provider:** TPGi  
**Available:** Windows, macOS (desktop app, not browser extension)

Eyedropper tool to measure contrast ratio between any two colors on screen. The most reliable tool for checking contrast of non-standard color combinations.

---

## Screen readers

### NVDA (NonVisual Desktop Access)
**Platform:** Windows  
**Cost:** Free  
**Browser:** Firefox (recommended) or Chrome

The most widely used screen reader on Windows. Standard testing environment for Windows screen reader testing.

### JAWS
**Platform:** Windows  
**Cost:** Commercial license  
**Browser:** Chrome, Internet Explorer

Most used screen reader in enterprise and by blind users professionally. NVDA is acceptable for development testing.

### VoiceOver
**Platform:** macOS, iOS/iPadOS (built-in)  
**Cost:** Free (included with OS)  
**Browser:** Safari (recommended)

Activate: macOS → System Preferences → Accessibility → VoiceOver → Enable VoiceOver  
Shortcut: `Cmd + F5`

Use for macOS and iOS testing. VoiceOver + Safari is the standard combination.

### TalkBack
**Platform:** Android (built-in)  
**Cost:** Free

Android screen reader. Enable in Accessibility settings.

---

## Contrast and color tools

### WebAIM Contrast Checker
**URL:** webaim.org/resources/contrastchecker

Enter foreground/background colors, returns ratio and pass/fail for WCAG AA and AAA. Simple and reliable.

### Who Can Use
**URL:** whocanuse.com

Shows how a color combination is perceived by users with different types of color blindness and visual impairments. More comprehensive than a simple contrast ratio.

### Accessible Colors
**URL:** accessible-colors.com

Suggests the nearest accessible version of a failing color combination. Useful when a specific color is required and needs to meet contrast.

---

## Manual testing protocols

### Keyboard-only testing
1. Disconnect mouse (or disable trackpad)
2. Tab through every interactive element on the page
3. Verify: visible focus indicator, logical tab order, all elements operable
4. Complete key user flows (form submission, modal interaction, navigation)

### Zoom testing
1. Set browser zoom to 200% (Cmd/Ctrl + "+" twice)
2. Verify: no horizontal scroll, no truncated content, text reflows correctly
3. Set to 400% for stricter check

### High contrast mode (Windows)
1. Windows → Settings → Ease of Access → High Contrast → Enable
2. Verify: all content visible, no information conveyed by color alone

### Color blindness simulation
- Chrome DevTools → More Tools → Rendering → Emulate vision deficiencies
- Test: Deuteranopia (most common color blindness)

---

## ARIA reference

### WAI-ARIA Authoring Practices Guide (APG)
**URL:** www.w3.org/WAI/ARIA/apg

The authoritative guide for implementing ARIA correctly. Includes:
- Pattern examples (dialog, combobox, tabs, accordion, etc.) with keyboard behavior
- ARIA role reference
- Examples with live demos

**Rule:** When implementing a custom interactive widget, check the APG for the correct ARIA role, attributes, and keyboard pattern before writing code.

---

## Learning resources

| Resource | URL | Focus |
|---|---|---|
| WebAIM | webaim.org | Articles, tutorials, tools |
| Deque University | dequeuniversity.com | Courses and reference |
| A11y Project | a11yproject.com | Checklist and community patterns |
| Inclusive Components | inclusive-components.design | Deep component accessibility analysis |
| Sara Soueidan | sarasoueidan.com/blog | ARIA and SVG accessibility |
| Scott O'Hara | scottohara.me | Accessible component implementations |
| Adrian Roselli | adrianroselli.com | Critical, research-backed accessibility writing |
