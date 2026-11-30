# Dhaka Utilities Map

Interactive map of Dhaka with 13 colour-coded utility layers (hospitals, clinics, schools, universities, parks, police, fire stations, banks, mosques, fuel, pharmacies, bus stops and markets), pulled live from OpenStreetMap and drawn with Leaflet, inside a "city ops center" style dashboard.

**Live demo: https://abedinm.github.io/dhaka-utilities-map/**

![Dhaka Utilities Map: dark basemap with colour-coded utility markers, field units and the sidebar](docs/screenshot.jpg)

## Features

- **13 utility layers** from the OpenStreetMap [Overpass API](https://overpass-api.de/), each with its own colour. Show or hide any layer, or all at once, and see how many places each one has.
- **Search** by place name, type, operator or street. Places that don't match fade out.
- **Popups** with the name, operator and street of each place.
- **Offline fallback:** if Overpass is slow or down (30 s timeout), 55 well-known Dhaka places load instead and a notice says so.
- **Three basemap styles**: Dark, Light and Street, all on keyless OpenStreetMap tiles.
- **Landmarks:** Parliament, Lalbagh Fort, Ahsan Manzil, Shaheed Minar and the National Museum.
- **Field-unit demo:** 12 *fictional* units with Voronoi territory zones (d3-delaunay), a radar sweep, a movement simulation with trails and a zone-opacity slider. They are sample data, not real people or live tracking.
- **Works on phones:** the sidebar slides over the map and closes with ✕ or a tap on the map.
- **Keyboard and screen-reader friendly controls:** labelled buttons, toggle states and visible focus.

## How it works

Everything lives in a single `index.html`. There is no build step and no API key.

| Piece | Used for |
|---|---|
| [Leaflet 1.9.4](https://leafletjs.com/) | Map, markers, popups |
| [OpenStreetMap tiles](https://www.openstreetmap.org/) | Basemap. Dark and Light are CSS filters over the same tiles |
| [Overpass API](https://overpass-api.de/) | Utility locations in the bounding box `23.65,90.29 → 23.93,90.54` |
| [d3-delaunay 6](https://github.com/d3/d3-delaunay) | Voronoi zones for the field-unit demo |

## Run locally

Serve the folder with any static server, then open the printed address:

```bash
python -m http.server 8000
# http://localhost:8000
```

Opening `index.html` straight from disk mostly works too, but some browsers block the map tiles or the Overpass request on `file://`.

## Data and attribution

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database Licence. Place names and addresses come straight from OSM, so they are only as complete as the community data.

## License

All rights reserved. See [LICENSE](LICENSE). The code is public to view and evaluate, not to reuse.
