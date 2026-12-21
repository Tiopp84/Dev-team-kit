---
name: ux-design-system
description: >-
  Define a cohesive Design System and CSS Design Tokens
  (docs/design/design-system.md) covering visual direction, color palette,
  Vietnamese-safe typography, spacing, layout grid, and core component states.
  Pauses for user approval before locking the visual direction.
---

# UX Design System & Tokens

Follow this procedure to establish the visual and interaction foundation before specifying individual screens or implementing frontend components.

## Steps

1. **Read upstream context**
   - Read `docs/ba/discovery.md` and `docs/ba/brd.md` (follow the active `docs-convention` rule).
   - Note the product personality, domain tone, and primary device context from `docs/ba/discovery.md`.

2. **Propose 2–3 distinct visual directions & pause for approval**
   - Avoid generic "purple-gradient SaaS" clichés.
   - For each direction, present: Mood/Personality, Color Palette (dominant + surface + accent + semantic success/warning/danger/info status colors), Vietnamese-safe Font Pairing (e.g., *Plus Jakarta Sans*, *Be Vietnam Pro*, *Manrope*, *Space Grotesk*), and Light/Dark mode stance.
   - **Pause and ask the user** to pick or adjust their preferred direction.

3. **Write `docs/design/design-system.md`**
   Once approved, document concrete, copy-paste-ready specs for `dev-fe`:
   - **Design Tokens (CSS Variables)**: Colors (primary, accent, neutrals, semantic success/warning/danger/info), typography scale, spacing scale (4px/8px base), border radii, shadows, and z-index layers.
   - **Responsive Breakpoints & Layout Grid**: Mobile-first breakpoints (e.g., `<640px`, `640–1024px`, `>1024px`), left-aligned desktop navigation, bottom/accessible mobile navigation.
   - **Core Components & States**: Buttons, Inputs, Badges (status indicators), Cards, Modals/Drawers, Toast/Notification Banner, Skeleton Loaders, and Service/Maintenance Notice Banner.
   - **Accessibility Baseline (WCAG 2.2 AA)**: Contrast ratios (4.5:1 text / 3:1 UI), `44×44px` touch targets, focus rings, `prefers-reduced-motion`.
   - Save to `docs/design/design-system.md` via `write_file`.
