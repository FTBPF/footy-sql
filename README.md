# Footy SQL

Footy SQL is a Python command-line tool that loads real football results into a PostgreSQL database and computes league tables and match statistics in SQL.

The schema is normalized and enforces its own rules (keys, types and `CHECK` constraints), so invalid data, such as negative goals or a team playing itself, cannot be stored. Loading is transactional and idempotent, and the league table is a single SQL query using CTEs and window functions.

## Features

- Normalized PostgreSQL schema (`league`, `season`, `team`, `match`) with foreign keys, unique constraints and `CHECK` constraints.
- Loads a league season from CSV inside a single transaction. Loading the same file twice leaves the database unchanged.
- League table computed in SQL, optionally as of a given date.
- Home / draw / away result percentages for a league season.
- Record a single match result from the command line.
- Parameterized queries throughout (no string-formatted SQL).
- Integration tests against a real PostgreSQL, run locally and in GitHub Actions.

## Requirements

- Python 3.14+
- [PostgreSQL](https://www.postgresql.org/)
- [uv](https://docs.astral.sh/uv/)

## Installation

```bash
git clone git@github.com:FTBPF/footy-sql.git
cd footy-sql
uv sync
```

## Database Configuration

Footy SQL connects to the database in the `FOOTY_DB_URL` environment variable, a SQLAlchemy URL:

```bash
export FOOTY_DB_URL="postgresql+psycopg://user:password@localhost:5432/footy-sql"
```

If `FOOTY_DB_URL` is not set, it uses `postgresql+psycopg://`, an empty URL that libpq fills in from the standard PostgreSQL environment variables:

```bash
export PGHOST=
export PGPORT=
export PGUSER=
export PGPASSWORD=
export PGDATABASE=
```

See the [PostgreSQL documentation on environment variables](https://www.postgresql.org/docs/current/libpq-envars.html) for the full list. If the database cannot be reached, the CLI exits with a clear error message instead of a traceback.

## How to add Data
 
The repository does not include the season CSV files, so you download them yourself, one at a time, with your browser (see the note at the end of this section).
 
Footy SQL works using local CSV files. To analyze different leagues or seasons, you just need to download the data and save it in the right format.
 
1. Go to [football-data.co.uk](https://www.football-data.co.uk/data.php).
2. Download the CSV file for the league and season you want to analyze.
3. Place the file inside the `data/` folder in the root of this project.
4. Rename the file using the format: `{League}-{Season}.csv`
 
The loader only needs these columns: `Date`, `HomeTeam`, `AwayTeam`, `FTHG`, `FTAG`, `HTHG` and `HTAG`. Extra columns (shots, cards, odds and so on) are ignored. Dates in `dd/mm/yy` and `dd/mm/yyyy` format are both accepted. See the [column notes](https://football-data.co.uk/notes.txt) on football-data.co.uk for the meaning of every column in the source files.
 
> **Note:** football-data.co.uk states that its data is free but intended for private individuals only, and not for commercial or data-training products using automated bots, scrapers or AI. This project is personal, non-commercial learning material, so the data files are not included in this repository. Keep your `data/` directory out of version control (add it to `.gitignore`), and if you fork the project, do not redistribute the data files.

## CLI Commands

### `footy db init`

Creates the database schema. Does nothing if the schema already exists.

```bash
uv run footy db init
```

| Option | Required | Description |
|---|---|---|
| `--drop` | No | Drops the footy tables before creating the schema again. Asks for confirmation first, since all data is lost. |

### `footy load`

Loads one league season from a CSV file into the database.

```bash
uv run footy load --league <league> --season <season>
```

| Option | Required | Description |
|---|---|---|
| `--league` | Yes | League code, e.g. `SP1`. |
| `--season` | Yes | Season code, e.g. `2324` for 2023/24. |

The CSV is read from `data/{league}-{season}.csv`. The loader:

1. Reads the file with pandas (dates are parsed day first).
2. Inserts the league, season and teams if they do not exist yet.
3. Deletes any matches already stored for that season.
4. Inserts the season's matches.

Everything happens in one transaction, so a failure part-way through leaves the database untouched, and re-loading a season replaces it rather than duplicating it. The command reports how many matches and teams were loaded:

```text
Loaded SP1/2324: 380 matches, 20 teams.
```

If the file does not exist or a row cannot be loaded (for example a non-numeric goal count), the command exits with `Failed to load season:` followed by the reason, and nothing is stored.

The special league name `league` reads from the `fixtures/` directory instead, for example `--league league --season p` loads `fixtures/league-p.csv` (and `--season y` loads `fixtures/league-y.csv`).

### `footy table`

Displays the league standings for a season.

```bash
uv run footy table --league SP1 --season 2324
uv run footy table --league SP1 --season 2324 --as-of 2023-12-31
```

| Option | Required | Description |
|---|---|---|
| `--league` | Yes | League code. |
| `--season` | Yes | Season code. |
| `--as-of` | No | Only count matches up to and including this date (`YYYY-MM-DD`). |

The whole table is computed by one SQL query: home and away results are unified with `UNION ALL`, aggregated per team, and the position is assigned with the `RANK()` window function. Python only formats the result.

Teams are ranked by points (3 for a win, 1 for a draw), then goal difference, then goals scored. Teams that are level on all three share the same position and are listed alphabetically. If no matches fall on or before the `--as-of` date, the command says so instead of printing a table.

Example, using the hand-verified fixture `fixtures/league-p.csv`:

```bash
uv run footy load --league league --season p
uv run footy table --league league --season p
```

```text
 Pos     Team  P  W  D  L  GF  GA  GD  Pts
   1   Comets  3  3  0  0   6   2   4    9
   2  Badgers  3  1  1  1   4   3   1    4
   3  Anchors  3  0  2  1   2   4  -2    2
   4 Drifters  3  0  1  2   2   5  -3    1
```

With `--as-of 2023-08-22`, only the first four matches count:

```bash
uv run footy table --league league --season p --as-of 2023-08-22
```

```text
 Pos     Team  P  W  D  L  GF  GA  GD  Pts
   1   Comets  2  2  0  0   4   1   3    6
   2  Badgers  2  1  1  0   3   1   2    4
   3  Anchors  2  0  1  1   1   3  -2    1
   4 Drifters  2  0  0  2   1   4  -3    0
```

### `footy home-advantage`

Shows the percentage of home wins, draws and away wins in a league season, computed in SQL.

```bash
uv run footy home-advantage --league SP1 --season 2324
```

```text
Home win: 43.9%  Draw: 28.2%  Away win: 27.9%
```

| Option | Required | Description |
|---|---|---|
| `--league` | Yes | League code. |
| `--season` | Yes | Numeric season code, e.g. `2324`. |

### `footy record`

Records the result of a single match, the way a league secretary would on match day.

```bash
uv run footy record \
  --league SP1 --season 2324 \
  --date 2024-06-01 \
  --home "Barcelona" --away "Sevilla" \
  --score 2:1 --half-time 1:0
```

```text
Recorded: Barcelona 2:1 Sevilla (2024-06-01)
```

| Option | Required | Description |
|---|---|---|
| `--league` | Yes | League code. |
| `--season` | Yes | Numeric season code, e.g. `2324`. The season must already be loaded. |
| `--date` | Yes | Match date (`YYYY-MM-DD`). |
| `--home` | Yes | Home team name. Must already exist in the database. |
| `--away` | Yes | Away team name. Must already exist in the database. |
| `--score` | Yes | Full-time score as `H:A`, e.g. `2:1`. |
| `--half-time` | Yes | Half-time score as `H:A`, e.g. `1:0`. |

The match is inserted in a single transaction. The command only adds a match: it never creates leagues, seasons or teams, so load the season first.

Invalid input is rejected, either by validation in Python (malformed or negative scores, unknown season or team) or by the database constraints (a team playing itself, a half-time score above the full-time score, or a team with two home matches on the same day). Python validation errors have their own message; when a constraint rejects the match, the command shows the database's error after `Failed to record this match:`. 

## Testing

The tests run against a real PostgreSQL database. Use a dedicated test database, because its tables are dropped and recreated at the start of the test run, and emptied before every test.

```bash
export FOOTY_TEST_DB_URL="postgresql+psycopg://user:password@localhost:5433/footy-sql-test"
uv run pytest
```

The tests (`tests/test_schema.py`) check that the schema rejects invalid data, each one against the constraint that should catch it: duplicate team names, a team playing itself, negative goals, duplicate matches on the same day, half-time goals above full-time goals, and matches with unknown teams. Loading, standings and recording are not covered by automated tests yet.

As a safety measure, the test suite refuses to run if `FOOTY_TEST_DB_URL` is not set, or if it appears to point at the development database.

GitHub Actions runs the tests on every push to `main` and on every pull request, using a PostgreSQL 17 service container (see `.github/workflows/test.yml`).

## Project Structure

```text
footy-sql/
├── .github/workflows/
│   └── test.yml
├── src/
│   └── footy_sql/
│       ├── sql/
│       │   ├── schema-init.sql
│       │   └── schema-drop.sql
│       ├── __init__.py
│       ├── db.py
│       ├── loading.py
│       ├── recording.py
│       ├── standings.py
│       └── stats.py
├── tests/
│   ├── conftest.py
│   └── test_schema.py
├── project/
│   └── README.md
├── data/
├── fixtures/
├── pyproject.toml
└── README.md
```

- `__init__.py` – The `footy` command-line interface (Click).
- `db.py` – Database connection (`FOOTY_DB_URL`), a small `query` helper, and schema creation/removal.
- `loading.py` – Reads season CSVs and loads them into the database.
- `recording.py` – Validates and records a single match result.
- `standings.py` – The league table SQL query and its Python wrapper.
- `stats.py` – Home-advantage statistics.
- `sql/` – Schema definition and drop scripts.
- `project/README.md` – The original project brief this work is based on.
- `tests/` – Test database fixtures and safety checks (`conftest.py`) and the schema constraint tests (`test_schema.py`).
- `data/` – Season CSVs from football-data.co.uk.
- `fixtures/` – Small hand-verified leagues.

## Tech Stack

Python 3.14, PostgreSQL, SQLAlchemy, psycopg 3, pandas, Click, pytest, uv and GitHub Actions.

---
Created by Francisco Figueiredo, 2026
