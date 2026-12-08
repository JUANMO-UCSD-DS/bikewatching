# Bikewatching

[Explore the live map](https://juanmo-ucsd-ds.github.io/bikewatching/)

Bikewatching is an interactive map of Bluebikes activity in Boston and Cambridge. It combines March 2024 bike-share trip records with local bike-network data to show which stations are busiest and how the balance of arrivals and departures changes by time of day.

Built for DSC 209R (Data Visualization) at UC San Diego using D3.js and Mapbox GL JS.

## Explore the map

- **Pan and zoom** to explore Bluebikes stations and nearby bike infrastructure.
- **Move the time slider** to include trips that started or ended within 60 minutes of the selected time of day. The filter uses records from across March 2024. Select **Any time** to use the full dataset.
- **Compare station markers** around 8 a.m. and 5 p.m. to see whether stations shift between having more departures and having more arrivals.

## Read the station markers

| Visual cue | Meaning |
| --- | --- |
| Larger circle | More arrivals and departures combined at that station |
| Blue circle | More departures than arrivals |
| Middle legend color | A roughly balanced mix of departures and arrivals |
| Orange circle | More arrivals than departures |
| Green lines | Bike infrastructure in Boston and Cambridge |

The map counts trip endpoints. Each included trip contributes one departure to its starting station and one arrival to its ending station. The green lines show the bike network. The trip data identifies where rides began and ended.

## Data sources

| Dataset | Source |
| --- | --- |
| Bluebikes station locations | [Station locations (JSON)](https://dsc-courses.github.io/dsc209r-2025-fa/labs/lab07/data/bluebikes-stations.json) |
| Bluebikes trip records, March 2024 | [March 2024 trip records (CSV)](https://dsc-courses.github.io/dsc209r-2025-fa/labs/lab07/data/bluebikes-traffic-2024-03.csv) |
| Boston bike network | [Boston Open Data](https://bostonopendata-boston.opendata.arcgis.com/datasets/boston::existing-bike-network-2022.geojson) |
| Cambridge bike facilities | [Cambridge bike facilities (GeoJSON)](https://raw.githubusercontent.com/cambridgegis/cambridgegis_data/main/Recreation/Bike_Facilities/RECREATION_BikeFacilities.geojson) |

## How it works

Mapbox GL JS displays the basemap and bike-network layers. D3.js groups trip records by starting and ending station ID, then draws the station circles as an SVG layer over the map. Moving the time slider recomputes station counts and updates marker sizes and colors. Panning or zooming repositions the SVG markers so they stay aligned with the basemap.

The site uses HTML, CSS, and JavaScript and is hosted on GitHub Pages. It loads the map libraries and datasets in the browser.

## Run locally

With Git and Python 3 installed, run the following in Terminal.

```bash
git clone https://github.com/JUANMO-UCSD-DS/bikewatching.git
cd bikewatching
python3 -m http.server 8000
```

Keep Terminal open. On the same computer, type `http://localhost:8000` into your browser’s address bar. An internet connection is required to load the basemap, libraries, and remote datasets.

## Repository structure

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Page layout, map container, time slider, and legend |
| [`map.js`](map.js) | Map setup, data loading, station counts, and time filtering |
| [`map.css`](map.css) | Map and station-marker styles |
| [`global.css`](global.css) | Global page styles |
