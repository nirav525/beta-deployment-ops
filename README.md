# Beta Deployment Ops

A small, working model of how a 50-home home-robot beta could be run end to end. It's one static page with no backend, and every number in it is an assumption you can change.

**Live demo:** open `index.html`, or the GitHub Pages link for this repo.

## What it does

1. **Home readiness.** A pre-install survey (doorways, Wi-Fi, outlets, thresholds, clutter, pets, kids) sorts each home into *Go*, *Go with prep*, or *Defer*.
   - Each home gets a prep list and a list of what to put in the van.
   - The rules are sliders, so you can watch the cohort change when the minimum doorway or Wi-Fi bar moves.
2. **Install waves.** Ready homes are planned and routed from a base:
   - homes are swept by direction and cut into tech-days;
   - each day is routed with nearest-neighbor plus 2-opt;
   - the plan is shown on a map and an install calendar, and respects time on site, drive time and the end of the workday;
   - each wave is followed by a review day.
3. **Service desk.** A 30–120 day simulation of a small field team supporting robots in homes:
   - tickets fall into four tiers (P0–P3), each with a response target;
   - remote fixes are tried first;
   - techs split their time between installs and service;
   - parts missing from the van add days, and some visits need a second trip.
   - It reports uptime, on-time rate by tier, the backlog, and a two-week van kit per tech, plus a plain-language read of where the plan breaks.
4. **Eval coverage.** Compares the mix of conditions in beta homes (floors, kitchen layouts, pets, kids, clutter, hand-wash homes) with an assumed eval-scene mix, then ranks which eval scenes to build next.
5. **First 30 days.** How I'd sequence the work.

## Assumptions (all synthetic)

- **Homes:** randomly generated around Bay Area cities, with a fixed seed so the results are repeatable.
- **Base:** Redwood City.
- **Drive time:** straight-line distance × 1.35 road factor at 38 km/h.
- **Ticket rates and tier mix:** set per failure mode at the top of the service section of `index.html`.
- **Van and first visit:** the needed part is in the van 80% of the time, and a visit fixes the issue first time 85% of the time.
- **Eval-scene mix:** two presets, "lab-style" and "partly real".

None of this is anyone's internal data. It's the shape of the system I'd want on day one, ready to be filled with real numbers.

## Stack

Plain HTML/CSS/JS, [Leaflet](https://leafletjs.com) + OpenStreetMap tiles, and [Chart.js](https://www.chartjs.org). Built with Claude Code.

## Author

Nirav Sampat. The routing and service model follow the approach I use today running a field team that services robotic food machines: tiered SLAs, remote-first triage, and daily routes planned in minutes. Not affiliated with or endorsed by any company named.
