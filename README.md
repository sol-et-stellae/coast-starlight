# Coast Starlight

A pixel-art, sprite-stacked map of Amtrak's Coast Starlight from Los Angeles to the Bay Area. Each stop is marked, and the beach and farm stretches are drawn on the map.

- **Seat view:** the map tilts down into a coach seat. Drag to look around, and double-tap to face the right-hand window. The scenery outside comes from the map data: real coastline, hills, farmland and towns, plus a few landmarks. The sky follows the time of day.
- **Live:** `live.json` holds the latest location ping, and the map checks it every minute. Between pings it estimates the train's position from the published northbound timetable, starting from the last ping and keeping however late the train was then.
