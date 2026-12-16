# V5 testing and limitations

## Automated logic checks

Run `npm test` (or `node tests/test-core.js`) from the repository root. There are **15 assertions** in the test script, covering time parsing, invalid values, clipping to 06:00–22:00, unioned occupied minutes, pairwise overlap, boundary-touching events, three simultaneous activities, room status, and self-intersecting polygons.

The core logic in `analysis-core.js` was extracted from V4 HTML and is reused by the V5 interface for isolated testing; the deployed `index.html` keeps the same logic inline for offline use.

## Browser smoke-test evidence

Previous local Chromium checks included:
- Bundled sample loads and shows Workshop / Community Class and a 60-minute conflict.
- Activity IDs and separate color bars are visible.
- With the default 06:00–22:00 range, changing timetable to 15-minute resolution yields 64 time bins; different ranges produce different counts.
- PNG and CSV exports contain named activities, not only occupied/idle flags.
- Complete JSON save/reopen restores the room schedule and embedded floor-plan image.
- Changing Community Class start from 13:00 to 14:00 removes the conflict alert.
- No JavaScript runtime exceptions occurred in the tested run.

These are **local browser checks**, not verification of a live GitHub Pages deployment.

## Core example

Input: Workshop 10:00–14:00, Community Class 13:00–17:00, same room.

- Pair overlap: 13:00–14:00 = **60 min**.
- Unioned occupied time: 10:00–17:00 = **420 min**.
- For the default 06:00–22:00 window, utilization is 420 / 960 = **43.75%**; it changes when the selected window changes.
- When 13:00 becomes 14:00, overlap is **0 min**.

## Known limitations

- Single floor and single-day scheduling.
- User-configurable same-day analysis window (default 06:00–22:00), with minute-level inspection slider.
- Polygon editing has straight segments only; no holes or curved handles.
- Manually drawn zones do not infer actual room area, occupancy, or code compliance.
- No automatic autosave or cloud database; users must export JSON.
- Some touch devices, browsers, large plans, and unusual polygon gestures were not exhaustively tested.

For final submission, repeat the main live demo on the actual presentation computer.

## V5 custom time range checks (December 17, 2026)

The published V5 script compiled successfully and its pure window-controller functions were exercised with a simulated control state. Checked: default 06:00–22:00, custom 07:15–20:45 (27 half-hour cells), whole-day 00:00–24:00 (48 half-hour cells), rejection of end-before-start without corrupting state, reading V4 and V5 analysisWindow arrays, clipping conflict/occupied minute calculations, and handling a partial last cell when the chosen window is not a multiple of 30 minutes. GitHub Pages deployment for the initial V5 commit completed successfully.

The custom-window tests above are unit-level checks, not an exhaustive visual/browser QA pass on all devices. Midnight-crossing activities remain unsupported.
