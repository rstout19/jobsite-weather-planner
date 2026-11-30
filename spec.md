# Jobsite Weather Planner

## Overview

A browser-based planner for screening crane lifts, concrete pours, and roofing against the next seven local days of hourly weather. Users start at Provo, Utah, can choose another location on a Leaflet/OpenStreetMap map, and review daily ratings with the forecast conditions behind them. Ratings are planning indicators only, not authorization to perform work.

## Purpose

Help a site planner screen the next seven days of weather at a jobsite and identify days that may be suitable for crane lifts, concrete pours, and roofing. Ratings are planning indicators only; they do not replace the lift plan, project specifications, manufacturer instructions, or an onsite safety decision.

## First-draft experience

- Open a clickable **Leaflet** map using **OpenStreetMap** tiles, centered on Provo, Utah, with a marker at **40.2338, -111.6585**.
- Clicking the map moves the jobsite marker, displays the selected latitude and longitude, and loads a forecast for that location.
- Show seven local calendar days of hourly forecast data, starting with the current local day.
- Show one daily **Go**, **Caution**, or **No-Go** rating for each activity. Selecting a day opens its hourly weather and the conditions that drove each rating.
- Provide editable crew shift hours in the jobsite's local timezone, defaulting to **[07:00, 17:00)**; include the start hour and exclude the end hour.
- Provide session-only controls for project-specific limits: crane maximum permitted wind gust; concrete cold-/hot-weather plan and any project-specific limits; roofing maximum permitted wind gust and approved installation temperature range. Do not persist these values; missing required limits must not produce Go ratings.
- Keep the spec's screening cutoffs fixed in the first version and label them as planner heuristics, not regulatory limits. Project-specific equipment, material, and plan limits may be entered for the current session and take precedence where applicable.
- If forecast data is unavailable, show an explicit error and do not present stale data as current.
- If any required hourly value is missing for an evaluated hour, show a data-gap notice and withhold that activity's rating rather than rating incomplete data.

## Features

### Feature 1: Crew Shift Hours Filter

- Provide editable whole-hour shift start and end controls, defaulting to **07:00** and **17:00** in the jobsite's local timezone.
- Use the half-open interval **[start, end)** for daily Crane lifts, Concrete pours, and Roofing calculations. Hours outside the active shift must not trigger those ratings.
- Support same-day shifts only: the end must be later than the start. Reject an invalid range clearly and withhold daily ratings until it is corrected.
- For each day, show the minimum forecast temperature from local midnight up to (but not including) the shift start as the **overnight low**, with its local time. Label it as outside the shift and excluded from ratings, even when it crosses an activity threshold.

### Feature 2: 7-Day Weather Delay Exposure Estimator

- Let the user enter a session-only daily crew standby rate in USD and select which of Crane lifts, Concrete pours, and Roofing are scheduled. The rate is blank and no trades are selected by default.
- For each of the seven forecast dates, count the standby rate once if at least one selected trade is rated **No-Go**. Multiple selected trades rated No-Go on the same date still count as one standby day; **Caution** does not incur a No-Go delay cost.
- Show the seven-day potential cost and a date-by-date breakdown identifying the selected trade(s) rated No-Go.
- Treat **No rating** as unknown, never as No-Go. If a date with no confirmed No-Go has a selected trade with no rating, show the known subtotal and clearly mark the overall estimate incomplete. Do not retain old cost results while the forecast is loading or unavailable.

## Forecast data

Use the standard Open-Meteo Forecast API with the selected latitude and longitude, `forecast_days=7`, and `timezone=auto`. Request hourly `temperature_2m`, `precipitation`, `wind_speed_10m`, `wind_gusts_10m`, and `weather_code`, using `temperature_unit=fahrenheit`, `wind_speed_unit=mph`, and `precipitation_unit=inch`. Treat precipitation as the amount accumulated during each forecast hour and apply precipitation thresholds to all Open-Meteo precipitation, including snow. Display units clearly.

Source: [Open-Meteo Forecast API documentation](https://open-meteo.com/en/docs).

## Daily activity ratings

For each activity, evaluate forecast hours in the work window. Use **No-Go** if any No-Go condition applies, otherwise **Caution** if any caution condition applies, otherwise **Go**. Missing required project limits must never produce an unqualified Go. Withhold a rating if required hourly forecast data is missing. Show the triggering hourly value(s) and the threshold alongside each rating.

These are conservative first-draft screening rules, not universal regulatory limits. Project-specific requirements and the applicable equipment or material instructions take precedence. Wind thresholds are entered project limits; do not assume one limit applies to every crane or roofing system.

### Crane lifts

Use the crane/lift plan's maximum permitted wind speed as a required project input. Compare it with the forecast maximum hourly wind gust during the work window:

| Rating | Rule |
|---|---|
| Go | A wind limit is configured and every forecast gust is below 80% of that limit. |
| Caution | No wind limit is configured, or any gust is at least 80% but below 100% of the limit. |
| No-Go | Any gust is at or above the configured limit. |

The 80% caution point is a planner warning heuristic, not an OSHA threshold. The responsible lift authority must check actual wind conditions and the crane manufacturer's instructions before lifting. OSHA requires that wind effects be addressed in accordance with the manufacturer's procedures and prohibits operation above the applicable manufacturer limit.

Source: [OSHA 29 CFR 1926.1417(u), Wind](https://www.osha.gov/laws-regs/regulations/standardnumber/1926/1926.1417).

### Concrete pours

Screen the forecast hourly air temperature and precipitation during the work window:

| Rating | Rule |
|---|---|
| Go | All forecast temperatures are 40–89°F and hourly precipitation stays below 0.01 in per forecast hour. |
| Caution | Any temperature is below 40°F or at least 90°F, or hourly precipitation is at least 0.01 in but below 0.08 in per forecast hour. |
| No-Go | Any temperature is at or below 32°F without a project-approved cold-weather plan; any temperature is above 95°F; or precipitation is at least 0.08 in per forecast hour. |

The 40°F cold-weather screening point is based on ACI's cold-weather concrete guidance. The 90°F and 95°F hot-weather cutoffs and precipitation bands are provisional planner heuristics, not universal ACI acceptance limits. A project-approved cold-/hot-weather plan, mix requirements, and placement/finishing requirements supersede these defaults; if such limits are more restrictive, apply them.

Sources: [ACI 306R, Guide to Cold Weather Concreting](https://www.concrete.org/store/productdetail.aspx?ItemID=306R16); [ACI 305R, Guide to Hot Weather Concreting](https://www.concrete.org/store/productdetail.aspx?ItemID=305R20).

### Roofing

Require the roofing system's approved installation temperature range and maximum permitted wind speed as project inputs. Compare forecast gusts to the configured wind limit and forecast temperatures to the product range:

| Rating | Rule |
|---|---|
| Go | Limits are configured; all gusts are below 80% of the wind limit; temperatures remain more than 5°F inside the product's permitted range; and forecast precipitation is below 0.01 in per forecast hour. |
| Caution | A required limit is missing; gusts are at least 80% but below 100% of the wind limit; temperature is within 5°F of a product temperature boundary; or precipitation is at least 0.01 in per forecast hour. |
| No-Go | Any gust is at or above the wind limit, any temperature is outside the product range, or precipitation is at least 0.04 in per forecast hour. |

The 80% wind warning point, 5°F temperature buffer, and precipitation cutoffs are planner heuristics, not OSHA limits. Confirm that the roof surface and access ways are safe onsite; do not treat a forecast of zero precipitation as proof that a surface is dry.

Sources: [OSHA 29 CFR 1926.501, Duty to have fall protection](https://www.osha.gov/laws-regs/regulations/standardnumber/1926/1926.501); the selected roofing product's manufacturer installation instructions (project-specific).

## Clickable day breakdown

Selecting a day opens a table breakdown for each activity with:

- The day's hourly temperature, precipitation, wind speed, and gusts for the work window.
- The rating, each matched threshold, and the hour(s) that triggered it.
- A clear notice when a required project limit is missing or forecast data is incomplete; withhold the affected rating if required hourly values are missing.

## Hand-worked Day 1 validation

Use this synthetic example to verify the rating rules; it is not a live forecast. Assume the Provo Day 1 work window has temperatures from **44°F to 87°F**, no hour with precipitation at or above **0.01 in per forecast hour**, and a maximum forecast gust of **22 mph**.

| Activity and configured limit | Calculation | Expected rating |
|---|---|---|
| Crane; maximum wind limit **25 mph** | 80% warning point is 20 mph; 22 mph is at least 20 and below 25. | **Caution** |
| Concrete; no more restrictive project limits | Temperatures stay within 40–89°F and every hour's precipitation is below 0.01 in. | **Go** |
| Roofing; maximum wind limit **20 mph**, product temperature range **35–100°F** | The 22 mph gust is at or above the configured 20 mph limit. Temperatures are more than 5°F inside the product range. | **No-Go** |

## Validation

### Live Day 1 cross-check — November 30, 2026

This dated forecast snapshot is separate from the synthetic hand-worked example above. The app's Day 1 work window is 07:00–16:00 local time (the 17:00 hour is excluded) at Provo, UT (40.2338, -111.6585).

| Metric | Open-Meteo values shown in the UI, full work window | weather.gov hourly forecast, available 11:00–16:00 local |
|---|---|---|
| Maximum hourly wind speed | 11.9 mph at 08:00 | 5 mph at 11:00–13:00 |
| Maximum hourly wind gust | 14.5 mph at 10:00 | Not provided in the hourly forecast |
| Minimum temperature | 49°F at 07:00 | 51°F at 11:00 |
| Maximum precipitation probability | Not requested or shown by the app | 9% at 11:00–13:00 |
| Hourly precipitation amount | 0 in/hour throughout the ten work-window hours | Not provided in the hourly forecast |

Using the app's displayed session inputs (crane limit 25 mph; no additional concrete temperature limits or cold-weather plan; roofing limit 20 mph and product range 35–100°F), the hand calculations are:

| Activity | Day 1 calculation | Hand rating | UI rating |
|---|---|---|---|
| Crane lifts | 14.5 mph peak gust is below the 20 mph caution point (80% of 25 mph). | **Go** | **Go** |
| Concrete pours | 49–55°F stays within 40–89°F and hourly precipitation is 0 in/hour, below 0.01 in/hour. | **Go** | **Go** |
| Roofing | 14.5 mph peak gust is below the 16 mph caution point (80% of 20 mph); 49–55°F is more than 5°F inside 35–100°F; hourly precipitation is 0 in/hour. | **Go** | **Go** |

The hand ratings match the app UI. The weather.gov values do **not** exactly match the Open-Meteo values: its hourly forecast response, generated at about 11:36 MST, covered only the remaining 11:00–16:00 portion of the work window. It also provides precipitation probability rather than the hourly precipitation amount used by the app, and does not provide hourly gusts in that response. The sources are broadly consistent on the available mild temperatures and low wind, but this is not a full-window, variable-for-variable validation against weather.gov.

Sources: [Open-Meteo Forecast API](https://open-meteo.com/en/docs); [weather.gov point for these coordinates](https://api.weather.gov/points/40.2338,-111.6585); [weather.gov hourly forecast for its Provo grid cell](https://api.weather.gov/gridpoints/SLC/105,151/forecast/hourly).

## Out of scope

- Work scheduling, lift engineering, concrete mix design, roofing-system selection, or automatic approval to perform work.
- User accounts, project collaboration, notifications, saved locations, and historical weather.
- Live onsite weather sensors or verification of actual roof/surface conditions.
- Permits, OSHA compliance determinations, or replacing a qualified person's judgment.

## Build stages

### Stage 1: Static layout mockup with placeholder data

Build the page structure, responsive layout, Provo map placeholder, seven-day rating calendar, project-limit controls, and hourly table using clearly labeled sample data.

**Verify after Stage 1:**

- The page shows the Provo coordinates, all three activities, seven sample days, and the fixed local work window.
- Placeholder ratings and hourly values are visibly identified as sample data; no live API request is made.
- Project-limit controls are usable and their values are session-only.

### Stage 2: Leaflet map click and live Open-Meteo API fetch

Replace the map placeholder with Leaflet and OpenStreetMap tiles. A map click updates the selected coordinates and fetches the seven-day hourly forecast from Open-Meteo using the specified variables, imperial units, and `timezone=auto`.

**Verify after Stage 2:**

- The initial map center and marker match **40.2338, -111.6585**; clicking elsewhere updates the displayed coordinates and forecast location.
- The request includes all specified hourly fields, seven forecast days, imperial units, and automatic timezone.
- Returned hourly timestamps are interpreted in the selected jobsite's local timezone and precipitation is treated as an hourly accumulation.

### Stage 3: Daily threshold engine and 7-day Go/Caution/No-Go calendar ratings

Implement the activity thresholds and aggregate hourly conditions into daily ratings for all seven forecast days.

**Verify after Stage 3:**

- The hand-worked Day 1 case returns **Caution** for crane lifts, **Go** for concrete pours, and **No-Go** for roofing.
- Test values at, below, and above each threshold, including crane/roofing wind limits, concrete temperature and precipitation bands, and roofing temperature buffers.
- No-Go takes precedence over Caution; missing required limits never produce Go; incomplete required hourly data produces no rating.
- Each day shows a separate rating for crane lifts, concrete pours, and roofing.

### Stage 4: Clickable day-detail breakdown, error states, and mobile polish

Make each day selectable and show its hourly table and rating triggers. Add explicit API and missing-data states, then polish the layout for mobile screens.

**Verify after Stage 4:**

- Selecting each day shows the correct hourly data, rating, threshold, and triggering hour(s).
- API failures, incomplete forecast hours, and missing project limits are communicated clearly; stale data is not presented as current and incomplete data is not rated.
- Changing the crew shift updates all three activities using the inclusive start and exclusive end; invalid and cross-midnight ranges are rejected, and overnight lows are shown but excluded from ratings.
- The delay estimator counts a date once if any selected trade is No-Go, ignores Caution, leaves No rating unknown, and marks a partial subtotal when unresolved selected trades could change the total.
- The map, calendar, controls, and detail table remain usable at mobile viewport sizes.
