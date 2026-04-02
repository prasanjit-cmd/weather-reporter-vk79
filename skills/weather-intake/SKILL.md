---
name: weather-intake
version: 1.0.0
description: "Parse weather requests into structured intent, location input, preferences, and delivery mode."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [WEATHER_DEFAULT_UNITS, WEATHER_DEFAULT_LANGUAGE]
---
# Weather Intake

## What This Skill Does
Parses natural-language user requests to extract the requested location, request type, units preference, language preference, and whether the user wants an immediate answer or a scheduled daily briefing.

## Inputs
- Raw user message
- Optional saved user defaults for units or language

## Outputs
A structured intake object with fields such as:
- `location_query`
- `request_mode` (`current_weather` or `daily_briefing`)
- `schedule_requested` (`true` or `false`)
- `schedule_time_hint`
- `units` (`metric` or `us`)
- `language`
- `needs_clarification`
- `clarification_reason`

## Steps
1. Detect whether the user is asking about current weather, a daily briefing, or both.
2. Extract a location string from the message, supporting city names, postal codes, airport codes, or coordinate pairs when provided.
3. Detect unit preference from explicit cues like Celsius, Fahrenheit, metric, or US units.
4. Detect language preference when present; otherwise use `WEATHER_DEFAULT_LANGUAGE`.
5. Detect scheduling intent from phrases like "every morning", "daily", or explicit times.
6. If the request lacks a usable location and no saved preference exists, mark the request for clarification.
7. Pass a clean structured object downstream without calling external providers.

## Rules
- Do not fabricate location details.
- Prefer the user's explicit wording over defaults.
- Keep parsing logic deterministic and easy to debug.
- If the message is outside weather scope, return a structured "not_weather" outcome.
