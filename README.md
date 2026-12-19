# Smart Employee Scheduling System — V4 (V3 Flat UI Edition)

## Deliverables
- **`smart_schedule_v4.html`**: Complete, self-contained V4 single-file web application preserving the original V3 flat UI, compact rectangular sections, Navy (`#1F4E79`) header, and familiar 3-step workflow (`① إدخال البيانات` → `② مراجعة وتعديل` → `③ الطباعة`).
- **`smart_schedule_v3_print.backup.html`**: Untouched byte-for-byte backup of the original V3 file (`smart_schedule_v3_print.html`).

## How to Launch
1. **Direct Browser Open (Recommended)**: Double-click `smart_schedule_v4.html` in Google Chrome or Microsoft Edge.
2. **Optional Local Server**:
   ```powershell
   python -m http.server 8765 --directory "C:\Users\0000\.gemini\antigravity\scratch\smart-employee-scheduling-v4"
   ```
   Then open `http://localhost:8765/smart_schedule_v4.html`.

## Key Improvements Over V3
1. **Preserved Original Flat Visual Identity & 3-Step Workflow**: Clean white surfaces, minimal crisp borders, flat `#1F4E79` navy header, original employee grid and compact `.pcard` cards, and the familiar 3-step flow without unnecessary dashboard bloat.
2. **Fast Bulk Daily Employee Selection Modal**: Replaces V3's single-person dropdown with a clean, searchable 29-employee checkbox list supporting multi-select, Select All Available, Clear Selection, 24h/12h toggle, status indicators (Green/Blue/Orange/Red), and strict duplicate/quota/daily-limit validation.
3. **Improved Automatic Scheduling & Assignment Locking**: Fixed V3's slice-shuffle bug with Fisher-Yates tie-breaking, workload balancing, consecutive-day avoidance, separate 24h (`6/day`) and 12h (`1/day`) staffing limits, and lock/unlock protection (`🔒`).
4. **Inline Validation & LocalStorage Persistence**: Live validation strip with jump-to-day links, automatic saving with timestamp, previous-snapshot undo (`↺ تراجع`), and JSON backup export/import.
5. **Measured A4 Landscape Print Engine**: Offscreen DOM measurement packs 3–5 complete days per page with zero split days, repeated table headers, automatic compact fallback for tall rows, orphan-page rebalancing, and final signatures on the last page.
