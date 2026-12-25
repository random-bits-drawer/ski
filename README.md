# Ski week planner

An interactive, single-page planner, in Greek (default) and English, for a one-week ski trip from Thessaloniki (SKG) to the big linked ski areas of Austria, Italy and France in early March 2027. It also covers Bansko and the northern Greek resorts, which you can drive to.

- **Map:** real drive routes from each arrival airport (Memmingen, Vienna, Bratislava, Bergamo, Munich) to 22 ski areas, avoiding passes that close in winter.
- **Trip totals for 2 adults:** flights, one ski bag and lift passes for 5, 6 or 7 ski days, using the actual flight times.
- **Per resort:** km of pistes, the blue/red/black split, altitude, lifts, 6-day pass price, and links (official site, piste stats, videos).
- **Close to home:** Bansko (BG), Kaimaktsalan, 3-5 Pigadia, Seli, Elatochori and Vasilitsa, with drive times and day-ticket prices.

## Use it

The page opens in Greek. Switch with the ΕΛ / EN buttons at the top, or add `?lang=en` to the URL. The choice is remembered in the browser.


Open `index.html` through any static web server, for example `python3 -m http.server`, then go to http://localhost:8000. It loads `routes.json` and `borders.json` next to it, so opening the file directly from disk won't work in most browsers. It also works on GitHub Pages.

## Make it your own

- **Do it yourself:** [guide.html](https://random-bits-drawer.github.io/ski/guide.html) is a companion guide, in Greek and English, to adapting the planner with Claude, ChatGPT, Gemini or any other AI. It covers other dates, home airports, groups and resorts, and has copy-ready prompts.
- **Ask for a plan:** open a [plan request](https://github.com/random-bits-drawer/ski/issues/new?template=plan-request.yml). Requests are public, so leave out names, emails, phone numbers and bookings. Group size and ages are enough.
- **Get ideas:** the [catalog](https://random-bits-drawer.github.io/ski/catalog.html) lists every plan made so far, with the request behind it. Plans live in [`plans/`](plans/), and [`plans/README.md`](plans/README.md) explains how a request becomes a plan.

## Data and caveats

- **Prices are snapshots, not live.** Flight fares were checked on 23 Dec 2026, and lift pass and piste data on 23–24 Dec 2026. Fares change daily, so check before booking.
- **Routes:** [OSRM](https://project-osrm.org/) on OpenStreetMap data (© OpenStreetMap contributors), for free-flowing traffic.
- **Piste stats:** [skiresort.info](https://www.skiresort.info/).
- **Lift pass prices:** operators' price lists where published, otherwise third-party sites (each resort shows which).
- **Map library:** [d3](https://d3js.org/) from a CDN.

Not affiliated with any airline or resort.
