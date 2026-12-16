# AI-assisted development record

**Tool:** ChatGPT (interface prototypes, JavaScript processing, slide/document drafts, diagrams and test ideas).

**Student-directed decisions:** define the architectural problem, require user-uploaded floor plans and editable irregular polygons, limit the project to **single-floor activity time conflicts**, and require activity-labeled output.

## Significant mistake, verification and correction

1. **AI proposal:** Earlier iterations expanded the idea to multi-floor alignment and exploded axonometric diagrams.
2. **Problem found:** The student explicitly clarified that SpaceTime should only analyze activity scheduling conflicts in an uploaded floor plan, and observed that earlier presentations still described out-of-scope features.
3. **Verification:** Compared the intended user task and course MVP requirements against existing slides and actual prototype functions.
4. **Correction:** Removed multi-floor/exploded-diagram claims from the final system scope, implementation documentation, and technical diagrams. Focused the website on polygon mapping, time analysis, conflict explanations and exports.

## December 3 instructor feedback

The instructor identified another usability issue: timetable cells showed room use, but not **which activity** was present. An exported image also lacked useful activity identification, and the sequence diagram's arrows were unclear.

**Improvement:** V4 renders one color-coded lane per activity, visible IDs/names, red-striped minute-accurate overlap intervals, and a named export legend. The sequence diagram was redrawn with directed arrows.

**Verification:** 15 logic assertions, local browser checks for overlapping events, named CSV/PNG output, and JSON save/reopen. Human review is still important: AI-generated code was not assumed correct without testing.

## Boundaries

The system uses planned schedules; it does not automatically predict real occupants. GitHub publication status must be verified independently, and the repository's publication commits are distinct from the earlier local development history.
