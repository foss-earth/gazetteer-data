# foss-earth/gazetteer-data

Static runway catalogue for the flight app. GitHub Pages serves the `gh-pages` branch at <https://foss-earth.github.io/gazetteer-data/>.

`main` is this note. The tiles are not on `main`.

The format and packer live in [foss-earth/gazetteer](https://github.com/foss-earth/gazetteer).

## v1

- `v1/manifest.json`
- `v1/airports.idx`
- `v1/tiles/{z}/{x}/{y}.bin`

OurAirports supplies the airports. FAA NASR replaces a US threshold when the FAA id matches. A code lookup is the index, then one tile.
