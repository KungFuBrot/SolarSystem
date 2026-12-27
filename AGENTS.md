# Working on SolarSystem

Interactive website for children: plain HTML, CSS and JavaScript, no build step, no libraries. Open `index.html` or serve the folder.

## Read first

- [docs/SPEC.md](docs/SPEC.md): what it is for, and what has to stay true

| File | Content |
| --- | --- |
| `index.html`, `style.css` | Page structure and appearance |
| `js/data.js` | Texts and figures for all celestial bodies. Change facts here |
| `js/earth.js` | Continent outlines and places on Earth |
| `js/space.js` | Neighbouring stars and Milky Way |
| `js/app.js` | Drawing, 3D view, zoom, rocket, reading aloud, controls. Long, so search in it instead of reading all of it |

## Rules

- `main` is the live site: every push publishes it. Push only after the owner has said yes.
- There are no tests. Look at the page after every change, with mouse and with fingers (phone size), and check the console.
- Facts and orbital data need a reliable source such as NASA or JPL.
- Texts are German, short and understandable for children.
- Docs are English and short. No private data in tracked files, commit with a GitHub noreply address.
- When behaviour changes, update `docs/SPEC.md` in the same change.
