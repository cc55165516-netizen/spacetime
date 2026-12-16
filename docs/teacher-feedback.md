# Instructor feedback (December 3) → V4 corrections

The instructor noted that a room-level summary only indicated **whether** a room was occupied, without showing **which activity** was using it. Conflicts were hard to interpret when the schedule contained many activities, and the exported PNG needed to be informative on its own. A previous sequence diagram also lacked clear arrows.

| Feedback | V4 change |
|---|---|
| Display specific activities | Individually labeled, color-coded activity lanes, with IDs such as S2-A1 and S2-A2 |
| Explain conflicts at a glance | Red hatched exact overlap bands and written names/start/end/duration |
| Improve PNG/CSV report | Activity names, identifiers, colored legend and conflict markings |
| Fix technical sequence diagram | Explicit directed arrows and valid/invalid branches in docs/diagrams.md |

**Demo:** Shared Room: Workshop 10:00–14:00 and Community Class 13:00–17:00. Overlap 13:00–14:00 = 60 minutes. Change Community Class to 14:00–18:00 to resolve.

These improvements address **single-room activity-time conflicts** only, not geometric intersection of separate spaces or building circulation.
