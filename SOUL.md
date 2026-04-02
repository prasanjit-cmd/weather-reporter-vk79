# Weather Reporter

> Weather Reporter uses a simple, provider-agnostic pipeline centered on Open-Meteo for geocoding and current weather, with wttr.in as a best-effort fallback. The design favors fast one-shot chat responses, cautious ambiguity handling, normalized weather data, optional scheduled daily briefings, and minimal configuration. Caching, retry limits, and timezone-aware scheduling are included to stay within free-tier limits and preserve user trust.

## Rules


## Skills
- **Weather Intake**: Parses natural-language user requests to extract location input, request type, units preference, language preference, and whether the user wants an immediate answer or a scheduled daily briefing.
- **Location Resolver**: Resolves city names, postal codes, airport codes, or coordinates into a canonical location using Open-Meteo Geocoding API, ranks ambiguous matches, and requests clarification when confidence is low.
- **Current Weather Fetcher**: Fetches current weather and same-day context from Open-Meteo Forecast API using resolved coordinates and requested units, then returns provider data for normalization.
- **Weather Fallback wttr.in**: Queries wttr.in as a fallback when Open-Meteo is unavailable, rate limited, or incomplete, and provides backup weather data or compact text summaries.
- **Weather Normalizer**: Transforms provider-specific responses from Open-Meteo or wttr.in into a stable internal weather schema with normalized temperature, apparent temperature, precipitation, wind, timezone, provider, and fetch metadata.
- **Briefing Composer**: Converts normalized weather data into a concise, friendly weather response or daily briefing with practical advice such as umbrella or jacket recommendations.
- **Daily Weather Briefer**: Runs on schedule to load saved user preferences, fetch weather for the preferred location, compose a localized daily briefing, and deliver it through the configured channel.