# System diagrams (V4 implementation)

These diagrams document the implemented **single-floor** floor-plan activity conflict analyzer.

## A. User workflow

```mermaid
flowchart TD
  A[Open SpaceTime] --> B{Load sample, image, or JSON?}
  B -->|Sample or image| C[Display floor plan]
  B -->|Saved JSON| D{Valid project?}
  D -->|No| E[Show error; keep current project]
  D -->|Yes| C
  E --> B
  C --> G[Draw or edit room polygons]
  G --> H[Add activities and start/end times]
  H --> I{Valid time values?}
  I -->|No| J[Show error; keep last valid values]
  J --> H
  I -->|Yes| K[Calculate occupancy and conflicts]
  K --> L[Update plan, activity timeline and timetable]
  L --> M{Revise or export?}
  M -->|Revise| G
  M -->|Export| N[Save JSON / CSV / PNG]
```

## B. System architecture and data flow

```mermaid
flowchart LR
  U[User] -->|Image or project file| FILE[Browser File API]
  U -->|Polygon vertices| SVG[SVG editor]
  U -->|Activity name and HH:MM| FORM[Schedule editor]
  FILE -->|Image data or parsed JSON| STATE[In-memory project state]
  SVG -->|Normalized polygon coordinates| STATE
  FORM -->|Activity records| STATE
  STATE -->|Spaces and time intervals| CALC[JavaScript conflict analysis]
  CALC -->|Statuses, minutes, named overlaps| VIEW[Floor plan and activity timeline]
  STATE -->|Plan and activity data| EXPORT[JSON/CSV/Canvas exporter]
  CALC -->|Computed results| EXPORT
  EXPORT -->|Download files| U
```

## C. Runtime sequence: edit a booking

```mermaid
sequenceDiagram
  actor User
  participant UI as Activity editor
  participant State as Project state
  participant Core as Time engine
  participant View as Floor plan and timeline
  User->>UI: Edit activity start/end
  UI->>Core: Validate HH:MM and positive duration
  alt Invalid
    Core-->>UI: Invalid input
    UI-->>User: Show message and restore prior value
  else Valid
    UI->>State: Save activity record
    State->>Core: Provide activities in selected room
    Core->>Core: Calculate occupied union and overlaps
    Core-->>View: Status, conflict intervals, named pairs
    View-->>User: Update colors, lanes and warnings
  end
```

The message arrows above correct the earlier unclear sequence diagram. No multi-floor or exploded-view modules are part of this project.
