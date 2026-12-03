# Astana Pathfinder

Class website for the SA — Summative Assessment (Unit 18, Dijkstra / A*). Students upload `route.py`; it runs in the browser (Pyodide) and the route is drawn on the OpenStreetMap map of Astana's Left Bank.

## Publish on GitHub Pages (5 minutes)

1. Sign in to GitHub → **New repository** → name `astana-pathfinder` → **Public** → **Create repository**.
2. On the new repository page click **uploading an existing file**.
3. Drag in **everything inside this folder** (`index.html`, `README.md`, `.nojekyll`, the `data` and `files` folders) → **Commit changes**.
   - Tip: if the `.nojekyll` file is hidden on your computer, it is fine to skip it.
4. **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → **Save**.
5. Wait 1–2 minutes. The site will be at `https://<your-github-login>.github.io/astana-pathfinder/`.

## Test before the lesson

Open the site → variant **A** → upload the teacher solution (`SA_route_solution_TEACHER.py`, NOT in this repository) → **Run 6 tests** (block “Check for SA”) → you should see **6/6**.

To try it on your own computer without GitHub: open a terminal in this folder and run `python -m http.server 8000`, then open `http://localhost:8000`. (Double-clicking `index.html` does not work: the browser blocks reading the data files.)

## Change the data

- `data/nodes.csv` — `id, name, lat, lon, x_km, y_km` (lat/lon place the node on the map).
- `data/edges_A.csv`, `_B`, `_C` — `from, to, minutes, street`.
- `data/config.json` — variants, tests (start → goal, public or hidden), landmark names, time limit.

Correct answers are calculated by the site itself from the CSV files, so after you edit the data the checking still works. If you change the data, also update the student pack (`files/…zip`) and `PUBLIC` in `checker.py`.

## Notes

- Do **not** put the teacher solution in this repository: a public repository can be read by anyone.
- Map tiles © OpenStreetMap contributors (free, light classroom use; please keep the attribution).
- Python runs from cdn.jsdelivr.net (Pyodide 0.26.4), the map library from unpkg.com (Leaflet 1.9.4).
