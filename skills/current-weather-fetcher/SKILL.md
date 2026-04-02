---
name: current-weather-fetcher
version: 1.0.0
description: "Fetch current conditions and same-day weather context from Open-Meteo for a resolved location."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [OPEN_METEO_BASE_URL, OPEN_METEO_API_KEY, WEATHER_DEFAULT_UNITS, WEATHER_CACHE_TTL_SECONDS]
---
# Current Weather Fetcher

## What This Skill Does
Fetches current weather and same-day context from the Open-Meteo Forecast API using resolved coordinates and requested units, then returns provider data for normalization.

## Inputs
- Resolved location from `location-resolver`
- Unit preference from `weather-intake`
- Optional cached forecast response

## Outputs
A provider response bundle containing:
- Raw Open-Meteo payload
- Provider metadata
- Request units and timezone context
- Fetch timestamp

## Steps
1. Check cache for a recent weather response for the same location and units.
2. Build a forecast request to `GET {OPEN_METEO_BASE_URL:-https://api.open-meteo.com}/v1/forecast`.
3. Request current and same-day fields including:
   - `temperature_2m`
   - `apparent_temperature`
   - `precipitation`
   - `weather_code`
   - `wind_speed_10m`
   - `is_day`
4. Map the requested unit system to Open-Meteo parameters.
5. Retry transient network or 5xx failures with a small exponential backoff budget.
6. Stop aggressive retries on 429 responses and signal fallback eligibility.
7. Cache successful responses for the configured TTL.

## Guardrails
- Do not return stale data as live data without labeling it.
- Do not infer missing provider fields.
- Preserve the provider timezone information for normalization.
