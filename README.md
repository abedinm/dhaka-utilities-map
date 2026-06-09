# Dhaka Utilities Map

Interactive map of Dhaka with 13 color-coded utility layers - hospitals, schools, parks, police stations, mosques, and more - built on OpenStreetMap data and rendered with Leaflet. The UI is themed as a tactical "Dhaka City Ops Center" (the in-app title), with a boot sequence, radar sweep, Voronoi coverage zones, and simulated field units layered over the live map.

**Live demo:** https://abedinm.github.io/dhaka-utilities-map/

## Features

- 13 toggleable utility layers, each color-coded for quick scanning
- Interactive pan/zoom map powered by Leaflet
- OpenStreetMap base tiles
- Click any marker for details about that location
- Single file, no build step - runs anywhere

## Tech stack

HTML, CSS, JavaScript, Leaflet, OpenStreetMap.

## Run locally

It is a single static page. Either open `index.html` directly in your browser, or serve the folder (recommended, so map tiles load correctly):

    python -m http.server 8000
    # then open http://localhost:8000

## License

See the repository for license details.
