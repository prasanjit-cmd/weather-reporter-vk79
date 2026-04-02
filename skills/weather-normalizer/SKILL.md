---
name: weather-normalizer
version: 1.0.0
description: "Normalize Open-Meteo or wttr.in output into a stable weather schema for downstream messaging."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [WEATHER_DEFAULT_UNITS, WEATHER_BRIEFING_TIMEZONE]
---
# Weather Normalizer

## What This Skill Does
Transforms provider-specific responses from Open-Meteo or wttr.in into a stable internal weather schema with normalized temperature, apparent temperature, precipitation, wind, timezone, provider, and fetch metadata.

## Normalized Schema
- `resolved_name`
- `latitude`
- `longitude`
- `timezone`
- `temperature_c`
- `apparent_temperature_c`
- `weather_code`
- `wind_speed_kmh`
- `precipitation_mm`
- `is_day`
- `fetched_at`
- `provider`
- `source_units`
- `display_units`

## Steps
1. Detect which provider produced the payload.
2. Extract provider fields into the normalized schema.
3. Convert temperatures and wind values into canonical metric storage where necessary.
4. Carry forward the resolved location identity and timezone.
5. Fill provider metadata such as `provider` and `fetched_at`.
6. Preserve enough source detail for response generation without exposing raw provider noise.
7. Return a clean normalized object for the composer.

## Guardrails
- If a required field is missing, surface the gap instead of inventing it.
- Prefer the resolved location timezone over server time.
- Keep the schema stable regardless of provider.
