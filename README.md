This is Tempestarium, a weather and climate sandbox that I made for Blightmarch, my fantasy TTRPG world.
It is one HTML file. It runs in the browser. It needs no install and no account.

What it does:

- Clouds as a satellite sees them. You can zoom in until you see each heap cloud and its shadow.
- A weather radar view: rain, snow, fronts and thunderstorms. Click a place to read its weather.
- Wind that you can turn: type "SE" or "135" and the weather follows the new wind.
- 13 map layers: weather, clouds, rainfall, snow, wind, pressure, humidity, temperature,
  sea temperature, surface currents, deep water, tides and tidal range.
- Tides on every shore (spring tides, neap tides, storm surge) with co-tidal lines.
- Four seasons, day and night, and a time-of-day slider.
- Statistics for the whole map, with a "Reality check" against real climate data.
- Your own world: upload a heightmap (PNG, JPG, WebP or SVG), set the width in km and the latitude.
  The model runs one full year and gives you the statistics of all four seasons.

How it works:

A small physical model runs on a 200 x 200 grid in 30-minute steps: sun, heat, wind, water vapour,
clouds, rain and snow, soil and snow cover, ocean currents and tides. The climate of each latitude
comes from ERA5 (the record of the real weather of the Earth, years 1990 to 2019).

What it is not:

It is a sandbox for worldbuilding. It is not a weather forecast, and it is not a full climate model.
The "Limits" tab in the app lists what is simplified.
