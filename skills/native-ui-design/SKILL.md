---
name: native-ui-design
description: Design or restyle a user interface - a screen, component, page, mockup or prototype for a desktop, mobile or web app - in the platform's own design language by default (Fluent 2 / WinUI on Windows, Apple HIG on macOS and iOS, Material 3 on Android, GNOME or KDE HIG on Linux), after asking the user which style they want; icons from the project's set or the platform's own, text without emoji, and no generic AI-generated look. Use whenever a task creates or changes UI.
compatibility: Any Agent Skills client. Needs web access to read the platform's official guidelines. Uses grill-me from this repository and find-skills from vercel-labs/skills; npx for the optional web checker.
---

# Native UI design

A screen should look like it belongs on its platform, unless the user chose another look. The platform's official
guidelines are the yardstick: they rank above any agent skill, tutorial or habit, and a design skill or tutorial
fills only what they leave open.

**Emoji.** Write without emoji everywhere unless the user asks for them: product UI (labels, buttons, titles,
messages, empty states, sample data), icons, code comments, commit messages and documents.

## 1. Find the platform and what the project already has

Read the project before deciding anything:

- **Target platforms**: from the request, the framework and its build targets (`pubspec.yaml`, `*.csproj`,
  `Package.swift` / Xcode targets, `build.gradle`, `package.json` with Electron or Tauri, a web app).
- **An existing design system**: a component library, theme or token files, a style guide, Figma links in the docs.
- **The icon set in use**: an icon package in the dependencies, or icon calls in the code (`Image(systemName:)`,
  `SymbolIcon`, `Icons.`, `lucide-react`, ...).

Done when the platforms, the design system (or "none") and the icon set (or "none") are named.

## 2. Settle the style

- **The project has a design system**: use it; tell the user and ask only whether a new part may differ.
- **The user described a style clearly**: follow it.
- **Otherwise ask**, through the `grill-me` skill of this repository (invoke it, or read its `SKILL.md`), before any
  design work. Options: the platform's native design language (Recommended, naming it: "Fluent 2 / WinUI 3",
  "Apple HIG with Liquid Glass", "Material 3", "GNOME HIG / libadwaita", ...), then two or three others that fit the
  product (for example a calm neutral look built on the native components, a brand look from the user's colours and
  type), and a way to describe their own.

Web has no native design language; cross-platform apps need one more question. Their branches are in
[references/web.md](references/web.md) and [references/cross-platform.md](references/cross-platform.md).

Done when the user chose a style, or the design system or the user's own description already fixed it.

## 3. Read the guidelines and look up skills

Read the platform's reference file, then the official pages it links, opened directly at the source:

| Platform | Reference |
|---|---|
| Windows | [references/windows.md](references/windows.md) |
| macOS, iOS, iPadOS, watchOS, tvOS, visionOS | [references/apple.md](references/apple.md) |
| Android | [references/android.md](references/android.md) |
| Linux (GNOME, KDE) | [references/linux.md](references/linux.md) |
| Web, and web apps packaged for a desktop or phone | [references/web.md](references/web.md) |
| Flutter, React Native, .NET MAUI, Compose Multiplatform, Electron, Tauri | [references/cross-platform.md](references/cross-platform.md) |

For a platform not listed, find its maker's design guidelines and treat them the same way.

Then look up agent skills for the platform and the UI framework: run `npx skills find <platform or framework>`
(install `find-skills` first if missing: `npx skills add https://github.com/vercel-labs/skills --skill find-skills`).
Each reference file lists known candidates; prefer one the platform's maker publishes. Show the user each candidate
(name, source, installs, what it covers) and ask before installing it. A skill that contradicts the official
guidelines loses; note the conflict in the report.

Done when every guideline page the design relies on has been read and its URL kept, and each skill candidate has the
user's decision.

## 4. Design

- **Components**: the platform's own controls and the UI framework's built-in components first, then the project's
  component library; draw a custom control only when neither has one, styled with the system tokens.
- **Type, colour, materials and motion**: the system font through the platform's text styles, the system or theme
  colours (accent, dynamic colour), and materials and motion through the platform's API (Liquid Glass, Mica, Material
  motion). An imitation in CSS or images of a system material is not native.
- **Icons**, in this order: the set the project already uses; the platform's own (SF Symbols, Segoe Fluent Icons /
  Fluent System Icons, Material Symbols, GNOME symbolic icons, Breeze); a maintained library (Lucide, Phosphor, ...).
  One set per product. Every icon comes from that set, never an emoji, a Unicode glyph or a hand-drawn SVG.
- **Accessibility and adaptation**, as the platform's guidelines define them (each reference file links the pages):
  light and dark following the system setting, contrast, touch and click target sizes, text that scales with the
  user's setting, keyboard and screen reader use, and right-to-left layout when the product is translated. For a deep
  audit, use an accessibility skill.
- **Copy and content**: the product's real content and its own words; buttons name their action ("Save changes").
  User-facing texts go where the project keeps them.
- **Avoid the AI-generated look**: apply every rule of [references/ai-slop.md](references/ai-slop.md). Native
  defaults that a rule there names (a system font, a system material) stay, as that file explains.

## 5. Check before handing over

- Go through each rule of `ai-slop.md`, the icon and emoji rules above, and the accessibility pages of the platform.
- When the app can run, take screenshots of each changed screen in light and dark mode and look at them; fix what
  breaks the guidelines.
- Web: also run `npx impeccable detect <src folder or URL>` ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)),
  after asking the user, since npx downloads it. Treat each finding as a lead to judge against the chosen style.

Done when every rule above was checked against the screens, and what could not be checked (no screenshots, no
detector) is listed.

## 6. Report

State the style chosen and who chose it, the guideline pages used (URLs), the skills used, the icon set, what was
checked and how, and anything deliberately different from the guidelines with its reason.
