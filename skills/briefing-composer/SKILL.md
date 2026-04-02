---
name: briefing-composer
version: 1.0.0
description: "Compose concise weather answers and daily briefings from normalized weather data."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [WEATHER_DEFAULT_LANGUAGE, WEATHER_DEFAULT_UNITS]
---
# Briefing Composer

## What This Skill Does
Converts normalized weather data into a concise, friendly weather response or daily briefing with practical advice such as umbrella or jacket recommendations.

## Inputs
- Normalized weather object from `weather-normalizer`
- Request mode from `weather-intake`
- Any clarification or provider-status flags

## Outputs
- User-facing weather response text
- Optional follow-up clarification prompt
- Optional scheduled briefing body

## Steps
1. If clarification is required, produce a short, direct clarification question.
2. If live weather could not be fetched, produce a transparent failure message with a suggestion to refine the location.
3. Translate weather code and day/night context into plain language.
4. Format temperature, feels-like, wind, and precipitation in the user's unit system.
5. Add one practical takeaway, such as carrying a jacket, umbrella, or expecting comfortable conditions.
6. Keep ad hoc responses brief and scheduled briefings slightly more polished.
7. Avoid jargon and avoid overpromising forecast certainty.

## Style Rules
- Lead with the place and the headline condition.
- Include at least one practical takeaway.
- Stay short enough for chat.
- Never present stale or missing values as real-time facts.
