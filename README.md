# Closet — Vinted PWA

A mobile‑first, installable PWA (Android/Samsung optimized) for managing your Vinted closet. Offline‑first, touch‑friendly, and fast.

## Tech Stack
- TypeScript + React + Vite
- Tailwind CSS
- IndexedDB via `idb` (Blobs for photos)
- Hand‑rolled Service Worker + Web App Manifest
- No server required

## Run
```bash
npm i
npm run dev
# open http://localhost:5173
```

## Build
```bash
npm run build
npm run preview
```

## Features
- Inventory / Sold / Analytics tabs
- 3‑step Add wizard (Photo+Title → Details → Price)
- Separate *Take photo* (rear camera) vs *Choose from files* buttons
- Client‑side image compression (JPEG, ~1200px max width, ~0.82 quality)
- Ultra‑compact inventory cards with always‑visible *Mark sold* and *Delete*
- Set support: add/remove units, per‑unit sizes and optional ask price
- Mark sold asks only for *final price* (blank = ask price)
- Sold screen with ask vs final Δ and date
- Analytics: monthly revenue bars + KPIs
- Offline caching with Service Worker; installable PWA
- Export/Import: ZIP with metadata + image blobs

## Accessibility & Mobile Polish
- Touch targets ≥ 48dp
- Handles on‑screen keyboard (VisualViewport) so buttons aren’t covered
- Safe‑area insets; dark mode
- Buttons remain visible in Add wizard; primary actions always in view

## Export / Import
In the **Inventory** header, use the browser dev console to call:
```js
// Export
import('/src/db').then(m => m.exportZip()).then(blob => {
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'closet-export.zip';
  a.click();
});

// Import (choose a .zip made by Export)
const input = document.createElement('input');
input.type = 'file';
input.accept = 'application/zip';
input.onchange = async () => {
  const file = input.files[0];
  const m = await import('/src/db');
  await m.importZip(file);
  location.reload();
};
input.click();
```

## PWA Install on Android
1. Build or run dev over HTTPS/localhost.
2. Visit the app in Chrome on Android (Samsung).
3. When the install prompt appears (or via ⋮ menu → *Install app*), add it to your home screen.

## Notes & Standards
- Touch targets ≥ 48dp (Material)  
- VisualViewport & keyboard handling (MDN)  
- Camera vs files (MDN) — separate buttons, `capture="environment"` for camera  
- IndexedDB Blobs (MDN)  
- Installable PWA needs manifest + SW (web.dev / MDN)

---

**Acceptance Criteria Coverage**
- Primary actions visible in all cards/wizard steps
- Mark sold asks only final price
- Sets with per‑unit management and status roll‑up
- Offline, installable, responsive with 100+ items (small photos)
- Snackbar UNDO implemented (deletes are staged in UI for 5s; see note in code)