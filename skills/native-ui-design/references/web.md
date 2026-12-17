# Web

The web has no design language of its own. The recommended style for SKILL.md step 3 is the first that applies:

1. The project's design system or component library.
2. The look of the operating system the product targets, when the web app is packaged as a desktop or phone app
   (Electron, Tauri, a PWA installed on one platform): read that platform's reference file and use its web kit
   where one exists (Fluent UI React for Windows).
3. For a standalone site: the conventions of its category from SKILL.md step 2 (for example Vercel's look for an AI
   or developer tool), built on the platform defaults below.

The other options of step 3 (a brand look, the user's own description) stay on offer.

## Platform defaults

- **Font**: `system-ui, sans-serif` for the whole interface, including the short paragraphs of a landing page; it
  renders the operating system's own UI font. Long reading (articles, documentation) gets a chosen text face instead,
  since `system-ui` is not meant for long text and can render Latin text poorly with some CJK system fonts. Avoid
  mixing `system-ui` headings with `sans-serif` paragraphs: on macOS that pairs San Francisco with Helvetica.
  https://developer.mozilla.org/en-US/docs/Web/CSS/font-family
- **Theme**: `color-scheme: light dark` on the root and `prefers-color-scheme` or `light-dark()` for custom colours,
  so light and dark follow the system; native form controls then follow too.
  https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme
- **Controls**: native HTML elements (`button`, `select`, `dialog`, `details`, `input` types) before custom widgets.
- **Icons**: the library the project uses; otherwise a maintained library that fits the style (Lucide, Phosphor,
  Material Symbols, Fluent UI System Icons). SF Symbols are licensed for Apple platforms only and cannot ship on the web.
- **Libraries and motion**: [libraries-and-motion.md](libraries-and-motion.md) › "Web".

## Accessibility: WCAG 2.2 level AA

Read these success criteria at the quick reference (https://www.w3.org/WAI/WCAG22/quickref/), not the whole
specification: 1.1.1 Non-text Content, 1.3.1 Info and Relationships (headings in order), 1.4.3 Contrast (Minimum),
1.4.4 Resize Text, 1.4.10 Reflow, 1.4.11 Non-text Contrast, 2.1.1 Keyboard, 2.2.2 Pause, Stop, Hide, 2.3.3 Animation
from Interactions (AAA, but the basis of reduce-motion), 2.4.3 Focus Order, 2.4.6 Headings and Labels, 2.4.7 Focus
Visible, 2.5.8 Target Size (Minimum).

## Screenshots

Headless Chrome (on macOS: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`) follows the operating
system's theme unless told otherwise:

```bash
chrome --headless=new --hide-scrollbars --virtual-time-budget=5000 --window-size=1440,2400 \
  --blink-settings=preferredColorScheme=1 --screenshot=/abs/path/light.png file:///abs/path/index.html  # 1 = light
chrome ... --blink-settings=preferredColorScheme=0 --screenshot=/abs/path/dark.png ...                   # 0 = dark
chrome ... --force-prefers-reduced-motion --screenshot=/abs/path/reduced.png ...                         # reduce motion
```

- Give `--screenshot` an absolute path: with a relative one Chrome writes nothing and prints no error.
- `--force-dark-mode` does not switch the page's `prefers-color-scheme`; use `preferredColorScheme`.
- Headless Chrome will not shrink the window below about 500px. For a phone width, use Playwright or Puppeteer
  device emulation when available, or a temporary wrapper page with `<iframe style="width:390px">` around the page,
  deleted afterwards.
- `--virtual-time-budget` runs scripts but freezes CSS animations and transitions at their start: content revealed on
  scroll looks missing, and a looping demo shows its first frame. Check the content with the reduce-motion capture.
  To see a frame mid-animation, capture a temporary copy with a negative `animation-delay` on the element, or use
  Playwright or Puppeteer in real time (wait, then capture); delete the copies afterwards.

## Agent skill candidates

- `web-design-guidelines` from `vercel-labs/agent-skills`: reviews web UI code against Vercel's Web Interface
  Guidelines. `npx skills add vercel-labs/agent-skills --skill web-design-guidelines`
- `pbakaus/impeccable`: anti-pattern vocabulary and the `detect` checker used in SKILL.md step 6.
- `frontend-design` from `anthropics/skills`: only when the user chose a distinctive custom look over the native,
  category or neutral one, since it steers away from system fonts and defaults.
