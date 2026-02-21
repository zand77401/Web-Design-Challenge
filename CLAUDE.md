# CLAUDE.md — Web Design Challenge

This file provides guidance for AI assistants working in this repository.

---

## Project Overview

This is a **static weather analysis dashboard** built as an educational web design project. It presents visualizations and data from an OpenWeatherMap API analysis comparing weather variables (temperature, humidity, cloudiness, wind speed) against geographic latitude across 547 cities worldwide.

The project is complete and finalized (originally developed October 2020). Changes are typically limited to content updates, layout fixes, or bug corrections — not new feature development.

---

## Repository Structure

```
Web-Design-Challenge/
├── CLAUDE.md                          # This file
├── data.ipynb                         # Jupyter notebook: CSV → HTML data table
├── data.py                            # Minimal Python wrapper (imports pandas, reads CSV)
├── .vscode/
│   └── launch.json                    # Chrome debugger on localhost:8080
└── WebVisualizations/                 # All web-facing files
    ├── index.html                     # Landing page (main entry point)
    ├── cloudiness_page.html           # Cloudiness vs. Latitude visualization
    ├── humid_page.html                # Humidity vs. Latitude visualization
    ├── maxtemp_page.html              # Max Temperature vs. Latitude visualization
    ├── windspeed_page.html            # Wind Speed vs. Latitude visualization
    ├── comparison_page.html           # 2×2 grid comparing all 4 visualizations
    ├── data.html                      # Full data table (auto-generated, 547 rows)
    ├── Assets/
    │   ├── CSS/
    │   │   └── landing_styles.css     # All custom styles (shared across every page)
    │   └── Images/
    │       ├── cloudiness.png         # Pre-generated Matplotlib chart
    │       ├── humidity.png
    │       ├── max_temp.png
    │       └── wind_speed.png
    └── Resources/
        └── cities.csv                 # Source data: 548 rows (header + 547 cities)
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Bootstrap 4.3.1 (CDN) + custom CSS (`landing_styles.css`) |
| Data processing | Python 3, pandas, Jupyter Notebook |
| Visualization images | Matplotlib (pre-generated PNGs, not regenerated at runtime) |
| Build system | None — this is a static site |
| Package manager | None (no package.json, no requirements.txt) |
| Test framework | None |
| Linter / formatter | None |

Bootstrap is loaded from the StackPath CDN:
```
https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css
```

---

## Running the Site Locally

The site is entirely static. Any HTTP server works:

```bash
# Python 3 (simplest option)
cd WebVisualizations
python3 -m http.server 8080

# Then open: http://localhost:8080/index.html
```

The `.vscode/launch.json` is pre-configured to launch Chrome pointed at `http://localhost:8080`.

There is no build step, compilation, or dependency installation required.

---

## Data Pipeline

The data table (`data.html`) is **auto-generated** from the CSV using the Jupyter notebook:

1. Source data: `WebVisualizations/Resources/cities.csv`
   - Columns: `City_ID`, `City`, `Cloudiness`, `Country`, `Date`, `Humidity`, `Lat`, `Lng`, `Max Temp`, `Wind Speed`
   - 547 city rows + 1 header row

2. Notebook (`data.ipynb`) runs:
   ```python
   import pandas as pd
   df = pd.read_csv("WebVisualizations/Resources/cities.csv")
   df.to_html("WebVisualizations/data.html")
   ```

3. Output: `WebVisualizations/data.html` (~7,100 lines)

**Do not manually edit `data.html`** — it is generated output. If the data table needs updating, update `cities.csv` and re-run the notebook.

---

## Page Structure and Conventions

### Navigation (shared across all pages)

Every HTML page includes an identical top-right dropdown menu:

```html
<div class="dropdown" style="float: right;">
  <button class="dropbtn">Menu</button>
  <div class="dropdown-content">
    <a href="index.html">Landing Page</a>
    <a href="cloudiness_page.html">Cloudiness Visual</a>
    <a href="humid_page.html">Humidity Visual</a>
    <a href="maxtemp_page.html">Max Temperature Visual</a>
    <a href="windspeed_page.html">Windspeed Visual </a>
    <a href="comparison_page.html">Comparison Page Visual</a>
    <a href="data.html">Data Table</a>
  </div>
</div>
```

When adding or renaming pages, update **all 7 HTML files** to keep navigation in sync.

### Visualization page template

The four visualization pages (`cloudiness_page.html`, `humid_page.html`, `maxtemp_page.html`, `windspeed_page.html`) follow the same structure:

1. `<head>`: Bootstrap CDN + `landing_styles.css`
2. Dropdown navigation (top right)
3. `<h1>` with the variable name (styled by CSS to dark cyan background, white text)
4. `<hr>` separator
5. Bootstrap `.container` > `.row` with the chart image
6. Bootstrap `.container` > `.row` with a `<p>` description

### Landing page (`index.html`)

Two-column Bootstrap grid (`col-6` / `col-6`):
- Left column: project description text + one chart image
- Right column: four clickable thumbnail images linking to individual visualization pages

### Comparison page (`comparison_page.html`)

A 2×2 grid of all four visualization images, each wrapped in an anchor tag linking to its respective page.

---

## CSS Design System

All styles live in `WebVisualizations/Assets/CSS/landing_styles.css`.

| Element | Style |
|---|---|
| `body` | Background `#f1f1f1` (light gray) |
| `h1` | Background `darkcyan`, white text, centered |
| `.dropbtn` | Background `#4CAF50` (green), white text |
| `.dropbtn` on hover | Background `#3e8e41` (dark green) |
| `.dropdown-content` | Hidden by default; shown on `.dropdown:hover`; right-aligned |
| `.box` | White background, 800px height, 20px padding |

The dropdown is CSS-only (no JavaScript) — it opens on `:hover`.

**Known CSS issue:** The file contains a stray closing `}` on line 62 (after the first `.dropdown:hover .dropdown-content` block). This is a syntax error but browsers are forgiving and render the page correctly. Do not remove it without testing.

---

## Key Conventions

- **All paths are relative** — all `href` and `src` attributes use relative paths from `WebVisualizations/` (e.g., `Assets/Images/cloudiness.png`, not absolute paths).
- **Bootstrap grid** uses `col-6`, `col-mod-12` (note: `col-mod-12` is not a valid Bootstrap 4 class; it has no effect — images display as block elements naturally).
- **Images are pre-generated** PNGs in `Assets/Images/`. To update a chart, regenerate the PNG externally (e.g., via the original Python/Matplotlib analysis script) and replace the file.
- **No JavaScript** is used anywhere in the project.
- **All pages share one CSS file** — changes to `landing_styles.css` affect every page.
- **`data.html` is generated output** — do not hand-edit it.

---

## Git Workflow

- Default branch: `master`
- Development branch convention for Claude: `claude/<session-id>`

Commit style used in this repository: short imperative sentences (e.g., `"Finalize"`, `"Finished web design challenge"`).

```bash
# Stage specific files (avoid git add -A to prevent accidental inclusion of generated files)
git add WebVisualizations/index.html WebVisualizations/cloudiness_page.html
git commit -m "Fix navigation links on visualization pages"
git push -u origin <branch-name>
```

---

## What to Avoid

- Do not add JavaScript unless explicitly requested — the project is intentionally CSS-only for interactivity.
- Do not introduce a build system, bundler, or package manager unless the scope changes significantly.
- Do not edit `data.html` by hand — regenerate it via the notebook.
- Do not change Bootstrap CDN versions without testing all pages, as the integrity hash is version-specific.
- Do not add a `.gitignore` that would exclude `data.html` — it is intentionally tracked.
