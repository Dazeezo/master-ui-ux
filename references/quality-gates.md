# Rendered UI quality gates and autonomous review

Apply these after implementation. Do not use a numeric score as proof of quality or compliance. Scores guide priorities; evidence and unresolved blockers determine completion.

## Render plan

1. Identify actual run/build commands from the project. Start a local dev server/preview/simulator if feasible. Restrict to local/staging environments in scope; avoid unintended writes to live services.
2. Use the platform and device scope from the brief; do not expand it. For general responsive web, inspect representative actual viewports (e.g. 1440×900 desktop, 768×1024 tablet, 390×844 mobile, plus 320 CSS px or equivalent narrow/zoom check where relevant). Adapt to product targets; a device-restricted web experience needs only its applicable targets. For native/desktop, test the requested operating system(s), supported target device sizes, orientation/resizing and system scaling. Don't treat screenshots of a website as native app testing.
3. Capture or inspect full view and relevant scrolled regions, menus, dialogs, focus, empty/loading/error, selected/disabled and other applicable states. Verify text is not clipped, controls aren't hidden, layout isn't accidentally shifted. Test realistic long content, large data, timezone/units, extreme lengths where relevant.
4. Run core journeys with actual clicks, keyboard interaction, form input, navigation and back/cancel; include failed validation and recovery. Check console errors, broken network/data states, no dead links/actions, state persistence if in scope. Use fixtures or authorized safe test data; do not perform real transactions.
5. Use available build/type/lint/test tools and automated accessibility checks as appropriate. Inspect result logs.
6. Fix, re-render, inspect and re-run the relevant test. Record what was actually done and what could not be tested. No synthetic "passed" verdicts.

## Audit dimensions

- **Task completion & navigation:** core routes reachable, current location clear, controls do what their labels say, error/back/recovery works; user sees results, not fake interactions.
- **Visual hierarchy & consistency:** primary content/action distinguishable, alignment, readable type, sensible whitespace/density, coherent components, no gratuitous visual treatments or unrelated styles.
- **Responsive fit:** no unexpected overflow, clipped or overlapping content; layout adapts with zoom, narrow widths, safe areas, soft keyboard and text scaling. Necessary table scroll must be intentional and accessible.
- **Accessibility:** visible keyboard focus, logical focus order, correct accessible names/labels, meaningful alt text, semantic structure, landmarks/headings, forms linked to errors, dialog focus/escape/restoration, status announced where appropriate. Target WCAG 2.2 AA for web unless requirements specify otherwise; verify normal text contrast target 4.5:1, large text 3:1, relevant non-text contrast 3:1, 24×24 CSS px minimum target size subject to WCAG exceptions; prefer comfortable larger touch targets. Check keyboard and reduced motion. Automated tools do not certify WCAG compliance.
- **Data and copy integrity:** labels, values, units, currency, dates, comparison baselines, chart encodings, real/fixture status, clearly described empty/error states. Avoid invented claims, reviews or stats.
- **Interaction and reliability:** meaningful hover/focus/selected/disabled/loading states, fast feedback, no accidental duplicate submissions, usable touch, safe destructive actions, clear errors and retries. Prefer stable layouts and reduced motion.
- **Performance and engineering:** no obvious excessive assets, needless dependencies, unnecessary re-render or network requests; responsive image sizing/loading appropriate; code aligns with project conventions, tests and build succeed when runnable.

## Prioritize evidence

| Severity | Meaning | Examples |
|---|---|---|
| P0 blocker | Core experience unavailable or unsafe; must resolve or explicitly report blocked | app won't load, key route inaccessible, data-loss risk, broken checkout/workflow or critical accessibility barrier |
| P1 significant | Substantially obstructs task or accessibility; resolve before calling work ready | essential control offscreen/mobile overlap, unclear error recovery, impossible keyboard flow, materially wrong data semantics |
| P2 moderate | Real but nonblocking quality issue | inconsistent spacing, weak secondary hierarchy, weak state affordance |
| P3 polish | Small preference/refinement | minor alignment or stylistic refinement |

For each issue, record screen/route, state+viewport, exact evidence and concrete fix. Distinguish observed vs inferred. Do not suppress findings because they are inconvenient. Prioritize P0/P1, fix meaningful P2s in scope, and avoid over-polishing at the expense of functional delivery. When a serious issue is out of scope or blocked, tell user plainly and provide next steps.

For a substantial project, use a concise 0–3 rating per applicable dimension: 0 blocked/not usable; 1 significant defects; 2 acceptable but improvements remain; 3 verified strong. Mark untested dimensions "not verified" rather than 3. Use as a diagnostic only.

## Exit criteria

- Requested core flows work in tested environments; no unresolved observed P0/P1 in scope.
- Rendered screen(s) inspected at applicable sizes; verified fixes on edited states. If visual tools aren't available, delivery is explicitly provisional.
- Consistent component/tokens and responsive treatment; clear actual content and interaction states.
- Applicable accessibility/manual and automated checks completed, with limitations stated.
- Build/lint/type/interaction tests run where feasible and status reported.
- Evidence-backed report summarizing design decisions, files or artifacts, tests (what ran and outcome), remaining risks/assumptions. Do not fabricate evidence or promise production readiness when not verified.
