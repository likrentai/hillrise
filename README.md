# High-rises on steep ground: Hong Kong and Penang

Hong Kong built towers on its hillsides decades ago, then put every man-made slope on a public register. Penang is building hillside towers now, without one. This project draws three neighbourhoods of 1.5 km² in 3D at true height and measures them the same way: Hong Kong's Mid-Levels (香港半山區), and Paya Terubong and Tanjung Bungah on Penang island, Malaysia.

- **3D page:** https://likrentai.github.io/hillrise/
- **Case study:** https://likrentai.github.io/hillrise/case-study.html ([PDF](https://likrentai.github.io/hillrise/case-study.pdf))

## Findings

- Between a quarter and just over two fifths of the high-rises (20+ storeys) have ground of 25° or more within 30 m: Paya Terubong 42% (5 of 12), Hong Kong Mid-Levels 32% (72 of 222), Tanjung Bungah 27% (3 of 11). Paya Terubong's towers sit on the steepest ground (median 22.5°, against 20.4° in Hong Kong).
- At least 212 of Hong Kong's 222 high-rises (95%) have a registered man-made slope within 30 m. The box holds at least 722 registered slopes, 397 of them in Category 1, the highest consequence-to-life category.
- On Hong Kong's 5 m ground model, 98% of the high-rises have ground of 25° or more within 30 m: the retaining walls and cut faces beside the towers.
- The free global ground model FABDEM leaves Hong Kong's dense tower cluster in as raised ground under 72% of its high-rises, so the ground model changes the answer.

No building is labelled as at risk: steep ground next to a tower says nothing about how well its slopes were engineered.

## Method in short

- **High-rise:** 20 or more storeys (Hong Kong: Lands Department storeys, or 60 m of height where storeys are missing; Penang: storeys checked by hand, in `data/raw/manual/penang_storeys.csv`, each with its source). Blocks that cannot be settled near the 20-storey line are not counted.
- **Steepness reading:** the steepest 30 m slope cell within 30 m of a building footprint, on the FABDEM 30 m grid. Hong Kong uses the Lands Department 5 m terrain model averaged to that grid; Penang uses FABDEM, not checked against a local survey. The measure was chosen on clean Hong Kong ground (Cohen's kappa against the 5 m model) before any Penang result was looked at.
- **3D page:** deck.gl 9.4.2. The terrain is a mesh built in the browser from a Terrarium-encoded heightmap, with the steepness classes as its texture; buildings are extruded footprints.

## Notebooks

Run in order; each one says what it reads and writes at the top.

| Notebook | What it does |
|---|---|
| `00download.ipynb` | Hong Kong buildings and registered slopes (CSDI), Penang OpenStreetMap buildings (Overpass) |
| `01buildings.ipynb` | Study boxes, high-rise rule, Penang storey list; writes `data/clean/buildings.geojson`, `hk_slopes.geojson` |
| `02terrain.ipynb` | FABDEM tiles and the Hong Kong 5 m terrain model; slope grids |
| `03steepness.ipynb` | FABDEM against the 5 m model, choice of measure, steepness per building |
| `04webdata.ipynb` | Heightmaps, slope textures, buildings and slopes for the page (`docs/data`) |
| `05labels.ipynb` | Street names and landmarks from OpenStreetMap |
| `06casestudy.ipynb` | Every number in the case study (`data/clean/casestudy_numbers.json`) and its four charts |

The notebooks write the page files to a folder called `web/`; in this repository that folder is `docs/`, so GitHub Pages can serve it. Raw downloads are not in the repository; `00download` and `02terrain` fetch them again. To run: `python -m venv .venv`, then `pip install -r requirements.txt`. To view the page locally: `cd docs`, then `python -m http.server 8000`, and open http://localhost:8000.

## Data and licences

- Hong Kong buildings and 5 m terrain model: Lands Department, HKSAR Government, via CSDI and DATA.GOV.HK (DATA.GOV.HK terms of use).
- Hong Kong registered man-made slopes: Civil Engineering and Development Department, HKSAR Government, via CSDI.
- Penang buildings, street names and landmarks: © OpenStreetMap contributors (ODbL).
- Penang terrain: FABDEM V1-2 (Hawker et al. 2022, University of Bristol), CC BY-NC-SA 4.0, built on Copernicus DEM GLO-30 (DLR, Airbus, ESA). The Penang heightmaps and slope textures in `docs/data` carry the same CC BY-NC-SA 4.0 licence.
- Locator inset map: Esri Light Gray Canvas (Esri, HERE, Garmin, © OpenStreetMap contributors, and the GIS user community).
- Fonts: Bricolage Grotesque and Newsreader (SIL Open Font License).

The code is under the MIT licence (see `LICENSE`); the data keeps its own licences above.
