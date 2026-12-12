# Night Mode
### Weather
```
/* ── Module shell ── */
.weather-module {
    background: rgba(8, 10, 22, 0.82);
    border: 1px solid rgba(70, 120, 255, 0.18);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
    box-shadow:
        0 0 0 0.5px rgba(70, 120, 255, 0.1),
        0 1px 0 rgba(100, 150, 255, 0.08) inset,
        0 12px 48px rgba(0, 0, 0, 0.65),
        0 0 80px rgba(30, 60, 180, 0.08);
    border-radius: 20px;
}

/* ── Shine — blue-tinted, not white ── */
.weather-module::before {
    background: radial-gradient(
        500px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(60, 100, 220, 0.07),
        transparent 60%
    );
}
.weather-module::after {
    background: radial-gradient(
        300px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(80, 130, 255, 0.35),
        transparent 60%
    );
}

/* ── Header ── */
.w-title {
    font-size: 0.72rem;
    letter-spacing: 0.13em;
    font-weight: 600;
    opacity: 0.65;
}
.w-title-prefix { display: none; }
.w-btn-icon {
    color: rgba(100, 150, 255, 0.25);
    transition: color 0.2s, text-shadow 0.2s;
}
.w-btn-icon:hover {
    color: rgba(110, 160, 255, 0.9);
    text-shadow: 0 0 12px rgba(80, 130, 255, 0.5);
}

/* ── Current section divider ── */
.w-current-info {
    border-left: 1px solid rgba(70, 120, 255, 0.14);
}


}
.w-feels-like {
    opacity: 0.38;
    font-size: 0.74rem;
}
.w-condition {
    opacity: 0.6;
    font-size: 0.84rem;
    letter-spacing: 0.02em;
}
.w-hl-high { opacity: 0.75; font-weight: 600; }
.w-hl-low  { opacity: 0.38; }

/* ── Meta row ── */
.w-meta {
    opacity: 0.6;
    font-size: 0.77rem;
    gap: 18px;
}

/* ── Precip bar ── */
.w-precip-bar {
    background: rgba(255, 255, 255, 0.07);
    height: 4px;
}
.w-precip-fill {
    background: linear-gradient(90deg,
        rgba(50, 90, 210, 0.8),
        rgba(80, 140, 255, 1)
    );
    box-shadow: 0 0 8px rgba(80, 130, 255, 0.4);
}

/* ── Forecast divider ── */
.w-forecast-label {
    border-top: 1px solid rgba(70, 120, 255, 0.1);
    letter-spacing: 0.14em;
    opacity: 0.35;
    font-size: 0.6rem;
    padding-top: 12px;
    margin-bottom: 12px;
}

/* ── Forecast days ── */
.w-day { gap: 3px; }
.w-day-name { opacity: 0.45; font-size: 0.7rem; letter-spacing: 0.04em; }
.w-day-high { font-weight: 500; opacity: 0.85; font-size: 0.82rem; color: #d4e4ff; }
.w-day-low  { opacity: 0.32; font-size: 0.72rem; }
.w-day-pop  {
    color: rgba(100, 160, 255, 0.8);
    font-size: 0.64rem;
    font-weight: 500;
    opacity: 1;
    letter-spacing: 0.01em;
}

/* ── UV Index ── */
.w-uvi       { color: rgba(100, 155, 255, 0.85); font-weight: 600; }
.w-uvi-low       { color: #4cd98a; }
.w-uvi-moderate  { color: #ffd54f; }
.w-uvi-high      { color: #ff9800; }
.w-uvi-very-high { color: #f44336; }
.w-uvi-extreme   { color: #ce93d8; }

/* ── Settings panel inputs ── */
.w-input {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(70, 120, 255, 0.18);
    transition: border-color 0.2s, box-shadow 0.2s;
}
.w-input:focus {
    border-color: rgba(80, 130, 255, 0.55);
    box-shadow: 0 0 0 3px rgba(60, 100, 220, 0.1);
}
.w-input option { background: #090b1a; }

/* ── Buttons ── */
.w-btn-save {
    background: rgba(45, 85, 210, 0.85);
    box-shadow: 0 2px 12px rgba(50, 90, 200, 0.35);
    letter-spacing: 0.02em;
}
.w-btn-save:hover { opacity: 0.9; }
.w-btn-cancel {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.1);
}

/* ── Link & notes ── */
.w-link  { color: rgba(110, 160, 255, 0.7); }
.w-link:hover { color: rgba(130, 175, 255, 1); }
.w-settings-note { opacity: 0.3; }

/* ── Context menu ── */
.w-ctx {
    background: rgba(8, 10, 22, 0.96);
    border: 1px solid rgba(70, 120, 255, 0.22);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.7), 0 0 0 0.5px rgba(60, 100, 220, 0.1);
}
.w-ctx-label { color: rgba(120, 170, 255, 0.55); }
```

### G Calendar
```
/* ── Module shell ── */
.cal-module {
    background: rgba(8, 10, 22, 0.82);
    border: 1px solid rgba(70, 120, 255, 0.18);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
    box-shadow:
        0 0 0 0.5px rgba(70, 120, 255, 0.1),
        0 1px 0 rgba(100, 150, 255, 0.08) inset,
        0 12px 48px rgba(0, 0, 0, 0.65),
        0 0 80px rgba(30, 60, 180, 0.08);
    border-radius: 20px;
}

/* ── Shine — blue-tinted, not white ── */
.cal-module::before {
    background: radial-gradient(
        500px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(60, 100, 220, 0.06),
        transparent 60%
    );
}
.cal-module::after {
    background: radial-gradient(
        300px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(80, 130, 255, 0.32),
        transparent 60%
    );
}

/* ── Header ── */
.cal-title {
    font-size: 0.72rem;
    letter-spacing: 0.13em;
    font-weight: 600;
    opacity: 0.65;
    color: #d4e4ff;
}
.cal-title:hover { opacity: 1; }
.cal-title-icon { display: none; }

.cal-btn-icon {
    color: rgba(100, 150, 255, 0.25);
    transition: color 0.2s, text-shadow 0.2s;
}
.cal-btn-icon:hover {
    color: rgba(110, 160, 255, 0.9);
    text-shadow: 0 0 12px rgba(80, 130, 255, 0.5);
}

.cal-last-refresh {
    color: rgba(120, 170, 255, 0.35);
    font-size: 0.62rem;
    letter-spacing: 0.03em;
}

/* ── Scrollbar ── */
.cal-list {
    scrollbar-color: rgba(70, 120, 255, 0.2) transparent;
}
.cal-list::-webkit-scrollbar-thumb {
    background: rgba(70, 120, 255, 0.2);
}
.cal-settings {
    scrollbar-color: rgba(70, 120, 255, 0.2) transparent;
}
.cal-settings::-webkit-scrollbar-thumb {
    background: rgba(70, 120, 255, 0.2);
}

/* ── Day group separator ── */
.cal-day-group + .cal-day-group {
    border-top: 1px solid rgba(70, 120, 255, 0.08);
}

/* ── Day label ── */
.cal-day-label > span:first-child {
    font-size: 0.6rem;
    letter-spacing: 0.1em;
    color: rgba(140, 180, 255, 0.4);
    font-weight: 700;
}

/* ── Days badge ── */
.cal-days-badge {
    color: rgba(110, 165, 255, 0.85);
    background: rgba(60, 110, 255, 0.1);
    border: 1px solid rgba(70, 120, 255, 0.22);
    font-size: 0.58rem;
    letter-spacing: 0.07em;
}

/* ── Event item ── */
.cal-item:hover {
    background: rgba(60, 100, 220, 0.08);
    border-color: rgba(70, 120, 255, 0.14);
}
.cal-event-title {
    font-size: 0.82rem;
    opacity: 0.88;
    color: #d4e4ff;
}
.cal-event-time {
    font-size: 0.68rem;
    opacity: 0.38;
    letter-spacing: 0.02em;
}

/* ── Task checkboxes ── */
.cal-task-check {
    color: rgba(80, 200, 140, 0.8);
}
.cal-task-check:hover {
    color: #86efac;
}
.cal-task-check.cal-task-overdue {
    color: #fb923c;
}
.cal-item-task--done {
    opacity: 0.35;
}
.cal-item-task--done .cal-task-check {
    color: rgba(255, 255, 255, 0.25);
}

/* ── Overdue badge — keep semantic orange ── */
.cal-overdue-badge {
    color: #fb923c !important;
    background: rgba(251, 146, 60, 0.1) !important;
    border-color: rgba(251, 146, 60, 0.25) !important;
}

/* ── Toggle ── */
.cal-toggle-track {
    background: rgba(255, 255, 255, 0.08);
    border-color: rgba(255, 255, 255, 0.1);
}
.cal-toggle input:checked + .cal-toggle-track {
    background: rgba(45, 85, 210, 0.85);
    border-color: rgba(70, 120, 255, 0.6);
}
.cal-toggle input:checked + .cal-toggle-track::after {
    background: #e0eaff;
}

/* ── Buttons ── */
.cal-btn {
    background: rgba(45, 85, 210, 0.85);
    box-shadow: 0 2px 12px rgba(50, 90, 200, 0.3);
    letter-spacing: 0.02em;
    font-weight: 500;
}
.cal-btn:hover { opacity: 0.9; }

.cal-btn-secondary {
    background: rgba(255, 255, 255, 0.06) !important;
    border: 1px solid rgba(255, 255, 255, 0.1) !important;
}
.cal-btn-danger {
    background: rgba(255, 80, 80, 0.1) !important;
    color: rgba(255, 130, 130, 0.85) !important;
    border: 1px solid rgba(255, 80, 80, 0.22) !important;
}
.cal-btn-danger:hover {
    background: rgba(255, 80, 80, 0.2) !important;
}

/* ── Settings inputs ── */
.cal-settings-input {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(70, 120, 255, 0.18);
    font-size: 0.82rem;
    transition: border-color 0.2s, box-shadow 0.2s;
}
.cal-settings-input:focus {
    border-color: rgba(80, 130, 255, 0.5);
    box-shadow: 0 0 0 3px rgba(60, 100, 220, 0.1);
}
.cal-settings-select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M0 0l5 6 5-6z' fill='rgba(100,150,255,0.5)'/%3E%3C/svg%3E");
}
.cal-settings-select option { background: #090b1a; }
.cal-settings-css { color: rgba(110, 170, 255, 0.8); }

.cal-settings-danger {
    border-top: 1px solid rgba(70, 120, 255, 0.08);
}
.cal-settings-note { opacity: 0.3; }
.cal-note { opacity: 0.28; }

/* ── Onboarding ── */
.cal-onboarding h3 { color: #d4e4ff; opacity: 0.85; }
.cal-onboarding p  { opacity: 0.5; }
```


### Gmail
```
/* ── Module shell ── */
.gmail-module {
    background: rgba(8, 10, 22, 0.82);
    border: 1px solid rgba(70, 120, 255, 0.18);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
    box-shadow:
        0 0 0 0.5px rgba(70, 120, 255, 0.1),
        0 1px 0 rgba(100, 150, 255, 0.08) inset,
        0 12px 48px rgba(0, 0, 0, 0.65),
        0 0 80px rgba(30, 60, 180, 0.08);
    border-radius: 20px;
}

/* ── Shine — blue-tinted ── */
.gmail-module::before {
    background: radial-gradient(
        500px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(60, 100, 220, 0.06),
        transparent 60%
    );
}
.gmail-module::after {
    background: radial-gradient(
        300px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(80, 130, 255, 0.32),
        transparent 60%
    );
}

/* ── Header ── */
.gm-title {
    font-size: 0.72rem;
    letter-spacing: 0.13em;
    font-weight: 600;
    opacity: 0.65;
    color: #d4e4ff;
}
.gm-title:hover { opacity: 1; }
.gm-title-icon { display: none; }

.gm-btn-icon {
    color: rgba(100, 150, 255, 0.25);
    transition: color 0.2s, text-shadow 0.2s;
}
.gm-btn-icon:hover {
    color: rgba(110, 160, 255, 0.9);
    text-shadow: 0 0 12px rgba(80, 130, 255, 0.5);
}

.gm-last-refresh {
    color: rgba(120, 170, 255, 0.35);
    font-size: 0.62rem;
    letter-spacing: 0.03em;
}

/* ── Filter toggle ── */
.gm-filter-toggle {
    background: rgba(255, 255, 255, 0.04);
    border-radius: 12px;
    border: 1px solid rgba(70, 120, 255, 0.15);
}
.gm-filter-btn {
    color: rgba(140, 180, 255, 0.35);
    font-size: 0.68rem;
    letter-spacing: 0.03em;
}
.gm-filter-btn:hover {
    color: rgba(160, 200, 255, 0.7);
}
.gm-filter-btn.gm-filter-active {
    background: rgba(60, 100, 220, 0.3);
    color: #d4e4ff;
}

/* ── Scrollbar ── */
.gm-list {
    scrollbar-color: rgba(70, 120, 255, 0.2) transparent;
}
.gm-list::-webkit-scrollbar-thumb {
    background: rgba(70, 120, 255, 0.2);
}
.gm-reader-body {
    scrollbar-color: rgba(70, 120, 255, 0.2) transparent;
}
.gm-reader-body::-webkit-scrollbar-thumb {
    background: rgba(70, 120, 255, 0.2);
}

/* ── Email items ── */
.gm-item {
    background: rgba(60, 100, 220, 0.05);
    border: 1px solid rgba(70, 120, 255, 0.1);
    border-radius: 8px;
    transition: background 0.15s, border-color 0.15s;
}
.gm-item:hover {
    background: rgba(60, 100, 220, 0.1);
    border-color: rgba(70, 120, 255, 0.22);
}
.gm-sender {
    font-size: 0.82rem;
    opacity: 0.88;
    color: #d4e4ff;
}
.gm-item.gm-unread .gm-sender,
.gm-item.gm-unread .gm-subject {
    font-weight: 600;
    opacity: 1;
}
.gm-subject {
    font-size: 0.76rem;
    opacity: 0.45;
    color: #c0d4ff;
}
.gm-date {
    font-size: 0.7rem;
    opacity: 0.32;
    color: #a0c0ff;
    letter-spacing: 0.01em;
}

/* ── Unread dot ── */
.gm-unread-dot {
    background: rgba(80, 140, 255, 0.9);
    box-shadow: 0 0 6px rgba(70, 120, 255, 0.5);
    width: 5px;
    height: 5px;
}

/* ── Context menu ── */
.gm-ctx-menu {
    background: rgba(8, 10, 22, 0.97);
    border: 1px solid rgba(70, 120, 255, 0.22);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.7), 0 0 0 0.5px rgba(60, 100, 220, 0.1);
    border-radius: 10px;
}
.gm-ctx-item {
    color: rgba(180, 210, 255, 0.85);
    font-size: 0.8rem;
    border-radius: 6px;
}
.gm-ctx-item:hover {
    background: rgba(60, 100, 220, 0.15);
    color: #d4e4ff;
}

/* ── Inline reader ── */
.gm-reader-header {
    border-bottom: 1px solid rgba(70, 120, 255, 0.1);
    padding-bottom: 8px;
}
.gm-reader-subject {
    color: #d4e4ff;
    font-size: 0.84rem;
    font-weight: 500;
}
.gm-reader-from {
    color: rgba(140, 180, 255, 0.4);
    font-size: 0.68rem;
    margin-top: 3px;
}
.gm-reader-close {
    color: rgba(100, 150, 255, 0.3);
    transition: color 0.2s, text-shadow 0.2s;
}
.gm-reader-close:hover {
    color: rgba(110, 160, 255, 0.9);
    text-shadow: 0 0 10px rgba(80, 130, 255, 0.4);
}

/* ── Buttons ── */
.gm-btn {
    background: rgba(45, 85, 210, 0.85);
    box-shadow: 0 2px 12px rgba(50, 90, 200, 0.3);
    letter-spacing: 0.02em;
    font-weight: 500;
}
.gm-btn:hover { opacity: 0.9; }

.gm-btn-secondary {
    background: rgba(255, 255, 255, 0.06) !important;
    border: 1px solid rgba(255, 255, 255, 0.1) !important;
}
.gm-btn-danger {
    background: rgba(255, 80, 80, 0.1) !important;
    color: rgba(255, 130, 130, 0.85) !important;
    border: 1px solid rgba(255, 80, 80, 0.22) !important;
}
.gm-btn-danger:hover {
    background: rgba(255, 80, 80, 0.2) !important;
}

/* ── Settings inputs ── */
.gm-settings-input {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(70, 120, 255, 0.18);
    font-size: 0.82rem;
    transition: border-color 0.2s, box-shadow 0.2s;
}
.gm-settings-input:focus {
    border-color: rgba(80, 130, 255, 0.5);
    box-shadow: 0 0 0 3px rgba(60, 100, 220, 0.1);
}
.gm-settings-select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M0 0l5 6 5-6z' fill='rgba(100,150,255,0.5)'/%3E%3C/svg%3E");
}
.gm-settings-select option { background: #090b1a; }
.gm-settings-css { color: rgba(110, 170, 255, 0.8); }
.gm-settings-link { color: rgba(110, 160, 255, 0.7); }
.gm-settings-link:hover { color: rgba(130, 175, 255, 1); }
.gm-settings-danger { border-top: 1px solid rgba(70, 120, 255, 0.08); }
.gm-settings-note { opacity: 0.3; }
.gm-note { opacity: 0.28; }

/* ── Onboarding ── */
.gm-onboarding h3 { color: #d4e4ff; opacity: 0.85; }
.gm-onboarding p  { opacity: 0.5; }
```


### Clock
```
@import url('https://fonts.googleapis.com/css2?family=Asimovian&display=swap');

/* ── Time ── */
#clock-time {
    font-family: 'Asimovian', sans-serif;
    font-weight: 400;
    color: #bfdbfe;
    letter-spacing: 0.1em;
    text-shadow:
        0 0 30px rgba(70, 120, 255, 0.6),
        0 0 80px rgba(70, 120, 255, 0.25),
        0 0 120px rgba(60, 100, 220, 0.1);
}

/* ── Date ── */
#clock-date {
    font-family: 'Asimovian', sans-serif;
    color: rgba(140, 180, 255, 0.5);
    letter-spacing: 0.22em;
    text-shadow: 0 0 20px rgba(70, 120, 255, 0.35);
}

/* ── Settings panel ── */
#clock-settings-panel {
    background: rgba(10, 12, 28, 0.97);
    border-color: rgba(60, 100, 220, 0.38);
}
.clock-toggle input:checked + .clock-toggle-slider { background: #2a50c8; }
.clock-toggle-row input[type="range"] { accent-color: #4878ff; }
#clock-apply-btn { background: #2a50c8; }
#clock-reset-btn { background: rgba(60, 100, 220, 0.18); }
```

### Links
```
/* ── Category bar ── */
#ql-catbar {
    background: rgba(7, 8, 18, 0.72);
    border-color: rgba(60, 100, 220, 0.38);
}
.ql-cat-on {
    background: rgba(70, 120, 255, 0.85);
    color: #fff;
    box-shadow: 0 1px 8px rgba(70, 120, 255, 0.35);
}

/* ── Folder label ── */
.ql-folder-name {
    color: rgba(140, 180, 255, 0.55);
}

/* ── Link hover ── */
.ql-link:hover {
    background: rgba(70, 120, 255, 0.12);
}

/* ── Add placeholder ── */
.ql-add-box {
    border-color: rgba(70, 120, 255, 0.25);
    color: rgba(110, 160, 255, 0.35);
}
.ql-add-ph:hover .ql-add-box {
    border-color: rgba(70, 120, 255, 0.6);
    color: rgba(110, 160, 255, 0.75);
}

/* ── Drag placeholder ── */
.ql-drag-ph {
    border-color: rgba(70, 120, 255, 0.5);
    background: rgba(70, 120, 255, 0.08);
}

/* ── Context menu ── */
.ql-ctx {
    background: rgba(10, 12, 28, 0.97);
    border-color: rgba(60, 100, 220, 0.38);
}
.ql-ctx-item:hover {
    background: rgba(70, 120, 255, 0.18);
}

/* ── Add / Edit modal ── */
.ql-modal {
    background: rgba(10, 12, 28, 0.97);
    border-color: rgba(60, 100, 220, 0.38);
}
.ql-minput {
    background: rgba(7, 8, 18, 0.9);
    border-color: rgba(60, 100, 220, 0.35);
}
.ql-minput:focus {
    border-color: rgba(80, 130, 255, 0.7);
}
.ql-mbtn-p {
    background: #2a50c8;
}

/* ── Settings panel ── */
.ql-sp-textarea {
    background: rgba(7, 8, 18, 0.9);
    border-color: rgba(60, 100, 220, 0.3);
}

/* ── Link card ── */
.ql-link {
    background: rgba(70, 120, 255, 0.06);
    border: 1px solid rgba(60, 100, 220, 0.22);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
}
.ql-link:hover {
    background: rgba(70, 120, 255, 0.14);
    border-color: rgba(80, 130, 255, 0.42);
    box-shadow: 0 4px 18px rgba(70, 120, 255, 0.18);
}
```
