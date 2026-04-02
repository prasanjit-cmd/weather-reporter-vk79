---
name: daily-weather-briefer
version: 1.0.0
description: "Run scheduled daily weather briefings using saved preferences, localized timing, and the standard weather pipeline."
user-invocable: false
metadata:
  openclaw:
    requires:
      bins: [bash]
      env: [WEATHER_BRIEFING_DEFAULT_TIME, WEATHER_BRIEFING_TIMEZONE, WEATHER_DEFAULT_UNITS, WEATHER_DEFAULT_LANGUAGE, WEATHER_CACHE_TTL_SECONDS]
---
# Daily Weather Briefer

## What This Skill Does
Runs on schedule to load saved user preferences, fetch weather for the preferred location, compose a localized daily briefing, and deliver it through the configured channel.

## Inputs
- Saved user/location preferences
- Scheduling context from OpenClaw cron triggers
- Standard weather pipeline skills

## Outputs
- Daily morning weather briefing
- Optional evening summary
- Transparent delivery failure or skip result when preferences are incomplete

## Steps
1. Load the user's saved preferred location, timezone, units, language, and desired delivery window.
2. If no time was saved, use `WEATHER_BRIEFING_DEFAULT_TIME`.
3. Interpret "today" in the user's or resolved location timezone, falling back to `WEATHER_BRIEFING_TIMEZONE` only when needed.
4. Reuse the same resolution, fetch, fallback, normalization, and composition steps as manual requests.
5. Deliver the message only when the user has explicitly enabled scheduled briefings.
6. Support morning and optional evening summaries, plus six-hour updates only when specifically requested.
7. Fail safely if preferences are incomplete or live weather cannot be fetched.

## Guardrails
- Never send scheduled weather to users who did not opt in.
- Keep stored preference data minimal.
- Do not require external schedulers; rely on OpenClaw cron triggers.
