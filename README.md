# Bikewatching

[Explore the live map](https://juanmo-ucsd-ds.github.io/bikewatching/)

Bikewatching is an interactive map of Bluebikes activity in Boston and Cambridge. It combines March 2024 trip records with local bike-network data so you can explore which stations are busiest and how the balance of arrivals and departures changes throughout the day.


## Explore the map

1. **Pan and zoom** to explore Bluebikes stations alongside the Boston and Cambridge bike networks.
2. **Move the time slider** to count departures and arrivals that happened within one hour of the selected time of day, across the March 2024 records. Choose **Any time** to see activity across the full dataset.
3. **Hover over a station** to see its departure count, arrival count, and total activity for the selected time window.

Try comparing a station around **8 a.m.** and **5 p.m.** to see whether it shifts from mostly departures to mostly arrivals.

## How to read the map

| Visual cue | Meaning |
| --- | --- |
| Larger circle | More departures and arrivals combined at that station |
| Blue circle | More departures than arrivals |
| Orange circle | More arrivals than departures |
| Color near the middle of the legend | A more even balance of departures and arrivals |

Circle size shows **how much activity** a station has. Color shows **which direction the activity favors**. A large circle near the middle of the legend represents a busy station with roughly balanced arrivals and departures.

## Data and implementation

The app counts trip starts at departure stations and trip ends at arrival stations. When the time filter changes, it updates the station counts, marker sizes, and colors. Mapbox GL JS renders the basemap and bike-network layers, and D3.js renders the station markers and updates them as you explore.

| Data | Source |
| --- | --- |
| Bluebikes station locations and March 2024 trip records | [DSC 209R Lab 7 data](https://dsc-courses.github.io/dsc209r-2025-fa/labs/lab07/data/) |
| Boston bike network | [Boston Open Data](https://bostonopendata-boston.opendata.arcgis.com/datasets/boston::existing-bike-network-2022.geojson) |
| Cambridge bike facilities | [Cambridge GIS](https://github.com/cambridgegis/cambridgegis_data) |
| Basemap | [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/) |

The map summarizes historical station activity for one month. A trip contributes a departure at its origin and an arrival at its destination. The bike-network lines show infrastructure, while the station circles summarize trip endpoints.

## Run locally

With Git and Python 3 installed, open Terminal and run:

```bash
git clone https://github.com/JUANMO-UCSD-DS/bikewatching.git
cd bikewatching
python3 -m http.server 8000
```

Keep Terminal open. On the same computer, type `http://localhost:8000` into your browser’s address bar.

The app runs as a static site. It needs an internet connection to load the map, browser libraries, and remote datasets. The basemap also depends on the Mapbox access token configured in `map.js`.

## Repository structure

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Page layout, time slider, and legend |
| [`map.js`](map.js) | Map setup, data loading, station counts, and interactions |
| [`map.css`](map.css) | Map and station-marker styles |
| [`global.css`](global.css) | Page styles |
| `Existing_Bike_Network_2022 (1).geojson` | Local copy of Boston’s 2022 bike network data |
