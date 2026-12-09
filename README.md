# Century 21 Economic Map

Interactive map for the US History Real History Project: what the 1962 Seattle
World's Fair did to Seattle's economy, 1962 to the present.

Single self-contained file: `index.html`. No build step, no dependencies.
Open it directly in a browser, or serve it:

    python3 -m http.server 8000

## Structure (all inside index.html)

- `PHOTOS`      – top of the <script>. Paste image URLs or data: URIs for the
                  then/now pairs. Six stops, each with `then` and `now`.
- `AVE` / `ST`  – the Seattle street grid as real latitude/longitude.
- `LANDMARK`    – the four campus stops at their real coordinates.
- `MONORAIL`    – the monorail alignment, Seattle Center to Westlake.
- `icon()`      – the pictorial drawings of each landmark.
- `drawMap()`   – projects lat/lon to SVG (Web Mercator) and draws everything.
- `STOPS`       – all presentation content: titles, points, sources, scripts,
                  and per-stop timings. Edit text here.
- drive mode    – car physics, collision, and the stop trigger zones.

## Modes

- Present: arrow keys move through stops, spacebar runs the timer, S shows the script.
- Drive:   D or the button. Arrow keys / WASD steer. Drive into a ring to open that stop.

## Still to do

- Photos for all six stops.
- A figure for what the Pacific Science Center earns or costs today.
- Citation for the Boeing employment numbers on Stop 5.
