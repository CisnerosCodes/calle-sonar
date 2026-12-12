<div align="center">

<img src="docs/images/logo.svg" width="84" alt="Calle Sonar logo">

# Calle Sonar

**Foot traffic forecasts for Austin food trucks.**
Where the crowds will be, when, and what it's worth, in English or Spanish.

![Claude](https://img.shields.io/badge/Claude-Sonnet_5.5-d97757?style=flat-square)
![Tavily](https://img.shields.io/badge/Tavily-search_%2B_extract-1f6feb?style=flat-square)
![Python](https://img.shields.io/badge/Python-uv-3776ab?style=flat-square)
![Map](https://img.shields.io/badge/Leaflet-OpenStreetMap-199900?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

<sub>Built in one day at the Austin Claude Community × Tavily Build Day · December 12, 2026</sub>

<br>

<img src="docs/images/dashboard.png" alt="Calle Sonar dashboard: KPI row, foot traffic heatmap of Austin, 24-hour forecast and ranked hotspots" width="100%">

</div>

---

## Why

Where a food truck parks makes or breaks its night.

> During SXSW 2022 one truck on Red River was **down 50%** while a lot near the Convention Center did well ([KVUE](https://kvue.com/article/entertainment/events/sxsw/sxsw-food-trucks-mixed-sales-results-sxsw-2022/269-61a51c4c-3ee5-4611-94a6-6f7d500902d9)).
> In the 2023 heat, one Austin truck lost **about 70%** of its customers ([Community Impact](https://communityimpact.com/austin/central-austin/business/2023/08/16/austin-area-food-trucks-struggle-in-scorching-heat)).

Owners make this call the night before, by gut, from a phone in a hot truck, and often in Spanish. Calle Sonar ("street sonar") listens to the city for them.

## What it does

<table>
<tr>
<td width="50%" valign="top">

### 💸 Proof in dollars
The best spot against **your usual spot**, at the same time, in people per hour. Then it turns that into projected sales from what *this* truck usually makes, capped by how fast the crew can serve.

Tap **How we calculated this** to see the math and the source behind every number, and change any assumption.

</td>
<td width="50%"><img src="docs/images/proof.png" alt="Revenue estimator: Rainey St vs the usual brewery lot, $900 usual vs projected sales"></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/chat.png" alt="Phone chat answering in Spanish with sources" width="300"></td>
<td width="50%" valign="top">

### 📱 Text it like a business partner
*"oye where should I park mañana? va a hacer frío?"*

It answers in English, Spanish or Spanglish, matching the owner: a top pick, a backup, what to avoid and what to prep, **each with a source link**. A line under every answer shows the time it took and the Tavily credits it used.

Built for a phone: it works full screen and can be added to the home screen.

</td>
</tr>
<tr>
<td colspan="2">

### 🗺️ Foot traffic forecast
A heatmap of expected crowds, a 24-hour curve of predicted vs. typical traffic, and ranked hotspots. Each zone gets people/hr, a peak time, a 0–10 demand score for this menu, how many trucks are already there, and *why* (event, weather, day of the week, your own history).

<img src="docs/images/forecast.png" alt="24-hour foot traffic forecast and ranked hotspot table" width="100%">

</td>
</tr>
</table>

**It also:**
- 🧠 **Learns each truck.** "Saturday at Rainey we did $1,800" gets saved. Later picks lean on what worked and warn about what didn't.
- 🚧 **Gives a heads-up** on road closures, weather and nearby competitors, with how much their menus overlap.

## How it works

```mermaid
flowchart LR
    O([Owner on phone]) -->|question| A[Claude agent<br/>Sonnet 5.5]
    A -->|scout_parking_spots| S{{4 parallel Tavily searches<br/>events · closures · weather · truck events}}
    A -->|tavily_extract| X[Only the relevant passages]
    A -->|remember_outcome| M[(Truck memory)]
    S --> C[(Shared cache<br/>TTL per data type)]
    D[Dashboard] -->|2 parallel structured-output calls| A2[Claude]
    C --> A2
    M --> A2
    A2 --> G[OpenStreetMap geocoding] --> V[Heatmap · forecast · proof]
```

| | Speed and cost (measured live) |
|---|---|
| First answer | 27.7 s / ~9 credits → **12–17 s / 6 credits** |
| Repeat question | **~10 s / 0 Tavily credits** (searches are cached and shared across owners) |
| Dashboard | ~30 s / 10 credits to build, then **instant** for 30 minutes |

How it gets there:
- **Claude:** prompt caching, `effort: low`, tools run in parallel, and structured outputs for the dashboard.
- **Tavily:** search depth set per job (`advanced` for events, `basic` for weather), `chunks_per_source` to keep snippets short, and extract with a `query` so only the relevant passages come back.

## Honest limits

- **Foot traffic is an estimate** built from live event, venue and weather data plus the truck's own history. It's not a sensor count, and the app labels every estimate.
- The demo truck (Taquería La Lupita) and its sales history are **sample data**.
- The real test: pilot trucks log actual sales, and the app tracks predictions against actuals.

## Run it

```bash
uv sync
cp .env.example .env                 # add ANTHROPIC_API_KEY and TAVILY_API_KEY
uv run python -m foodtruck.app       # http://localhost:8000  ·  /dashboard
```

On a phone on the same Wi-Fi, start it with `HOST=0.0.0.0`. The server prints the address to open.

## Roadmap

WhatsApp/SMS and voice notes · a 6 AM heat alert · a permit helper (Texas moved food truck licensing to the state on July 1, 2026: [DSHS](https://www.dshs.texas.gov/mobile-food-vendors)) · post tomorrow's location to Instagram in both languages.

## Repo map

| Path | What |
|---|---|
| [`foodtruck/`](foodtruck/) | The app: agent, Tavily tools, features, dashboard, web pages ([details](foodtruck/README.md)) |
| [`SUBMISSION.md`](SUBMISSION.md) | Write-up and a 2-minute demo script |
| [`PITCH_SCRIPT.md`](PITCH_SCRIPT.md) | Pitch, judge Q&A and video plan |
| `quickstart/`, `langchain-deepagents/` | Examples from the [Tavily Agent Starter](https://github.com/lakshyaag-tavily/tavily-hackathon-starter) this started from (MIT) |
