# NBA Stats Sorting Visualizer

An interactive site that animates Selection Sort, Insertion Sort and Merge Sort on real 2020 NBA player stats, so you can watch each algorithm work while learning who led the league.

**Live site:** https://msanch023.github.io/bball_stat_sorting/

## At a glance

- **Goal:** Teach how common sorting algorithms work by running them step by step on data people care about.
- **Data:** [NBA/ABA/BAA stats on Kaggle](https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats), filtered to the 2020 season.
- **Features:** Pick a sorting method (Selection, Insertion or Merge) and a stat (points, assists or rebounds), then start, pause or reset an animated bar chart.
- **Tools:** Python (pandas) for data prep, D3.js, HTML, CSS, JavaScript.

## Files

| Path | What it is |
|---|---|
| `docs/` | The website (served by GitHub Pages) |
| `scripts/datacleaning.py` | Builds the 2020 top 10 table from the raw data |
| `data/raw/` | Raw CSVs from the Kaggle dataset |
| `data/cleaned/` | Cleaned output |

## Run it locally

```bash
pip install -r requirements.txt
python scripts/datacleaning.py   # run from the repo root
cd docs && python -m http.server 8000   # then open http://localhost:8000
```
