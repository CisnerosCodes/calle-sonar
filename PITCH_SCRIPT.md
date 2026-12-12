# Calle Sonar: team pitch script + video plan

About 2½ minutes spoken. There are four speakers. With three people, Speaker 4's lines go to Speaker 1.
Lines in *italics* are what you do on screen. Bold lines are the ones to land.

---

## Part 1: Team speaking script

### Speaker 1: The problem (30 s)
> Austin has a lot of food trucks, and for every one of them, **where they park decides whether they eat that night.**
> During SXSW 2022, one truck on Red River was down 50%, while a lot a few blocks away near the Convention Center was packed. In the 2023 heat, one truck lost about 70% of its customers.
> Owners make this call the night before, on their phone, in a hot truck, mostly by gut and by scrolling Instagram. A lot of them run the business in Spanish. They don't need another dashboard. They need a partner who already knows the street.

### Speaker 2: The live demo, chat (35 s)
> This is **Calle Sonar**. "Street sonar." It listens to the city so the owner doesn't have to.
> *On the phone, tap: "oye where should I park mañana? va a hacer frío?"*
> I asked it in Spanglish, the way owners actually talk. It answers in Spanish, with tomorrow's real forecast, the events nearby, and a backup spot.
> *Point at a link.* **Every fact has a source.** This road closure comes straight from austintexas.gov, and the weather from the National Weather Service. Nothing is made up. That's Tavily pulling live web data and Claude reasoning over it.

### Speaker 3: The foot traffic map and the proof (45 s)
> The heart of it is the foot traffic forecast.
> *Open /dashboard. Point at the heatmap, then the 24-hour curve.*
> The hot spots are where people will be, and the curve shows when: today against a typical Saturday. Every zone has people per hour and the reason: an event, the weather, the day of the week.
> *Tap the Rainey St pin.*
> Now the part owners care about: **money.** *Scroll to the Revenue estimator card.*
> This truck usually makes $900 on a Saturday at its brewery lot. Rainey St will have several times the foot traffic tonight, so the projection is **[read the number on screen]**. That's calibrated to *this* truck's real sales and capped by how fast the crew can serve.
> Owners can tap "How we calculated this" and change any assumption. No black box.

### Speaker 4: It learns, it's cheap, what's next (35 s)
> And it **learns each truck.** When the owner texts "we did $1,800 at Rainey last Saturday," it saves that. That's why Rainey is the top pick now.
> We built it to run cheaply for real. Searches are shared across trucks and cached, so *(point at the line under an answer)* this answer used **zero** Tavily credits. We cut response time from 28 seconds to about 10.
> Next: WhatsApp and voice notes, because owners won't install another app. A 6 AM heat alert. And help with the new statewide food truck permit, which changed in July.

### Speaker 1: Close (10 s)
> **Calle Sonar tells a food truck where the crowds will be, when, and what it's worth, in the language they speak.** Thank you.

---

## Likely judge questions (who answers)
- **"Is the foot traffic real data?"** (Speaker 3) "It's an estimate built from live event, venue and weather data plus the truck's own sales history. We label it that way in the app. The real proof is a pilot: trucks log actual sales and we track predicted vs. actual."
- **"Why not just Google Maps busy times?"** (Speaker 2) "That shows the past at places that already exist. We forecast pop-up events, closures and weather for tomorrow night, tied to this truck's menu and sales."
- **"How does it make money?"** (Speaker 4) "A monthly subscription per truck. One better night pays for a year."
- **"Is the data real?"** (Speaker 1) "The events, closures, weather and competitors are live from the web, with sources. The truck and its sales history are a demo truck."

---

## Part 2: Video plan (aim for 2 minutes)

### What we need before recording
- [ ] The server is running: `uv run python -m foodtruck.app` (for the phone: start it with `HOST=0.0.0.0`)
- [ ] Caches warmed: open `/dashboard` once and ask the chat one question, then wait for both to finish
- [ ] A screen recorder: Windows **Win+Alt+R** (Xbox Game Bar) or OBS. Record the phone with its built-in screen recorder.
- [ ] The browser at 100% zoom, notifications off, no other tabs showing
- [ ] Voiceover: read the script above, either recorded over the screen recording or live while recording
- [ ] Optional: 5 seconds of real footage of a food truck or an Austin street for the opening

### Shot list
| # | Time | On screen | Voice (from script) |
|---|---|---|---|
| 1 | 0:00–0:20 | Title card "Calle Sonar", then a food truck or street shot | Speaker 1, the problem |
| 2 | 0:20–0:50 | Phone: tap the Spanglish question, the answer appears, zoom on a source link | Speaker 2 |
| 3 | 0:50–1:15 | Dashboard: the top row, the heatmap, the 24-hour curve, then tap the Rainey St pin and the popup opens | Speaker 3, first half |
| 4 | 1:15–1:40 | Revenue estimator card, open "How we calculated this · adjust", change usual sales and watch the projection update | Speaker 3, money |
| 5 | 1:40–1:55 | Chat: type "we did $1,800 at Rainey last Saturday", the answer comes back, then open "What I've learned about your truck" on the dashboard | Speaker 4 |
| 6 | 1:55–2:05 | The "0 Tavily credits" line under an answer, then a roadmap card | Speaker 4 |
| 7 | 2:05–2:15 | Title card plus the one-line close | Speaker 1 |

### Recording tips
- **Record shots separately and trim the waits.** Answers take about 10 seconds; cut the "Checking live Austin data…" wait down to 1 second.
- Make one take per shot. If a live answer comes out different, keep it: it's real data, and that's the point.
- Export at 1080p. Keep it under 3 minutes unless the submission says otherwise.
