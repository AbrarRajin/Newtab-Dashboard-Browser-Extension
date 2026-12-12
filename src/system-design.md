# Lumen Newtab — System Design

## Overview

Lumen Newtab is a Chrome Extension that replaces the default new tab page with a modular, customizable dashboard. Modules are self-contained widgets (weather, Gmail, football, clock, search, quick links, pomodoro, background) rendered in a drag-and-drop grid layout.

---

## Project Structure

```
custom Home/
├── manifest.json               # Chrome Extension manifest (MV3, OAuth2 config)
├── manifest.template.json      # Template with placeholder client ID
├── newtab.html                 # Main HTML shell (module containers)
├── newtab.js                   # Module loader + init orchestrator
└── modules/
    ├── layout/                 # Drag-drop grid + module visibility
    ├── clock/                  # Digital clock + date
    ├── searchbar/              # Multi-engine search + autocomplete
    ├── weather/                # OpenWeatherMap integration
    ├── gmail/                  # Gmail API (OAuth2)
    ├── football/               # football-data.org API
    ├── pomodoro/               # Work/break timer with SVG ring
    ├── quicklinks/             # Bookmark organizer (category > folder > link)
    ├── background/             # Background image with blur/dim
    └── settings/               # Export/import configuration as JSON
```

---

## Architecture

### Entry Point

`newtab.html` defines a static DOM skeleton with named containers:

| Container ID       | Module            | Position       |
|--------------------|-------------------|----------------|
| `#module-clock`    | Clock             | Top, static    |
| `#module-searchbar`| Search Bar        | Static         |
| `#module-quicklinks`| Quick Links      | Static         |
| `#modules-grid`    | Cards (draggable) | Grid           |
| `#module-background`| Background       | Hidden panel   |

`newtab.js` is the orchestrator — it restores layout order first (to prevent visual flashing), then calls each module's `init()` function in sequence.

### Module System

Every module is **fully self-contained**:
- Exports a single `init<Module>(container)` function
- Manages its own state via `chrome.storage.local` (with `localStorage` fallback)
- Injects its own CSS (either via `<link>` in HTML or a `<style>` tag created at runtime)
- Offers a settings panel with optional custom CSS injection
- Has no cross-module dependencies (except layout + settings)

**Module lifecycle:**
1. `init()` called with a DOM container element
2. Load saved settings from storage
3. Render loading/onboarding state
4. Fetch external data (if needed), check cache first
5. Render final content
6. Attach event listeners

Re-calling `init()` after settings save is the standard re-render pattern — no explicit listener cleanup needed.

### Storage Pattern

All modules use a unified fallback storage helper:

```js
async function storageGet(key) {
  return new Promise(res => {
    try { chrome.storage.local.get(key, d => res(d[key] ?? null)); }
    catch { try { res(JSON.parse(localStorage.getItem(key))); } catch { res(null); } }
  });
}
```

This allows the code to run both as a Chrome Extension and as a plain web page (for development).

---

## Modules

### Layout (`modules/layout/`)

Manages card ordering and per-module visibility.

**Storage keys:**
- `dashboard_layout_v1` — ordered array of module IDs
- `dashboard_modules_v1` — `{ [moduleId]: boolean }` visibility map

**Drag engine:** Pure mouse events (mousedown/mousemove/mouseup). A floating clone follows the cursor; a dashed placeholder shows the drop target. On drop, new order is persisted.

**Edit mode:** Toggled via a bottom-left panel button. Shows drag handles (`.drag-handle`) and a hint banner over the grid.

**Key CSS classes:**
| Class | Purpose |
|---|---|
| `.grid-module` | Wrapper around each draggable card |
| `.drag-handle` | Pill grip, visible in edit mode only |
| `.drag-placeholder` | Blue dashed drop-target box |
| `.drag-clone` | Fixed-position floating copy during drag |

---

### Clock (`modules/clock/`)

Live digital clock and date display.

**Storage keys:** `clock_toggles` `{ hour24, showSeconds, showAmPm }`, `clock_custom_css`

**Tick interval:** 1 second via `setInterval`.

**Format options:** 12/24-hour, show/hide seconds, show/hide AM/PM (disabled automatically in 24-hour mode).

**CSS targets:** `#clock-time`, `#clock-date`, `#clock-wrapper`

---

### Search Bar (`modules/searchbar/`)

Multi-engine search with live autocomplete and filetype filter.

**Storage keys:** `searchbar_settings` `{ engine, css, showFiletype }`

**Search engines:** Google, Bing, DuckDuckGo, Brave

**Modes:**
- Default → selected engine
- AI Mode → Google with `udm=50`
- ChatGPT → direct to ChatGPT
- YouTube → YouTube search

**Autocomplete:** Google Suggest API, debounced 200 ms. Keyboard navigable (↑ ↓ Enter Escape).

**Filetype filter:** Appends `filetype:ext` to query. Supported: PDF, PNG, JPG, DOCX, XLSX, CSV, MP3, MP4.

**Autocomplete endpoint:** `https://suggestqueries.google.com/complete/search?output=firefox&q=...`

---

### Weather (`modules/weather/`)

Current conditions and 5-day forecast via OpenWeatherMap.

**Storage keys:** `owm_key`, `w_unit` (`"metric"` / `"imperial"`), `w_css`, `w_cache`

**Cache TTL:** 30 minutes.

**Data flow:**
1. No API key → onboarding screen
2. Cache fresh → render immediately
3. Cache stale → `navigator.geolocation` → fetch OWM API → cache → render

**API endpoints:**
- Current weather: `https://api.openweathermap.org/data/2.5/weather`
- 5-day forecast: `https://api.openweathermap.org/data/2.5/forecast`

**Forecast aggregation:** 3-hour slots grouped by local date → daily `{ min, max, icon, pop }`. `pop` = max probability of precipitation across all slots.

**Key CSS classes:**
| Class | Purpose |
|---|---|
| `.w-day` | One day column in forecast strip |
| `.w-day-pop` | Precipitation % (bold, blue, with 🌧 emoji) |
| `.w-day-high` / `.w-day-low` | Temperature range |
| `.w-precip-bar` | Current-day precipitation bar |

---

### Gmail (`modules/gmail/`)

Displays the 5 most recent inbox emails via Gmail API.

**Auth:** Chrome Identity API (`chrome.identity.getAuthToken`). Scope: `gmail.readonly`. Tokens are managed by Chrome; 401 responses trigger automatic eviction + re-auth.

**Storage keys:** `gmail_cache` (3-minute TTL), `gmail_css`, `gmail_refresh_ms` (default 300 000 ms)

**Data flow:**
1. No token → sign-in prompt
2. `getAuthToken(interactive: true)` → OAuth consent flow
3. Fetch 5 messages from INBOX
4. Parse From / Subject / Date headers + label-based unread detection
5. Cache + render

**Auto-refresh:** Configurable interval (right-click settings). "Time ago" timestamps refresh every 30 seconds.

**Key CSS classes:** `.gmail-module`, `.gm-item`, `.gm-sender`, `.gm-subject`, `.gm-unread` (blue dot + bold)

---

### Football (`modules/football/`)

Next scheduled match + last result for a tracked team via football-data.org.

**Storage keys:** `fb_key`, `fb_pid` (team ID), `fb_gmt` (UTC offset), `fb_css`, `fb_cache` (24 h TTL), `fb_last_cache` (24 h TTL)

**Status logic:**

| Condition | State | Badge |
|---|---|---|
| Match started ≤ 2 h ago | LIVE | Green pulse |
| Kickoff ≤ 24 h away | SOON | Yellow countdown (1 s tick) |
| Kickoff > 24 h away | UPCOMING | Blue days countdown (1 min tick) |

**API endpoints:**
- Next: `https://api.football-data.org/v4/teams/{id}/matches?status=SCHEDULED&limit=5`
- Last: `https://api.football-data.org/v4/teams/{id}/matches?status=FINISHED&limit=5`

**Last result section:** Shows home/away crests, score, and a W/L/D outcome badge.

**Key CSS classes:** `.fb-card`, `.fb-time-line`, `.fb-result-score`, `.fb-badge-live`, `.fb-badge-soon`, `.fb-badge-upcoming`

---

### Pomodoro (`modules/pomodoro/`)

Work/break timer with configurable durations and SVG ring progress indicator.

**Storage keys:** `pomo_settings` `{ workMins, shortBreakMins, longBreakMins, sessionsBeforeLong, autoStart }`, `pomo_state` (timestamp-based, for tab-reload recovery)

**Defaults:** 25 min work / 5 min short break / 15 min long break / 4 sessions before long break.

**Phase colors:**
| Phase | Color |
|---|---|
| Work | `#62e362` (green) |
| Short break | `#34d399` (teal) |
| Long break | `#a78bfa` (purple) |

**State recovery:** On init, if a timer was running when the tab closed, elapsed seconds are computed and phases are walked forward to resume at the correct position.

**Audio:** Single beep via `AudioContext` (880 Hz, 0.7 s) on phase completion.

**Key CSS classes:** `.pomo-ring-fg`, `.pomo-time`, `.pomo-phase`, `.pomo-dots`, `.pomo-controls`

---

### Quick Links (`modules/quicklinks/`)

Hierarchical bookmark manager: Category → Folder → Link.

**Storage keys:** `quicklinks_v1` (full tree), `ql_favicon_cache` (data URLs keyed by icon URL), `ql_custom_css`, `ql_open_newtab`

**Data shape:**
```json
{
  "activeId": "cat123",
  "cats": [{
    "id": "cat123",
    "name": "WORK",
    "folders": [{
      "id": "folder1",
      "name": "Tools",
      "links": [{
        "id": "link1",
        "title": "GitHub",
        "url": "https://github.com",
        "iconUrl": "https://www.google.com/s2/favicons?domain=github.com&sz=64"
      }]
    }]
  }]
}
```

**Interactions:**
- Right-click context menu on link / folder / category tab for CRUD operations
- Drag-to-reorder links within a folder
- Modal dialogs for add/edit with live preview
- Auto-detect title from domain hostname if blank
- Auto-detect favicon via Google Favicons service

**Note:** CSS is embedded as a JS constant (`QL_CSS`) in `quicklinks.js` — there is no separate CSS file.

**Key CSS selectors:** `#ql-root`, `#ql-catbar`, `#ql-body`, `.ql-cat`, `.ql-folder`, `.ql-link`, `.ql-icon`, `.ql-lbl`

---

### Background (`modules/background/`)

Background image with blur and dimming controls.

**Storage keys:** `bg_settings` `{ data, fit, dim, blur, sourceUrl, sourceType }`

**Image sources:** Local file upload or remote URL. Images are stored as base64 data URLs for offline support. CORS failures fall back to raw URL.

**Fit modes:** Cover (fill), Contain (letterbox), Tile (repeat).

**DOM layers:**
| Layer | Element | z-index |
|---|---|---|
| Background image | `#bg-blur-layer` | -2 |
| Dim overlay | `#bg-dim-overlay` | -1 |
| Page content | everything else | 0+ |

**Blur handling:** The blur layer is expanded by `blur * 2` pixels on each side (via negative inset) to prevent blurred-edge gaps.

---

### Settings (`modules/settings/`)

Export and import the full dashboard configuration as a JSON file.

**Export:** Reads all whitelisted storage keys → wraps in `{ version, exported, data }` → triggers a file download.

**Import:** Reads a JSON file → validates structure → writes keys back to storage → reloads page.

**Exported keys include:** layout order, module visibility, all API keys, all custom CSS, clock toggles, pomodoro config, quick links data, background settings.

**Security note:** Exported JSON contains API keys — users are warned to keep it private.

---

## Visual Design System

### Colors

| Role | Value |
|---|---|
| Page background | `#0f0f0f` |
| Card background | `rgba(255,255,255,0.06–0.08)` + `backdrop-filter: blur(12px)` |
| Card border | `rgba(255,255,255,0.12–0.15)` |
| Primary accent | `#4f8ef7` (blue) |
| Success / live | `#4cd98a` (green) |
| Warning / soon | `#ffd54f` (yellow) |
| Error | `#ff8080` / `#ffadad` (red) |
| Text | `#fff` with opacity 0.35–1.0 for hierarchy |

### Typography

- **Font family:** `inherit` throughout (browser default / system font)
- **Scale:** 0.6 rem (micro labels) → 0.68 rem (secondary) → 0.8 rem (body) → 1 rem (headings) → 1.2 rem (prominent values)
- **Weight:** 600 for most UI text, 700 for emphasis

### Spacing & Shape

- Card padding: 12–16 px
- Inter-item gap: 6–32 px
- Border radius: 8 px (inputs/buttons) / 16 px (cards)
- Transition duration: 0.12–0.4 s, easing: `ease`

### Custom CSS

Every module exposes a textarea in its settings panel where users can inject arbitrary CSS. Each module creates a `<style id="MODULE-custom-css">` tag and updates it on save.

---

## Chrome Extension Manifest

**Manifest version:** 3

**Permissions:**
| Permission | Reason |
|---|---|
| `storage` | Persist all module settings |
| `geolocation` | Weather module location lookup |
| `identity` | Gmail OAuth2 token acquisition |
| `https://*/*` | Fetch external APIs (OWM, football-data, Gmail, Google Suggest) |

**OAuth2 scopes:** `https://www.googleapis.com/auth/gmail.readonly`

**New tab override:** `"chrome_url_overrides": { "newtab": "newtab.html" }`
