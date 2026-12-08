# Tbilisi Transit X-Ray

Point your phone at the ground and see the metro tunnels, stations and trains underneath you, with live buses on the streets around you.

**Open:** https://www.qechris.dev/tbilisi-ar/

- Camera + GPS + compass AR view
- Demo mode: no sensors, drag to look around from Rustaveli Ave
- Mini-map with lines, trains and buses
- Nearest station and "next train under you"

## Data
- **Buses:** live positions from TTC's public API (`transit.ttc.com.ge/pis-gateway/api/v2`), for routes serving stops within 500 m. Polled every 10 s.
- **Metro:** trains run on an estimated timetable. If TTC returns arrival times for nearby metro stations, the timetable is shifted to match them ("Metro: live-adjusted").
- Station coordinates from Wikipedia. 300 Aragveli is approximate. Tunnels are straight lines between stations. Depths are estimates.
- If the browser can't reach the TTC API (CORS), the Buses chip shows "feed blocked" and everything else keeps working.
