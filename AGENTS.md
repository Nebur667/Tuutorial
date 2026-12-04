# AGENTS.md — Tuutorial

## Scope and working baseline

These instructions apply throughout the Tuutorial repository. Tuutorial is an interactive educational steam pumping station simulator inspired by the historic 1918 Stoomgemaal De Tuut in Appeltern, the Netherlands.

Always inspect the current repository, latest version and existing implementation before modifying anything. The application entry point is `index.html` on `main`. Do not assume a historical release is the current baseline. Preserve user-approved behavior, assets, controls, scenarios and visual design unless the requested task explicitly changes them. These guidelines are constraints, not a backlog of features to implement without approval.

## Architecture and compatibility

- Preserve the self-contained HTML5/CSS/JavaScript/SVG application and single-file distribution. Do not introduce build steps, backend services or external runtime dependencies without approval.
- Reuse existing simulation state, rendering, event handlers, localization, audio and asset mechanisms. Prefer focused changes over unrelated rewrites.
- Keep the original Tuutorial branding, official De Tuut imagery, logo proportions, color scheme and copyright notices intact.
- Never commit secrets, credentials or personal data, or introduce analytics or tracking without approval.

## Educational and historical integrity

- Use the actual machinery and water-management context of Stoomgemaal De Tuut as the historical reference.
- Preserve the distinction between saturated steam, superheated steam, exhaust steam, water and mechanical power.
- Maintain established component relationships: Lancashire boiler, superheater, Stork uniflow steam engine, flywheel and drive, plunger feedwater pump, centrifugal pump, condenser, wet air pump, waterways, sluice and low-water warning whistle.
- Verify historical or engineering claims against credible sources when feasible. Clearly distinguish simplified gameplay models from real-world operating principles.
- Never present simulation thresholds, procedures or virtual stoker achievements as certified training or real equipment operating instructions. Preserve the educational safety disclaimer.

## Simulation and gameplay

- Preserve Demonstration, Normal and Expert modes and their existing differences. Do not enable failures in Demonstration mode unless explicitly requested.
- Keep assembly and component placement, connection/disconnection, operating controls, live dashboard, warnings, repairs, achievements, sound, Easter eggs and game-over scenarios working.
- Inspect existing scenario definitions, timing, eligibility, repair mechanisms and terminal outcomes before changing any failure logic. Preserve unrelated scenarios and mode restrictions.
- Keep simulation state internally consistent: steam supply, firing, water inventory, feedwater, steam consumption, engine motion, coupling and pump output must follow the established model.
- In the existing simplified model, firing with the main steam valve closed must not independently reduce boiler water level. Do not introduce regressions in this behavior.
- Do not silently change pressure, temperature, water-level, timing, consumption or capacity parameters. Check existing values and obtain explicit guidance for material gameplay changes.
- Ensure restart/reset clears relevant timers, active faults, alarms, audio and animation state. Avoid duplicate event triggers and multiple concurrent simulation loops.

## Interface and localization

- Preserve all six languages: Dutch (nl), English (en), German (de), French (fr), Spanish (es) and Italian (it). Update all affected translations, including fault messages, tooltips, achievements and dialogs.
- Preserve color coding: purple for saturated steam, red for superheated steam, light red for exhaust steam, blue for water and brown for mechanical drive; inactive connections remain grey.
- Keep component selector images and placement contours consistent. Preserve readable labels, sensible spacing and unobstructed connections; prevent unintended overlap.
- Ensure drag-and-drop works across the entire intended component hit area with mouse and touch.
- Preserve the responsive layout, especially the diagram above the component selector in mobile/tablet portrait layouts where implemented. Keep dashboard, dialogs, alarms and controls readable without overlapping the machinery.
- Optimize embedded images without unnecessary quality loss; preserve transparency and consistent visual style. Respect third-party asset rights.

## Performance and audio

- Prioritize fast loading, responsive interaction and smooth animation on desktop, tablet and phone.
- Reuse cached SVG/DOM references and existing particle pools. Avoid unnecessary DOM mutations, repeated queries, redundant rendering and allocations in hot loops.
- Prefer event-driven updates for static state and update dynamic elements only as necessary. Pause unnecessary animations and audio work when inactive or when the tab is hidden, preserving intended gameplay timing.
- Preserve synchronization between piston, flywheel, pumps, flow animations and machinery audio. Do not introduce background hum or continuous inactive sound.
- Profile bottlenecks before major architectural changes and avoid increasing file size unnecessarily.

## Validation checklist

Before delivering changes, inspect the diff and run all applicable existing checks. Where browser testing is available, verify:

- Initial load and absence of unexpected console errors.
- Component assembly, hit targets, connections and reset behavior.
- All three modes, operating controls, dashboard and relevant simulation invariants.
- Existing fault triggers, timers, repair actions, warning indicators and terminal outcomes.
- Win conditions, achievements and audio lifecycle.
- All six languages and absence of missing or clipped translations.
- Desktop, tablet and phone layouts in portrait and landscape, including mouse and touch.
- No material regression in load time, responsiveness, animation or embedded asset size.

For time-dependent scenarios, use controlled test conditions where practical rather than waiting through every real-time interval. Do not leave test overrides enabled in production. Explicitly report checks that could not be performed; never claim unperformed tests passed.

## Versioning and Git workflow

- Follow the existing sequential vNNN version convention for application changes. Inspect the current version and increment consistently when preparing a new application release. Documentation-only changes do not require a game-version increment.
- Keep displayed version and release metadata consistent wherever present.
- Use clear, focused commit messages. Prefer a separate branch and pull request for substantial changes; direct commits to main are appropriate when explicitly requested.
- Do not merge, publish a release or deploy to production without maintainer instruction. Distinguish repository commits from external production deployment; note that GitHub Pages may publish automatically from its configured branch.
- Never force-push, rewrite history, overwrite unrelated files or silently remove features. Keep the existing playable baseline recoverable.
- Summarize changed files, version, tests performed, known limitations and assumptions.

## Licensing

The project software is provided under the PolyForm Noncommercial License 1.0.0. Preserve `LICENSE`, the existing copyright notice of Monumentenstichting Baet & Borgh and applicable third-party notices. Do not relicense code or assets without permission. Do not describe the project as OSI-approved open source.
