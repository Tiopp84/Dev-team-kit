---
name: ux-audit
description: >-
  Conduct an evidence-based UI/UX, visual aesthetics, and WCAG 2.2 AA
  accessibility audit on design specs or implemented frontend code, producing
  prioritized Impact x Effort fixes with concrete CSS/HTML recommendations.
---

# UI/UX & Accessibility Audit

Use this skill when reviewing existing designs, screen specs, or implemented `frontend/` components.

## Audit Rubric

1. **Usability Heuristics (Research-Backed)**
   - **F-Pattern & Left-Side Bias (NN Group):** Key headings front-loaded; navigation and body content left-aligned (avoid centered nav or centered walls of text).
   - **Recognition Over Recall (Jakob's Law):** Familiar patterns for forms, navigation, and payment confirmation.
   - **Fitts's Law & Mobile Thumb Zones:** Interactive touch targets ≥`44×44px`; primary actions easy to reach on mobile; related actions grouped tightly.
   - **Hick's Law:** Limit/group choices (avoid >5–7 ungrouped options); use progressive disclosure for secondary settings.
   - **Interaction Latency:** Hover/click feedback <100ms; use CSS transitions (≤300ms) instead of heavy JS animations; avoid blocking modals/drawers.

2. **WCAG 2.1 / 2.2 AA Accessibility**
   - Text contrast ≥`4.5:1`, UI component/icon contrast ≥`3:1`; never rely on color alone for status (pair Paid/Pending/Rejected with icons/labels).
   - Full keyboard access (`Tab` / `Enter` / `Esc`) and **Focus Not Obscured (SC 2.4.11)** under sticky headers/banners.
   - **Dragging Alternatives (SC 2.5.7)** and **Redundant Entry (SC 3.3.7)** avoided in multi-step flows.
   - **Accessible Authentication (SC 3.3.8)**: Support password managers/paste.
   - Respect `prefers-reduced-motion`.

3. **Aesthetic & Anti-Slop Check**
   - Verify adherence to `docs/design/design-system.md` tokens (no hardcoded random colors, no generic unstyled defaults).
   - Check Vietnamese diacritic rendering and line-height legibility across headings and small badges.

## Output Format

Report findings concisely, prioritized by **Impact × Effort**:
1. **Verdict** (1 short paragraph)
2. **Critical (Must Fix)** — usability/accessibility blockers, each with: *Problem → User Impact/Principle → Concrete Fix (with CSS/code snippet)*.
3. **High (Should Fix Soon)** — mobile ergonomics, visual hierarchy, conversion friction.
4. **Medium / Polish** — micro-interactions and nice-to-haves.
5. **One Big Win** — single highest-impact improvement if time is limited.
