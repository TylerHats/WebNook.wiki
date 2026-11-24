# Themes & Customization Guide

WebNook features **23 handcrafted themes** organized into five collapsible bookshelves, paired with 5-channel color pickers, Style & Pop overrides, sound effects, ambient micro-animations, modular card ordering, music playlists, and sanitized custom HTML/CSS.

---

## Theme Visual Gallery

| Win9X Classic (`win9x`) | Cozy Cat Café (`cat-cafe`) |
| :---: | :---: |
| ![Win9X Classic Theme](images/theme-win9x.png) | ![Cozy Cat Cafe Theme](images/theme-cat-cafe.png) |
| **Frutiger Aero Win 7 (`frutiger-aero`)** | **Cyberpunk Y2K (`cyberpunk`) + Scanlines & Vibrant Glow** |
| ![Frutiger Aero Theme](images/theme-frutiger-aero.png) | ![Cyberpunk Y2K Theme](images/theme-cyberpunk.png) |

---

## Theme Bookshelves (23 Themes)

- **General:** Modern Glass (`glassmorphism`), Gamer Dark (`discord`), Liquid Crystal Glass (`liquid-glass`), Material You Expressive (`material-expressive`)
- **Retro:** Win9X Classic (`win9x`), Frutiger Aero (Win 7) (`frutiger-aero`), 8-Bit Pixel Arcade (`pixel-arcade`), Fluent OS (`win11`)
- **Cute & Cozy:** Cozy Cat Café (`cat-cafe`), Fluffy Cloud Dream (`cloud-dream`), Magical Girl Kawaii (`magical-girl`), Y2K Retro Pastel (`pastel`), Cozy Coffee (`coffee`), Midnight Velvet (`velvet`)
- **Futuristic:** Cyberpunk Y2K (`cyberpunk`), Synthwave Neon (`synthwave`)
- **Seasonal:** Winter Wonderland (`seasonal-winter`), Cozy Christmas Eve (`christmas`), Festival of Lights (`hanukkah`), Spooky Halloween Night (`halloween`), Spring Blossom (`spring`), Tropical Summer Sun (`summer`), Autumn Harvest (`autumn`)

---

## How Customization & Style Pop Work

```mermaid
flowchart LR
  Preset["1. Bookshelf Theme Preset"] --> Palette["2. 5-Channel Palette Overrides"]
  Palette --> Pop["3. Style & Pop Modifiers (Shape, Blur, Glow, Pattern, Font)"]
  Pop --> FX["4. Sound FX & Ambient Animation Toggles"]
  FX --> CSS["5. Sanitized Custom CSS"]
  CSS --> Render["Live Nook & Studio Container"]
```

Inside **Customizer → Choose Nook Theme & Color Palettes**:

| Customizer Studio & Bookshelves | Responsive Mobile View (`390px`) |
| :---: | :---: |
| ![Theme Engine Bookshelf Customizer](images/customizer-studio.png) | ![Responsive Mobile Nook View](images/live-nook-mobile.png) |

1. **Theme Staging vs Saving:** Clicking a theme preview card stages the palette visually without overwriting your saved theme until you click **Apply & Save Theme** (or discard via **Revert Staged Theme**).
2. **5 Color Channels:** Independently customize **Base Background**, **Card Panel Surface**, **Accent Highlight**, **Main Text Color**, and **Card Border Color** — or snap back anytime with **Reset to Theme Defaults**.
3. **Style & Pop Overrides:**
   - **Corner Shape:** `Theme Default`, `Sharp (2px)`, `Soft (10px)`, `Rounded (20px)`, `Expressive Pill (28px)`
   - **Backdrop Glass Blur:** `Theme Default`, `Crisp / No Blur`, `Subtle (8px)`, `Medium Frost (18px)`, `Heavy Crystal (30px)`
   - **Panel Accent Glow:** `Theme Default`, `Flat / No Glow`, `Soft Ambient Halo`, `Vibrant Neon Pop`
   - **Background Pattern:** `Theme Default`, `Solid / Clean Gradient`, `Polka Dot Matrix`, `Blueprint Grid`, `CRT Scanlines`, `Starfield Sparkle`, `Retro Diagonal Stripes`
   - **Typography Font:** `Outfit`, `Space Grotesk`, `Fredoka`, `Playfair Display`, `JetBrains Mono`, `VT323`, `Press Start 2P`
4. **Sound FX & Ambient Overlays:** Non-blocking particle/overlay atmospheres and Web Audio synth effects adapt dynamically per theme and automatically honor `prefers-reduced-motion`.

---

## Cards, Music & Custom HTML/CSS Security

- **Drag & Button Reordering:** Reorder cards (`bio`, `music`, `friends`, `hobbies`, `movies`, `books`, `steam`, custom `markdown`, custom `html`), rename headers, or duplicate modular showcase blocks.
- **Music Playlists & Audio Streaming:** Upload audio tracks (`MP3`, `WAV`, `OGG`, `FLAC`, `M4A`, `AAC`, `OPUS`, `WEBM`, up to 50 MB; automatically normalized to 44.1 kHz MP3 via `ffmpeg`) alongside Spotify and Apple Music embeds. Clicking **Spotify** or **Apple Music** in the full-track playback hint opens the respective web player in a new tab (`rel="noopener noreferrer"`). HTTP `Range` requests bypass Service Worker caching for reliable browser seeking.
- **HTML & CSS Sanitization:** Custom HTML cards and custom CSS rules are sanitized on both backend persistence and frontend render (`sanitizeHtml`, `sanitizeCss`) to strip `<script>`, `<iframe>`, `<svg>`, inline `on*` handlers, `@import`, `expression()`, and `javascript:` URIs.
