# Jobsite Weather Planner

## Purpose

Help a site planner screen the next seven days of weather at a jobsite and identify days that may be suitable for crane lifts, concrete pours, and roofing. Ratings are planning indicators only; they do not replace the lift plan, project specifications, manufacturer instructions, or an onsite safety decision.

## First-draft experience

- Open a clickable map centered on Provo, Utah, with a marker at **40.2338, -111.6585**.
- Clicking the map moves the jobsite marker, displays the selected latitude and longitude, and loads a forecast for that location.
- Show seven local calendar days of hourly forecast data, starting with the current local day.
- Show one daily **Go**, **Caution**, or **No-Go** rating for each activity. Selecting a day opens its hourly weather and the conditions that drove each rating.
- Evaluate the default work window of **07:00–17:00 local time**. The first draft may keep this window fixed.
- If forecast data is unavailable, show an explicit error and do not present stale data as current.

## Forecast data

Use the Open-Meteo Forecast API with the selected latitude and longitude, a seven-day forecast, and automatic local timezone handling. Request hourly temperature at 2 m, precipitation, wind speed and wind gusts at 10 m, and weather code. Treat precipitation as the amount accumulated during each forecast hour. Display units clearly; use °F, mph, and inches in the interface, converting API values as needed.

Source: [Open-Meteo Forecast API documentation](https://open-meteo.com/en/docs).

## Daily activity ratings

For each activity, evaluate forecast hours that overlap the work window. Use **No-Go** if any No-Go condition applies, otherwise **Caution** if any caution condition applies, otherwise **Go**. Missing required project limits must never produce an unqualified Go. Show the triggering hourly value(s) and the threshold alongside each rating.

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
| Go | All forecast temperatures are 40–89°F and hourly precipitation stays below 0.01 in. |
| Caution | Any temperature is below 40°F or at least 90°F, or hourly precipitation is at least 0.01 in but below 0.08 in. |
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

Selecting a day opens a breakdown for each activity with:

- The day's hourly temperature, precipitation, wind speed, and gusts for the work window.
- The rating, each matched threshold, and the hour(s) that triggered it.
- A clear notice when a required project limit is missing or forecast data is incomplete.

## Hand-worked Day 1 validation

Use this synthetic example to verify the rating rules; it is not a live forecast. Assume the Provo Day 1 work window has temperatures from **44°F to 87°F**, no hour with precipitation at or above **0.01 in per forecast hour**, and a maximum forecast gust of **22 mph**.

| Activity and configured limit | Calculation | Expected rating |
|---|---|---|
| Crane; maximum wind limit **25 mph** | 80% warning point is 20 mph; 22 mph is at least 20 and below 25. | **Caution** |
| Concrete; no more restrictive project limits | Temperatures stay within 40–89°F and every hour's precipitation is below 0.01 in. | **Go** |
| Roofing; maximum wind limit **20 mph**, product temperature range **35–100°F** | The 22 mph gust is at or above the configured 20 mph limit. Temperatures are more than 5°F inside the product range. | **No-Go** |

## Out of scope

- Work scheduling, lift engineering, concrete mix design, roofing-system selection, or automatic approval to perform work.
- User accounts, project collaboration, notifications, saved locations, and historical weather.
- Live onsite weather sensors or verification of actual roof/surface conditions.
- Permits, OSHA compliance determinations, or replacing a qualified person's judgment.
