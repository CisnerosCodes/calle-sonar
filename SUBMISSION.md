# Calle Sonar: foot traffic forecasts for Austin food trucks

**Track:** Main Street (helping local businesses compete), with City Hall Decoded (road closures, permits) and Ready for Anything (heat, cold fronts) built in.
**Built with:** Claude (Sonnet 5.5) + Tavily (search + extract).
**Repo:** https://github.com/CisnerosCodes/calle-sonar

## One-liner
Calle Sonar tells a food truck owner where the crowds will be, when, and why, and how much more they'd sell if they parked there. Every claim comes with a source, and it gets smarter about each truck over time.

## The problem
Where a truck parks makes or breaks its night.
- During SXSW 2022, one truck on Red River was down 50% while a lot near the Convention Center did well ([KVUE](https://kvue.com/article/entertainment/events/sxsw/sxsw-food-trucks-mixed-sales-results-sxsw-2022/269-61a51c4c-3ee5-4611-94a6-6f7d500902d9)).
- In the 2023 heat, one Austin truck lost about 70% of its customers ([Community Impact](https://communityimpact.com/austin/central-austin/business/2023/08/16/austin-area-food-trucks-struggle-in-scorching-heat)).

Owners decide by gut and Instagram scrolling, the night before, from a phone in a hot truck. Many are Spanish-speaking, and 54% of Hispanic US adults use WhatsApp vs 20% of White adults ([Pew](https://www.pewresearch.org/internet/2024/01/31/americans-social-media-use/)). Owners won't open a laptop dashboard or install another app.

## What it does
1. **Text it like a business partner.** Ask "oye where should I park mañana?" and it answers in English, Spanish or Spanglish: a top pick, a backup, the risks and a prep tip, each with a source link.
2. **Foot traffic forecast.** A heatmap of expected crowds on a real Austin map, a 24-hour curve of predicted vs. typical foot traffic, and a ranked hotspot table.
   - Each zone gets people per hour, a peak time, a 0–10 demand score for this truck's menu, how many trucks are already there, and why it'll be busy (event, weather, day of the week, the truck's own history).
   - Pick the day from the Forecast menu, or search for a zone or event.
3. **Proof in dollars.** The best spot vs. the truck's usual spot at the same time, calibrated to what this truck usually sells: In one live build: "You usually make $900 at the Burnet Rd brewery lot (60–150 people/hr). Rainey St will have 600–1,200 people/hr from 7 to 11 PM: projected $2,160, +$1,260, capped by how fast your crew can serve." Under "How we calculated this · adjust" the owner sees the math and the source behind each number, and can change their usual sales, average order, orders per hour and hours open.
4. **Learns each truck.** "Saturday at Rainey we did $1,800" is saved automatically. Future picks lean on what worked and warn about what didn't.
5. **Live heads-up.** Road closures from austintexas.gov, weather from the National Weather Service, and nearby competitors with how much their menus overlap.

## How we use Claude + Tavily
- **Tavily search**, run in parallel: events, road closures, weather, food truck events and competitors.
  - Depth per job: `advanced` for events, `basic` for weather and closures.
  - `chunks_per_source` keeps snippets short.
- **Tavily extract** with `query` + `chunks_per_source` pulls only the passages that matter from a page.
- **Saved searches with a time limit per data type** (weather 1 hour, events 6 hours), shared across owners.
- **Claude** runs an agent loop with tools (scout, search, extract, remember). The dashboard comes from two structured-output calls that run at the same time: one builds the map, the comparison and the alerts, the other builds the hourly forecast, insights and competitors.
  - Prompt caching and `effort: low`.
  - Pins are placed by a real OpenStreetMap address lookup, not by model guesses.
- **Measured live:** the first answer dropped from 27.7 s and about 9 credits to 12–17 s and 6 credits. A repeat question takes about 10 s and **0 Tavily credits**. A fresh dashboard build takes about 30 s and 10 credits; after that it loads instantly from the cache for 30 minutes, or until the owner logs a day.

## Honest limits
- Foot traffic is an estimate built from live event, venue and weather data plus the truck's history. It is not a sensor count, and the app labels it that way.
- The demo truck (Taquería La Lupita) and its sales history are sample data.
- How to prove it for real: pilot trucks log their actual sales in the app, which tracks predictions against actuals over time.

## Roadmap
WhatsApp/SMS + voice notes · a 6 AM heat alert pushed to the owner · a permits helper (Texas moved food truck licensing to the state on July 1, 2026: [DSHS](https://www.dshs.texas.gov/mobile-food-vendors)) · post tomorrow's location to Instagram in both languages.

## Run it
```bash
uv sync
cp .env.example .env    # ANTHROPIC_API_KEY, TAVILY_API_KEY
uv run python -m foodtruck.app     # http://localhost:8000  ·  /dashboard
```
Phone on the same Wi-Fi: set `HOST=0.0.0.0` before starting. The server prints the address to open.

---

## 2-minute demo script
1. **(15 s) Problem.** "Where a truck parks makes or breaks its night: one truck lost 50% during SXSW just by being on the wrong street."
2. **(30 s) Chat, on a phone.** Tap the Spanglish question and point out it answers in Spanish with the real forecast, a road closure from austintexas.gov, and sources.
3. **(45 s) Dashboard.**
   - The top row and the heatmap: tap the Rainey St pin to show people/hr, peak time and projected sales.
   - The 24-hour curve: predicted vs. a typical Saturday.
   - Then the Revenue estimator card: "$900 usual vs projected at Rainey St." Open "How we calculated this · adjust" and change the usual sales.
4. **(15 s) Learning.** Open "What I've learned about your truck": "It saved that Rainey did $1,800 last Saturday. That's why it's the top pick."
5. **(15 s) Cost.** "Every answer shows its cost: this one used 0 Tavily credits because the searches are shared."

**Before going on stage:** open `/dashboard` and ask one question in chat about 2 minutes before. That warms the caches so answers come back instantly.
