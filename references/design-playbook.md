# Product-specific design playbook

Use this reference for substantial design work, especially when companion skills are unavailable.

## 1. Discovery to design brief

Produce or maintain a small set of project-specific facts:
- audience, roles, goals, operating context (office, outdoors, one-handed, intermittent network etc.);
- core job-to-be-done and highest-value primary action;
- actual data and meaning (units, scope, freshness, permissions), content and assets;
- desired visual character, constraints, unresolved assumptions;
- routes/screens, priority order, primary journey, key alternatives and recovery;
- acceptance criteria per key workflow.

Do not over-research relatively straightforward tasks. For bigger work, compare relevant actual workflows and established platform conventions, and use reference design ideas only as inspiration.

## 2. Pick patterns by product

| Product | Key design decisions | Common failure to avoid |
|---|---|---|
| SaaS/admin | Stable navigation and hierarchy; dense tables, filters, sortable data, selected/empty/error states; visible primary workflows | Every metric as a giant card, duplicate navigation, too much whitespace |
| Analytics/operations | Actual questions and actionable metrics; time range, time zone, units, status/freshness, thresholds, trend and comparison labels; data tables or equivalent access | Misleading chart scales, missing baselines, unexplained currency or conflicting units |
| Marketing/portfolio | Focused story, brand typography, purposeful imagery, credible proof and visible conversion action | Generic hero/feature-card template, unsupported customer claims, gratuitous decoration |
| E-commerce | Find/compare products, accessible search/filter/sort, total cost, availability, transparent checkout, error recovery | Surprise fees, dark patterns, misleading scarcity, obstructed dismissal |
| Mobile app | Thumb-friendly interactions, recognizable navigation, native affordances, safe areas, keyboard, scroll, connectivity and platform states | Shrunken desktop layout, cramped touch controls, gestures without alternatives |
| Desktop workflow | Keyboard navigation, predictable panels, appropriate data density, resize behavior, undo, focus/selection | Oversized mobile UI, hidden critical actions, infinite modal nesting |
| Public service/accessible forms | Plain language, clear hierarchy, labels and examples, validation, error summaries, completion status, recoverable drafts when supported | Placeholder-as-label, confusing required/optional fields, error color alone |

When multiple modes apply, prioritize primary user task and device. A solar mini-grid dashboard, for example, should put verified daily generation, consumption, revenue/collections and device health in context with units and dates; CAPEX belongs in financial analysis if requested, not necessarily the daily operations view.

## 3. UX detail checklist

- Keep navigation labels consistent with the user's vocabulary. Prefer fewer clear routes to many shallow destinations.
- Put high-frequency actions near the relevant content; avoid sacrificing clear primary action for visual novelty.
- Show the current location/state, selected item, changed filters, pending action, progress and completion when meaningful.
- Use progressive disclosure for secondary settings. Allow back/cancel and predictable recovery. Preserve user input on recoverable errors.
- Confirm costly/destructive operations and prefer reversible actions where possible; distinguish warnings from neutral updates.
- Start with meaningful empty states and an actionable next step. Loading should not cause major layout shifts. Errors must explain what happened and how to recover without leaking secrets.
- Write concise informative copy. Do not add filler eyebrows, decorative numbering, random badges or text that repeats neighboring labels.
- Design for long content, localization, zoom and scaling. Never hide important information just to fit a screenshot.
- Do not use color as the sole carrier of info. Pair symbols with text or other independent cues.

## 4. Coherent visual specification

For multi-screen work, capture a compact design system in existing project documentation or DESIGN.md. Include only applicable items:
- **Direction:** product character, 1–3 differentiating principles, how this supports the primary task.
- **Color:** background/surface, primary text, muted text, border, accent, status, focus and interaction roles; light/dark modes only as required. Verify contrast rather than trusting palette names.
- **Typography:** family/weights, numeric treatment where useful, display/heading/body/label scales, line-height and legible length. Choose available licensed fonts with suitable fallback.
- **Layout:** spacing scale, margins, max widths, grid, component density, screen breakpoint/adaptation, overflow rules.
- **Components:** buttons, links, inputs, tables/cards, dialogs, menus/navigation, alerts, data visualizations; define normal/hover/focus/active/disabled/loading/error states, selected and expanded states where applicable.
- **Assets:** coherent icon set (use existing library), appropriate photography/illustration or user-provided assets, meaningful alternative text. Avoid gratuitous decoration for data-focused apps.
- **Motion:** short purposeful transitions, reduced-motion alternatives, no interactions exclusively dependent on motion.
- **Responsive behavior:** specific columns -> stack, nav changes, table scroll or alternate views, sticky controls, readable charts. No horizontal page scroll at narrow viewport.
- **Content:** actual primary paths and specific wording; fixture data clearly distinguishable in prototype.

Use a single token vocabulary across components; do not introduce a second arbitrary palette or spacing scale on subsequent screens. Use CSS variables, theme tokens or framework-native equivalents.

## 5. Distinct visual direction

Compare 2–3 directions for a new or redesigned product using layout/hierarchy, imagery, typography, density and interaction differences, not merely alternate accent colors. Decide against task success and brand, visual quality, accessibility and feasibility. Avoid cliché gradients, excessive floating rounded cards, gratuitous shadows, oversized headers, glass effects, all-center compositions and generic stock icons when they are not appropriate. These are not absolute bans: use any treatment intentionally if it serves the product.

Use proportion, spacing, composition and typography to make the interface feel deliberate. A dense operational interface and an expressive campaign site have different quality targets. Keep core task interfaces familiar and predictable even when brand expression is distinctive.

## 6. Implementation choices

Match existing stack and architecture; don't switch framework for aesthetics. Use semantic and accessible native controls. Use reusable primitives and responsive CSS; avoid hardcoding screenshot-specific coordinates or text widths. Preserve real interactions, loading states, data validation, error handling, and existing user state. Build the minimum functionality needed to complete the requested flow; distinguish mock flows from connected backends.
