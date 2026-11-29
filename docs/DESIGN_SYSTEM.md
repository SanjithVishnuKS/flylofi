# Design System — Flylofi Focus Flight

## 1. Design Direction
- **Style**: Editorial, tactile aviation & transit instrumentation—machined dark slate surfaces, gold-foil accents, and physical skeuomorphic boarding passes.
- **Tone**: Calm, human-crafted, understated. Avoid generic SaaS/AI landing page tropes.

## 2. Color Palette
- **Background**: `#0b0f11` / `#0e1316` (Machined dark slate)
- **Elevated Surface**: `#12181c`
- **Primary Accent**: `#cb2d50` (Crimson aviation badge)
- **Secondary Accent**: `#d4af37` / `#f7dfa5` (Gold foil & telemetry highlights)
- **Text**: `#fbf8f1` (Warm parchment white)
- **Muted Text**: `#9ba5a0`
- **Borders**: `1px solid rgba(214, 206, 194, 0.14)`

## 3. Typography
- **Display**: `"Outfit"`, `"Plus Jakarta Sans"`, system-ui, sans-serif
- **Body**: `"Plus Jakarta Sans"`, `"DM Sans"`, system-ui, sans-serif
- **Editorial Italic**: `"Playfair Display"`, Georgia, serif
- **Crest**: `"Cinzel"`, Georgia, serif
- **Monospace / Telemetry**: `"JetBrains Mono"`, ui-monospace, SFMono-Regular, monospace

## 4. Strict Anti-AI-Trope Rules
- **No Sparkle Icons**: Never use `✦` anywhere in HTML or CSS. Use `✈`, `›`, or numbered prefixes (`01 /`, `02 /`).
- **No `Space Grotesk`**: Never use `Space Grotesk` in CSS, Google Fonts links, or canvas strings.
- **No Liquid Glass Stacking**: Keep `.topbar` and `.booking` as solid machined slate panels (`backdrop-filter: none`) for both visual crispness and 60fps compositing.
- **No 3-Column Bento Grids**: `.matrix-grid` uses a 2-column hairline-divided editorial ledger (`gap: 1px`) without `translateY` hover bounce.
- **No Prose Em-Dashes (`—`)**: Use colons, commas, or periods in prose copy.
- **No Checkmark Bullets (`✓`)**: Use clean text status labels (`Completed`, `Verified`) in FlightLog tables.
- **Creator Profile**: Show **only** the GitHub SVG icon linking to `https://github.com/SanjithVishnuKS`—no name, no handle text, no location.
