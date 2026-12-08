# Tbilisi Transit X-Ray

Point your phone at the ground and see the metro tunnels, stations and trains underneath you, with buses and gondolas around you.

**Open:** https://www.qechris.dev/tbilisi-ar/

- Camera + GPS + compass AR view
- Demo mode: no sensors, drag to look around from Rustaveli Ave
- Mini-map with lines, trains, buses and gondolas
- Nearest metro station with its next departures
- English and Georgian (ქართული), switch with the language button

## Data
All transit data comes from [Transitous](https://transitous.org/) ([sources](https://transitous.org/sources/)), a community-run open API built on MOTIS, using Tbilisi Transport Company's GTFS schedule and bus position feed.

- **Buses:** realtime-adjusted positions within ~2 km, refreshed every 30 s.
- **Metro:** TTC's published timetable (no live metro positions exist). If Transitous can't be reached, trains fall back to an estimated timetable.
- **Gondolas:** TTC's published timetable. No elevation data, so cables are drawn as arcs above street level.
- Tunnel geometry: station coordinates from Wikipedia (300 Aragveli approximate), straight lines between stations, estimated depths.

Transitous is a volunteer, best-effort service for open-source, non-commercial apps. This project follows its [usage policy](https://transitous.org/api/).

## Contact
Open an issue on this repo.

## Licence
MIT
