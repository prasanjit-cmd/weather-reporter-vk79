---
name: location-resolver
version: 1.0.0
description: "Resolve and rank candidate locations with Open-Meteo geocoding and ask for clarification when confidence is low."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [OPEN_METEO_GEOCODING_BASE_URL, OPEN_METEO_API_KEY, WEATHER_CACHE_TTL_SECONDS]
---
# Location Resolver

## What This Skill Does
Resolves city names, postal codes, airport codes, or coordinates into a canonical location using the Open-Meteo Geocoding API, ranks ambiguous matches, and requests clarification when confidence is low.

## Inputs
- Structured intake object from `weather-intake`
- Optional cached geocoding results

## Outputs
A resolved location object with fields such as:
- `resolved_name`
- `latitude`
- `longitude`
- `country`
- `admin1`
- `timezone`
- `confidence`
- `needs_clarification`
- `candidate_locations`

## Steps
1. If coordinates are already present, validate and pass them through as the resolved location.
2. Check cache before making a geocoding request.
3. Call `GET {OPEN_METEO_GEOCODING_BASE_URL:-https://geocoding-api.open-meteo.com}/v1/search` with the location query.
4. Rank results using exactness of name match, country/admin relevance, feature metadata, and population where available.
5. Mark the best candidate as high confidence only when the ranking gap is clear.
6. If several plausible matches remain close, return a clarification prompt instead of guessing.
7. Cache the chosen result for the configured TTL.

## Error Handling
- If geocoding returns no results, ask the user for a clearer place name.
- If the API is unavailable, bubble up a provider failure so fallback logic can decide next steps.
- Respect rate limits and avoid duplicate requests for the same query.

## Guardrails
- Never silently choose a low-confidence Springfield-style match.
- Preserve timezone from the resolved place for downstream date handling.
