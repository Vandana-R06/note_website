# Nota — Minimal Notes App

> A clean, warm-toned notes app built with pure HTML, CSS, and JavaScript. No frameworks. No dependencies. Just three files.

---

## Project Structure

```
nota-app/
├── index.html   — Markup & layout
├── style.css    — All styles, themes & animations
├── app.js       — Logic, state, and DOM interactions
└── README.md    — You're here
```

---

## Getting Started

No build step required. Simply open `index.html` in any modern browser:

```bash
# Option 1 — Open directly
open index.html

# Option 2 — Serve locally (recommended for full feature support)
npx serve .
# or
python -m http.server 8080
```

Then visit `http://localhost:8080` in your browser.

---

## Features

| Feature | Details |
|---|---|
| **Add notes** | Click the `+` button (bottom-right) to open the note modal |
| **Edit notes** | Click any card (or hover → pencil icon) |
| **Delete notes** | Hover a card → trash icon |
| **Search** | Live search in the header — highlights matching text in cards |
| **Dark / Light mode** | Toggle via the moon/sun button in the header — persists across sessions |
| **Grid / List view** | Switch between card grid and single-column list |
| **Color labels** | Pick from 7 accent colors per note (Terracotta, Forest, Slate, Violet, Amber, Rose, Teal) |
| **Persistent storage** | All notes saved to `localStorage` — survive page refresh |
| **Keyboard shortcuts** | `Esc` closes modal · `Ctrl/Cmd + Enter` saves note |
| **Relative timestamps** | "Just now", "3h ago", "2d ago", etc. |
| **Responsive** | Works on mobile, tablet, and desktop |

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl` + `Enter` | Save note (while modal is open) |
| `Escape` | Close modal |
| `Enter` | Open note for editing (when card is focused) |

---

## Design Overview

### Typography
- **Fraunces** (Google Fonts) — serif display font for titles and logo
- **DM Sans** (Google Fonts) — clean humanist sans for body text

### Color Palette

**Light Theme**
| Token | Value | Usage |
|---|---|---|
| `--bg` | `#f5f0ea` | Page background |
| `--surface` | `#fffdf9` | Card / modal background |
| `--accent` | `#c05a2b` | Terracotta — primary action color |
| `--text` | `#2a2118` | Body text |
| `--text-muted` | `#8a7d6e` | Placeholder / secondary text |

**Dark Theme**
| Token | Value | Usage |
|---|---|---|
| `--bg` | `#18140f` | Deep espresso background |
| `--surface` | `#221d16` | Elevated surfaces |
| `--accent` | `#e07040` | Warm amber-orange |

### Animations
- Cards enter with a spring bounce (`cubic-bezier(0.34, 1.56, 0.64, 1)`)
- Modal scales in from slightly below
- FAB rotates 45° on hover
- Cards lift on hover with accent top-bar reveal
- Shake animation on invalid form submission
- Toast notifications slide in/out

---

## File Breakdown

### `index.html`
Pure semantic markup. Sections:
- `<header>` — Logo, search bar, theme toggle
- `<main>` — Stats row, view toggle, notes grid
- `.fab` — Floating action button
- `.modal-overlay` — Add/edit note dialog
- `.toast-container` — Notification slot

### `style.css`
Organised into sections with comment banners:
- CSS custom properties for both light and dark themes
- Header, main layout, stats row
- Note card styles + hover states
- Empty state
- FAB
- Modal + form elements
- Color chip picker
- Toast notifications
- Animations (`cardIn`, `toastIn`, `toastOut`, `shake`)
- Responsive breakpoints (`max-width: 600px`)

### `app.js`
Organised into clear sections:
- **Constants** — color palette, localStorage keys
- **State** — notes array, search query, view mode, selected color
- **Theme** — init + toggle
- **View toggle** — grid ↔ list
- **Color picker** — builds chips dynamically
- **Modal** — open / close + keyboard events
- **Save / Edit / Delete** — CRUD operations
- **Search** — filters notes + re-renders
- **Render** — generates card HTML, attaches events
- **Helpers** — `persist`, `escapeHtml`, `highlight`, `formatDate`, `showToast`, `shake`
- **Seed data** — 3 sample notes on first visit

---

## Browser Support

Works in all modern browsers:

| Browser | Support |
|---|---|
| Chrome 105+ | ✅ Full |
| Firefox 110+ | ✅ Full |
| Safari 16+ | ✅ Full |
| Edge 105+ | ✅ Full |

> `color-mix()` and `:has()` are used for polish — graceful fallback in older browsers.

---

## Local Storage Schema

Notes are stored under the key `nota_notes` as a JSON array:

```json
[
  {
    "id": "lkj3x7abc",
    "title": "My Note",
    "content": "Note body text here.",
    "color": "#c05a2b",
    "createdAt": 1713600000000,
    "updatedAt": 1713600000000
  }
]
```

Theme preference is stored separately under `nota_theme` as `"light"` or `"dark"`.

---

## Customisation

**Add a new accent color:**
```js
// app.js
const NOTE_COLORS = [...existing, '#your-color'];
const COLOR_NAMES  = [...existing, 'Your Color Name'];
```

**Change the default theme:**
```html
<!-- index.html -->
<html lang="en" data-theme="dark">
```

**Adjust card preview lines:**
```css
/* style.css */
.note-body {
  -webkit-line-clamp: 6; /* show more lines */
}
```

---

## License

MIT — free to use, modify, and distribute.