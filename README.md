# SpaceTime — Interactive Floor Plan & Time Conflict Analyzer

**AEC Computational Design | Final Project | December 2026**

SpaceTime connects **a single architectural floor plan** with the planned activities taking place in its spaces. It helps designers detect double-booked rooms, examine scheduled utilization, and export clear, activity-specific timelines.

**Scope:** one floor, one day, schedule conflicts. No multi-floor alignment, exploded diagram, AI occupancy prediction, or CAD/BIM analysis.

## Open the application

- Repository: https://github.com/cc55165516-netizen/spacetime
- Open `index.html` directly in Chrome or another modern desktop browser.
- Once GitHub Pages is enabled, the expected deployment path is `https://cc55165516-netizen.github.io/spacetime/` (verify before claiming it is live).
- The website is a single self-contained HTML file; no dependencies, accounts, external APIs, or backend are needed.

## What problem does it solve?

Floor plans show **where** rooms are, but activity schedules are often managed in spreadsheets. Connecting the two manually can hide scheduling conflicts and unused time. SpaceTime maps named activities to user-drawn room outlines on the plan, computes overlaps precisely, and explains conflicts visually.

## Main features (V6)

1. Upload a JPG or PNG floor plan, or use the bundled sample.
2. **Choose either of two mapping tools:** the pen tool for irregular polygons, or the **Two-point Rectangle** tool (click opposite corners to generate a four-vertex room, with a live preview). Existing mapped spaces do not block drawing new ones. In Edit mode, drag vertices on either shape.
3. Name spaces, add activities, and enter start/end times.
4. Inspect an interactive time slider; green means in use, gray idle, red schedule conflict.
5. View a dedicated **activity-based timeline** with names, IDs, separate colors, and red hatched conflict intervals.
6. **Choose your own analysis start and end times** (minute precision), or select full-day **00:00–24:00**; room utilization, conflict summaries, activity lanes and exported charts follow this range. View a room-by-time timetable with 15 / 30 / 60-minute display intervals.
7. Export activity-aware PNG and CSV. **PNG activity bars include their ID, activity name and start/end times when space permits**, matching the interactive Activity Timeline; shorter bars use abbreviated labels while the side labels and legend retain complete activity details. Save and restore the complete JSON project with embedded plan image.

## Try the demo in under one minute

1. Load the sample, then select **Shared Room**.
2. Workshop is scheduled **10:00–14:00**; Community Class is **13:00–17:00**.
3. The app reports a **13:00–14:00 / 60-minute conflict**.
4. Change Community Class to **14:00–18:00**. The conflict disappears.
5. Export PNG/CSV, or save the JSON project and re-open it.

## Input → processing → output

- **Input:** one plan image, normalized polygon points, room labels, named activity intervals.
- **Processing:** strict time validation, interval union for occupied minutes, pairwise overlaps, per-minute overlap duration, timetable categorization.
- **Output:** updated plan colors, activity timeline, exact conflict messages, utilization, CSV/PNG, portable JSON.

Scheduled utilization is the union of occupied minutes divided by the **selected analysis window** (default 06:00–22:00; optionally 00:00–24:00 or any valid same-day interval). Overlapping bookings are *not* counted twice. Simultaneous activity in different rooms is not considered a conflict.

## Technology

HTML / CSS / JavaScript in the browser; File API for images and JSON; SVG for polygon mapping and overlays; Canvas for PNG generation; Blob/download URLs for export. Data stays in browser memory until the user explicitly exports it.

## Technical documents

- [Workflow, architecture and sequence diagrams](docs/diagrams.md)
- [Teacher feedback and V4 revisions](docs/teacher-feedback.md)
- [Testing and limitations](docs/testing.md)
- [AI development / scope correction](docs/ai-development.md)

## Custom analysis window (V5–V6)

Use **Analysis Time Range** under the interactive floor plan to choose a start and end time. The defaults are 06:00 and 22:00, but they are **not fixed limits**. For an end of midnight, check **End at 24:00**; or click **Full day**. The app recomputes the slider, activity timeline, timetable cells (including partial final slots), utilization percentage, overlap warnings and PNG/CSV outputs. The selected range is saved in JSON and restored when a project reopens; older V4 JSON files also work.

The range stays within one calendar day. A booking that crosses midnight is **not yet supported**.

## Room mapping modes (V6)

Under **03 / Interactive Floor Plan**, select **▭ 兩點矩形 (Two-point Rectangle)**. Click the first corner of the intended room, move the pointer to preview the outline, and click the opposite corner. A room will be created and selected automatically. Rename it and assign activities in the existing right-hand editor. Press **Esc**, **取消繪製**, or **↶ 上一步點** to discard an unfinished rectangle. Use **↖ 選取／編輯頂點** to adjust any of its four vertices afterwards. Because vertices can be independently edited, the result may become an irregular polygon after editing.

The **✒ 鋼筆繪製** mode remains available for non-rectangular rooms. Both shapes are saved using the same project JSON geometry and take part in exactly the same utilization and conflict analysis.

## Limitations

- Only one floor and a single day's schedule.
- Manual room marking (not automatic architectural recognition or area measurement).
- Straight-line polygon boundaries; no holes/curved handles.
- This analyzes *scheduled* use, not sensor-observed occupancy.
- Projects are saved manually; there is no account/cloud sync.
- Public hosting should not be used to upload private floor plans to the repository itself. In the deployed app, files are processed locally in the browser.

## Academic submission note

This repository contains the published **V6 website and supporting source documentation**. The complete 28-slide Moodle report and locally saved earlier Git history are provided separately in the submission package. GitHub commits created during this upload do not retroactively replace the earlier local history.
