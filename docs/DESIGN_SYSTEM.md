# Design System

## 1. Design Direction
- **Style**: Editorial / Tactile Aviation & Transit Instrumentation
- **Mood**: Calm, nocturnal, machined, human-crafted sanctuary
- **Design Principles**:
  - Solid machined dark slate panels over generic blurred "liquid glass".
  - Editorial typography paired with genuine monospace telemetry (`JetBrains Mono`).
  - Physical skeuomorphic interactions (drag-to-tear boarding pass, rubber-stamped visas) over synthetic AI bling.

## 2. Brand
- **Brand Name**: Flylofi Focus Flight
- **Logo**: Crimson aviation monogram (`FF`) + clean GitHub SVG icon for creator attribution
- **Brand Voice**: Quiet, precise, first-person singular (`I` / `my`) in `about.html`; zero hype or buzzwords

## 3. Color Palette
- **Primary**: `#f24c50` / `#e5484d` (Blueprint crimson-coral accent)
- **Secondary**: `#ff6b6e` / `#ff8588` (Soft crimson highlight & eyebrow pill text)
- **Background**: `#0c0c0e` / `#08080a` (Deep matte carbon)
- **Surface**: `#121216` / `#16161b` (Elevated technical slate)
- **Text**: `#ffffff` / `#f4f4f6`
- **Muted Text**: `#8b8b95` / `#a1a1aa`
- **Border**: `rgba(255, 255, 255, 0.08)`
- **Success**: `#59dfa0`
- **Warning**: `#f59e0b`
- **Error**: `#ef4444`

## 4. Typography
- **Font Family**: `"Plus Jakarta Sans", "DM Sans", system-ui, sans-serif`
- **Heading Font**: `"Outfit", "Plus Jakarta Sans", system-ui, sans-serif`
- **Body Font**: `"Plus Jakarta Sans", "DM Sans", system-ui, sans-serif`
- **Editorial Italic**: `"Playfair Display", Georgia, serif`
- **Crest / Display Serif**: `"Cinzel", Georgia, serif`
- **Monospace / Telemetry**: `"JetBrains Mono", ui-monospace, SFMono-Regular, monospace` (Never use `Space Grotesk`)
- **H1**: `clamp(1.6rem, 3vw, 2.5rem)` / `800` / `1.1`
- **H2**: `1.25rem–1.5rem` / `700` / `1.2`
- **H3**: `1rem–1.15rem` / `700` / `1.3`
- **Body**: `0.875rem–0.95rem` / `400–500` / `1.6`
- **Small**: `0.7rem–0.78rem` / `600` / `1.4`

## 5. Spacing
- **Base Unit**: `4px`
- **Spacing Scale**: `4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px / 96px`

## 6. Border Radius
- **Small**: `6px–8px` (Spec ledger, inputs, buttons)
- **Medium**: `12px–14px` (Seat maps, destination cards)
- **Large**: `18px–22px` (Booking panel, boarding pass)
- **Pill**: `999px` (Mode pills, toast notifications, mystery buttons)

## 7. Shadows
- **Small**: `0 4px 14px rgba(0, 0, 0, 0.28)`
- **Medium**: `0 12px 32px rgba(0, 0, 0, 0.45)`
- **Large**: `0 36px 90px -16px rgba(0, 0, 0, 0.75)`

## 8. Buttons
- **Primary Button**: Solid crimson/gold gradient or dark slate with `#d4af37` border, crisp focus outline, zero `translateY` AI bounce on editorial cells.
- **Secondary Button**: `rgba(255, 255, 255, 0.04)` with `1px solid rgba(214, 206, 194, 0.18)` border.
- **Danger Button**: Crimson tint `rgba(203, 45, 80, 0.18)` with `rgba(203, 45, 80, 0.45)` border.
- **Disabled**: `opacity: 0.45`, `cursor: not-allowed` (e.g., locked driver/captain seats).
- **Loading**: Immediate tactile audio/toast feedback without blocking UI.

## 9. Inputs
- **Default**: Dark slate `#0b0f11` with `1px solid rgba(214, 206, 194, 0.18)` border.
- **Focus**: `#d4af37` border highlight.
- **Error**: `#ef4444` border with clear inline message.
- **Disabled**: Reduced opacity, non-interactive.
- **Placeholder**: Muted `#9ba5a0`.

## 10. Cards
- `.booking`: Solid machined slate `#0e1316`, `backdrop-filter: none`, `22px` radius.
- `.matrix-grid` / `.matrix-card`: 2-column hairline-divided editorial ledger (`gap: 1px`, `#0d1215` background, `0` radius cells inside `8px` framed container).

## 11. Navigation
- **Header**: Sticky `.topbar` (`66px`, solid `rgba(11, 15, 17, 0.98)`, `backdrop-filter: none`) with `Download App`, `Passport & Log`, `About Me`, `✈ Board`, and `Home`.
- **Wizard Stepper**: 4-step guided bar + `Next →` / `← Back` footers + direct entry buttons.
- **Mobile Navigation**: Responsive wrapping topbar and touch-friendly drag/tap boarding pass.

## 12. States
- **Loading**: Lazy `#cruiseFrame` (`about:blank` until launch) avoids upfront media stalls.
- **Empty**: Friendly fallback messaging in route search and FlightLog when filters match zero items.
- **Error**: Inline radar error fallback and `503`/`504` edge responses with `Retry-After`.
- **Success**: `#flylofiToast` confirmation + landing visa stamp.
- **Disabled**: Driver/captain seats clearly marked non-selectable.

## 13. Icons
- **Icon Library**: Inline SVGs (GitHub mark) + functional transit/aviation glyphs (`✈`, `🚗`, `🚌`, `🎲`, `🛂`).
- **Default Size**: `18px–24px` for SVG icons.
- **Forbidden**: Never use `✦` sparkles or `✓` checkmark bullets.

## 14. Responsive Design
- **Mobile (`<= 600px`)**: Single-column wizard & 1-column spec ledger, lower tear threshold (`26px–30px`).
- **Tablet (`601px–960px`)**: Compact 2-column grids, scrollable destination carousel.
- **Desktop (`> 960px`)**: Side-by-side booking concierge + live interactive boarding pass.

## 15. Accessibility
- Use semantic HTML (`<header>`, `<main>`, `<section>`, `<article>`, `<fieldset>`).
- Maintain sufficient contrast (`#fbf8f1` on `#0e1316`).
- Support keyboard navigation (`tabindex="0"`, `role="option"`, `aria-selected`).
- Provide visible focus states and `aria-label` on icon-only links (GitHub profile).
- Do not rely only on color (pair status with text labels).
