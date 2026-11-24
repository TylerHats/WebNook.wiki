# Dual-Anchor Visual Sticker Studio

The **Visual Sticker Studio** lets you place, resize, rotate, reorder, and layer preset emojis or uploaded custom WebP stickers above or behind your Nook cards — with deterministic alignment across desktop (`1200px`), tablet (`768px`), and mobile (`390px`) viewports.

| Desktop Studio Mode (`1200px`) | Mobile Studio Preview (`390px`) |
| :---: | :---: |
| ![Visual Sticker Studio Desktop](images/sticker-studio-desktop.png) | ![Visual Sticker Studio Mobile](images/sticker-studio-mobile.png) |

---

## Dual-Anchor Positioning Architecture

Both **Visual Sticker Studio** and the live **Nook View** share identical `.nook-container` geometry and tag every rendered section with `data-sticker-anchor="<id>"` (`header`, `c_bio`, `c_music`, ..., `guestbook`).

```mermaid
flowchart TD
  Sticker["Sticker Object (pos_x%, pos_y%, scale, rotation)"] --> Check{"anchor_type?"}
  Check -->|"'card' (Default for new stickers)"| Lookup["Find [data-sticker-anchor='anchor_id']"]
  Lookup -->|"Anchor Found"| CardCoord["Compute Coordinates Relative to Target Card Box"]
  Lookup -->|"Card Hidden / Legacy Fallback"| Fallback["Graceful Fallback to Container %"]
  CardCoord --> Observe["Track via ResizeObserver + MutationObserver"]
  Check -->|"'container' (Free Canvas / Legacy)"| FreeCanvas["Compute Coordinates Relative to Outer .nook-container"]
  FreeCanvas --> Observe
  Observe --> Narrow["Scale Factor Smoothly Clamped on Narrow Screens"]
```

- **Pin to Card (`anchor_type: 'card'`, default):** Stores `(pos_x, pos_y)` as `0.0–100.0%` relative to a specific card (`Profile Header Banner`, `About Me`, `My Music Playlist`, `Top Friends`, `Guestbook Notes`, etc.). When a two-column desktop layout stacks into a single mobile column or an async widget changes height, card-pinned stickers move accurately with their parent card.
- **Free Canvas (`anchor_type: 'container'`):** Stores `(pos_x, pos_y)` relative to the outer `.nook-container`. Toggling between **Pin to Card** and **Free Canvas** (or switching target card in the dropdown) invokes `convertStickerAnchor()` so the sticker holds its exact visual screen location without jumping.
- **Upgrade Compatibility:** Legacy stickers saved prior to `v3.4.0` default cleanly to `anchor_type: 'container'` with their original `(pos_x, pos_y)` coordinates preserved.

---

## Studio Tools & Keyboard Shortcuts

- **Responsive Viewport Switcher:** Preview and test **Desktop (`1200px`)**, **Tablet (`768px`)**, and **Mobile (`390px`)** side-by-side inside the studio before clicking **Save & Return**.
- **On-Canvas Selection Handles:** Select any sticker to reveal top rotate (`↻`, hold `Shift` to snap to `15°` increments), bottom-right scale (`↘`), and delete (`🗑`) controls. Dragging uses pointer capture with preserved grab offset.
- **Ghost Cards Mode:** Renders cards translucent and click-through (`pointer-events: none`) so you can select and tweak stickers positioned on the **Behind Cards** layer.
- **Custom Sticker Upload:** Upload `PNG`, `JPG`, `WebP`, or `GIF` images straight from the studio toolbar (automatically converted to lossless WebP).
- **Keyboard Shortcuts:**
  - `Ctrl+Z` / `Cmd+Z`: Undo
  - `Ctrl+Y` / `Ctrl+Shift+Z`: Redo
  - `Arrow Keys`: Nudge selected sticker by `0.5%` (`Shift + Arrow`: `2.5%`)
  - `Delete` / `Backspace`: Delete selected sticker
