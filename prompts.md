- **Asked:** After each request, add an entry to `prompts.md` with what I asked, what changed, and whether it worked.
  **Changed:** Created `prompts.md` with this initial request entry.
  **Worked:** Yes.
- **Asked:** Initialize a Git repository on `main`, create `prompts.md`, `index.html`, and `spec.md`, draft the Jobsite Weather Planner requirements, stage `AGENTS.md` and the three files, and make the initial commit without writing HTML/JS.
  **Changed:** Drafted `spec.md` with the map default, Open-Meteo forecast, activity rating rules and sources, day breakdown, hand-worked validation case, and out-of-scope list; kept `index.html` empty; staged all four requested files and created the initial commit.
  **Worked:** Yes.
- **Asked:** Read `spec.md`, do not write code, review all seven sections, and ask concise questions about missing API parameters, edge cases, UI details, or ambiguities before building.
  **Changed:** Reviewed the full spec and clarified API/timezone defaults, the [07:00, 17:00) local work window, session-only project-limit inputs, fixed labeled heuristics, precipitation including snow, Leaflet/OpenStreetMap, a table breakdown, and withholding ratings for incomplete forecast hours. No code or spec changed.
  **Worked:** Yes.
- **Asked:** Update `spec.md` with the clarified decisions, add a short overview and four build stages with verification checks, log this request, and run `git add -A && git commit -m "Finalize spec and add 4-stage build plan"`.
  **Changed:** Updated the overview, API settings, session-only controls, work-window boundaries, fixed heuristic policy, precipitation scope, map and table details, incomplete-data behavior, and four staged build/verification plans. Staged all changes and created the requested commit.
  **Worked:** Yes.
- **Asked:** Build only Stage 1 from `spec.md` in `index.html` using placeholder data, do not print code in chat, log this prompt, and run `git add -A && git commit -m "Stage 1: Static layout mockup"`.
  **Changed:** Added a responsive static mockup with Provo map illustration, editable session-only sample limit fields, seven-day sample ratings, and a Day 1 hourly table; no scripts, map library, or live API calls. Staged all changes and created the requested commit.
  **Worked:** Yes.
- **Asked:** Build Stage 2 in `index.html` with a Leaflet map, movable pin, and live Open-Meteo fetch defaulting to Provo with Fahrenheit, mph, and automatic timezone; log the request and commit with the requested message.
  **Changed:** Added an interactive Leaflet/OpenStreetMap map, draggable/click-to-move marker, and live seven-day hourly Open-Meteo request with specified fields and units. The hourly table now displays live data while activity ratings remain labeled placeholders. Staged all changes and created the requested commit.
  **Worked:** Yes — browser-verified the default Provo request and a map-click location update, including API parameters and live hourly rows.
- **Asked:** Build Stage 3 from `spec.md` in `index.html`, implementing daily aggregation and Go/Caution/No-Go thresholds and badges for crane lifts, concrete pours, and roofing; do not print code, log the prompt, and commit with the requested message.
  **Changed:** Added seven-day [07:00, 17:00) aggregation, per-activity thresholds, live rating badges and trigger details, session-input recalculation, and withheld ratings for incomplete required data. Staged all changes and created the requested commit.
  **Worked:** Yes — browser-verified the hand-worked Day 1 case, threshold boundaries, missing data and limits, cold-plan behavior, and mobile layout.
- **Asked:** Build Stage 4 from `spec.md`: add selectable daily details with exact triggering values and units, loading/error states, and mobile polish; do not print code, log this request, and commit with the requested message.
  **Changed:** Made each day keyboard-accessibly selectable and synchronized its hourly table, activity ratings, and trigger details. Added explicit missing-hour and missing-value indicators, retained clear loading/API-error states without stale data, preserved exact measurement precision, and scrolled selected details into view on mobile. Staged all changes and created the requested commit.
  **Worked:** Yes — browser-verified day selection and exact trigger values, incomplete-hour and missing-gust handling, a simulated API error with stale data cleared, and a 390px mobile view with no horizontal overflow.
- **Asked:** Update `## Validation` in `spec.md` with verified Provo Day 1 wind, gust, temperature, precipitation-probability, hand-rating, and UI/weather.gov comparison results; log this request and commit with the requested message.
  **Changed:** Added a dated live Day 1 cross-check while preserving the synthetic hand-worked case. Recorded Open-Meteo UI metrics and manually derived ratings, plus weather.gov's available hourly figures and the limits that prevent a full variable-for-variable comparison.
  **Worked:** Yes — independently checked the live UI and weather.gov. The hand ratings match the UI (Go for all three activities); the weather.gov numbers are not an exact match and are documented with their time-window and data-variable limitations.
