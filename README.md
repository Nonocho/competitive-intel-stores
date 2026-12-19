# High Street Monitor

Tracks store openings, closures and replacements on Europe's prime shopping streets, using
OpenStreetMap data. Produces an Excel file for review and a draft Word report for management.

## Folders

| Folder | What it is | Touch it? |
|---|---|---|
| `notebooks/` | The notebook that does everything | Open and run it |
| `config/streets.csv` | The streets to watch | Edit it to add or remove streets |
| `templates/` | Optional company Word template (`company_template.docx`) | Drop the template here |
| `reports/` | One folder per run (e.g. `reports/2026-12-19/`): Excel, Word, charts | Read and share |
| `data/` | Filled automatically: `raw/` (server answers) and `snapshots/` (store lists per run, kept in git as the comparison baseline) | No |
| `pyproject.toml`, `uv.lock`, `requirements.txt` | Python setup | No |

## First time on a new computer

1. Install `git` and `uv` (https://docs.astral.sh/uv/getting-started/installation/).
2. `git clone <repository url>` then `cd competitive-intel-stores`
3. `uv sync` installs Python and the libraries (without uv: `pip install -r requirements.txt`).
4. Open the notebook (see **Run**) and run it once with `USE_CACHE = True`.

On a company network, check early that two things are allowed:
- installing packages (`uv sync`): if it fails, ask IT about the proxy or package access;
- reaching the map server: if every street shows `FAILED` or "not answering", ask IT to allow
  `overpass-api.de` and `maps.mail.ru`.

Optional: install the free font IBM Plex Sans for the report (otherwise Arial is used).
Microsoft Word is needed for the automatic PDF.

## Monthly workflow

1. In the settings cell, set `USE_CACHE = False`, then **Restart Kernel and Run All Cells**
   (about 35 minutes: the free map server is slow). Set `USE_CACHE` back to `True` afterwards.
2. Check the **Street health** table: any warning to explain?
3. Open `reports/<date>/..._high_street_report.xlsx`, sheet **Changes**: click the links of the
   highlights and *replaced* events, fill `verified`.
4. Open the Word report: rewrite the key takeaways, remove false events.
5. Re-run only the **PDF** cell to refresh the PDF, then send.

To change the comparison period, edit `HISTORY_DATE` in the settings cell.

## Run

1. `uv run jupyter lab`
2. Open `notebooks/high_street_monitor.ipynb`, then **Kernel > Restart Kernel and Run All Cells**.
3. Results go to `reports/<today's date>/`.

`USE_CACHE = True` (settings cell) re-uses saved server answers, so you can re-run cells freely,
even offline.

**Weekly or monthly run:** set `USE_CACHE = False`, run all, then set it back to `True`. The notebook
compares the new store list with the last run's list.

If some streets show `FAILED`, the free server was busy: set `USE_CACHE = True` and run again later.
Streets already fetched today are read from `data/raw/`, so only the failed ones are asked again.

## Add a street

Add a row to `config/streets.csv`. Use the exact street name as written on openstreetmap.org
(several names: separate them with `;`). Leave `buffer_m` empty to let the notebook measure it.
Then check the **Street health** table in the notebook.

## Known limitations

- OpenStreetMap depends on volunteers: openings can appear days to weeks late, closures often later.
- Dates in the report are mapping dates, not real opening dates.
- "Replaced" events are the most valuable and the noisiest. Always check them manually.
- The public Overpass server is shared and sometimes down: fine for weekly runs, not for frequent or massive queries.

Data (c) OpenStreetMap contributors (ODbL). Prime rents: Cushman & Wakefield, Main Streets Across the World 2025.
