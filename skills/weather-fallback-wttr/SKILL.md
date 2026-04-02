---
name: weather-fallback-wttr
version: 1.0.0
description: "Use wttr.in as a best-effort fallback when the primary weather path cannot return a trustworthy result."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [WTTR_BASE_URL, WEATHER_DEFAULT_LANGUAGE, WEATHER_DEFAULT_UNITS]
---
# Weather Fallback wttr.in

## What This Skill Does
Queries wttr.in as a fallback when Open-Meteo is unavailable, rate limited, or incomplete, and provides backup weather data or compact text summaries.

## Inputs
- Structured intake object from `weather-intake`
- Resolved location from `location-resolver`
- Failure reason from the primary provider path

## Outputs
A fallback provider bundle containing:
- Raw wttr.in payload or compact text result
- Provider metadata
- Fetch timestamp
- Fallback reason

## Steps
1. Confirm the primary path failed, was rate limited, or returned incomplete data.
2. Build a request to `GET {WTTR_BASE_URL:-https://wttr.in}/{location}` using `format=j1` when structured data is preferred.
3. Pass language and unit preferences where wttr.in supports them.
4. Validate that the fallback response contains usable current-condition fields.
5. Return structured provider data for normalization.
6. If wttr.in also fails, return a transparent live-weather failure instead of improvising.

## Guardrails
- Use this skill only as fallback, not as the default provider.
- Treat wttr.in as best-effort and potentially rate-limited.
- Do not merge partial fallback data with fabricated values.
