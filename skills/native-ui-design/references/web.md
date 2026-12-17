# Web

The web has no design language of its own, so the style comes from somewhere else. Recommend in this order, and ask
the user (SKILL.md step 2) unless the project or the user already settled it:

1. The project's design system or component library.
2. The look of the operating system the product targets, when the web app is packaged as a desktop or phone app
   (Electron, Tauri, a PWA installed on one platform): read that platform's reference file and use its web kit
   where one exists (Fluent UI React for Windows, Material Web or a Material library for Android).
3. A plain, neutral look built on the platform defaults below and the project's component library.

## Platform defaults

- **Font**: `font-family: system-ui, sans-serif`, which renders the operating system's own UI font.
  https://developer.mozilla.org/en-US/docs/Web/CSS/font-family
- **Theme**: `color-scheme: light dark` on the root and `prefers-color-scheme` for custom colours, so light and dark
  follow the system; native form controls then follow too.
  https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme
- **Motion**: honour `prefers-reduced-motion`.
- **Controls**: native HTML elements (`button`, `select`, `dialog`, `details`, `input` types) before custom widgets.
- **Icons**: the library the project uses; otherwise a maintained library that fits the style (Lucide, Phosphor,
  Material Symbols, Fluent UI System Icons). SF Symbols are licensed for Apple platforms only and cannot ship on the web.
- **Accessibility**: WCAG 2.2 level AA. https://www.w3.org/TR/WCAG22/

## Agent skill candidates

- `web-design-guidelines` from `vercel-labs/agent-skills`: reviews web UI code against Vercel's Web Interface
  Guidelines. `npx skills add vercel-labs/agent-skills` (installs the collection; pick the skill when asked).
- `pbakaus/impeccable`: anti-pattern vocabulary and the `detect` checker used in SKILL.md step 5.
- `frontend-design` from `anthropics/skills`: only when the user chose a distinctive custom look over the native or
  neutral one, since it steers away from system fonts and defaults.
