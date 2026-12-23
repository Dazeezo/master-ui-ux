# Product and platform routing

Resolve scope before choosing visual conventions, companion skills, implementation architecture or test matrix. The latest explicit request takes precedence; reuse relevant conversation history and current project evidence to avoid asking questions already answered.

## Intake decision

Maintain an internal brief (or project note for larger work):

- Product: purpose, intended users, and primary task.
- Deliverable: design only, clickable prototype, build, redesign, improvement, or audit.
- Target: one or more explicitly requested product/platform options below.
- Devices/systems: requested supported OS/versions, browser, window size, orientation, form factor, accessibility and input methods.
- Existing code/stack, or new implementation constraints. Choose a reasonable stack only after resolving the platform; use existing stack unless changing it is necessary or requested.
- Out of scope: all platforms, functions and services the user has not requested; clarify ambiguous cases.

If the user says just "design an app," use project/history to resolve it. If still unclear, ask a short question before designing: "What are you building, and which platform should I target: website, web app, Android, iOS, both Android and iOS, or desktop (Windows/macOS/Linux)?" Ask only unanswered parts. For example, if they say "build a mobile app to log energy consumption," ask Android, iOS or both, not what product. If they say "redesign my React dashboard," a browser-based React project and previous web-app context may resolve the platform, but a React Native project would not. If history describes a web app but the latest request says Android, follow Android and do not redesign the old web app without confirmation.

## Routing matrix

| Target | UX direction and implementation | Verification and exclusions |
|---|---|---|
| Website (marketing, information, portfolio, e-commerce catalog) | Content hierarchy, messaging, discoverability, brand, accessibility, responsive navigation and conversion journeys. Use standard web stack; SEO/semantic metadata and performance as relevant. | Browser at requested viewports; usually desktop/tablet/mobile responsive. Do not generate a native app or signed-in application unless requested. |
| Web application | Task flows, navigation, auth/role boundaries when necessary, interactive forms, search, data tables, charts, empty/loading/error states, consistent tokens. Use existing web architecture/API and actual data where in scope. | Real browser flows, desktop/tablet/mobile where supported; keyboard, zoom, responsive states. Do not treat it as a marketing-only site or build native apps. |
| PWA | Web app design plus offline/installation/service-worker behavior only if requested; distinguish platform/browser support. | Verify manifest, cache/refresh/offline and installation on supported browsers/devices when in scope. Do not claim native Android/iOS output. |
| Android only | Android platform conventions, Material patterns where appropriate, native navigation/back, system status/navigation insets, accessibility, tap targets, permissions, lifecycle, keyboard, theme/settings. Use existing Kotlin/Compose or requested native/cross-platform stack. | Android emulator/device or available build toolchain; check relevant versions, supported screen sizes, back behavior, accessibility. Do not produce iOS designs/builds unless requested. |
| iOS only | Apple platform conventions, safe areas, native navigation, Dynamic Type, VoiceOver-friendly controls, sheets, gestures with alternatives, keyboard, permissions and platform appearance. Use existing SwiftUI/UIKit or requested stack. | iOS simulator/device or available toolchain; check requested sizes OS version, accessibility, transitions and lifecycle. Do not produce Android designs/builds unless requested. |
| Android and iOS | Choose native or cross-platform according to brief/stack; share brand, product logic and reusable tokens where appropriate, adapt platform navigation, controls, gestures and insets rather than force a single identical skin. | Test both Android and iOS separately; a successful run on one does not verify the other. Do not add web/desktop outputs just because a framework supports them. |
| Desktop (Windows, macOS, Linux) | Window-aware layout, keyboard and shortcut conventions, menus, file dialogs, focus, resizable panels, density, system scaling and native OS conventions. Use existing platform toolkit or authorized desktop framework. Follow target OS conventions; support multiple OS only when specified. | Test relevant target OS and supported window sizes, keyboard, focus, scaling, dialogs and window lifecycle. Web-based desktop shells still require desktop functionality; do not ship a website, mobile layout or other OS builds unless requested. |

## Cross-platform rules

- Product type determines information architecture and content; platform determines interaction, navigation, view hierarchy, accessibility implementation and delivery format.
- Select a single target by default only when the user explicitly asks or the target is unambiguously established. Avoid conflating responsive web widths with separate native/mobile platforms.
- If multiple targets are requested, maintain one shared product spec and design-token foundation if suitable, with platform-specific components and actual build/test evidence per target.
- Use UI/UX Pro Max for platform-matched principles; apply frontend-design and Vercel guidelines principally to web surfaces (including web-based desktop shell where meaningful). Use Impeccable or Stitch only where support is verified and relevant. Never use HTML-only guidance as evidence of native accessibility conformance.
- Respect supported platform toolchains and runtime limitations. If iOS signing/SDK, Android emulator, Windows/macOS/Linux environment, browser or any other required test tool is missing, disclose the missing validation and supply the closest useful provisional result. Do not silently substitute another platform or claim deployment.
- If scope changes mid-project, confirm the new target from the latest request, reassess architecture/design dependencies and expand only the newly authorized work. Preserve existing unrelated files and deliverables.
