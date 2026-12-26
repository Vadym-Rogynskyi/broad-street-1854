# Broad Street, 1854

Something is killing people in one corner of London. Walk the map, question the exceptions, and take the handle off the pump.

**Live site:** https://vadym-rogynskyi.github.io/broad-street-1854/

![Screenshot of Broad Street, 1854](cover.jpg)

## What it does

- Schematic map that fills with cases day by day
- Nearest-pump boundaries you can redraw by dragging a pump
- Three exceptions to investigate, all from the record
- Daily curve that tells an awkward truth
- Clear notes on what is data and what is drawn

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
