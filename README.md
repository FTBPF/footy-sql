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
export FOOTY_DB_URL="postgresql+psycopg://user:password@localhost:5432/footy"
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

## Getting the Data

The repository already includes CSV files for the Premier League (`E0`), La Liga (`SP1`) and the Primeira Liga (`P1`) for the 2022/23, 2023/24 and 2024/25 seasons, so you can skip this section and go straight to the Quick Start.

To work with another league or season, download the CSV yourself from [football-data.co.uk](https://www.football-data.co.uk/data.php):

1. Open the [data page](https://www.football-data.co.uk/data.php) and choose the country.
2. On the country page, download the CSV for the season you want.
3. Save it in the `data/` directory as `{league}-{season}.csv`, where:
   - `{league}` is the value of the `Div` column in the file (for example `SP1`, `P1`, `E0`);
   - `{season}` is the two-digit start and end year, so 2023/24 is `2324`.

   For example, the 2023/24 La Liga file is saved as `data/SP1-2324.csv`.
4. Load it with `uv run footy load --league SP1 --season 2324`.

The loader only needs these columns: `Date`, `HomeTeam`, `AwayTeam`, `FTHG`, `FTAG`, `HTHG` and `HTAG`. Extra columns (shots, cards, odds and so on) are ignored. Dates in `dd/mm/yy` and `dd/mm/yyyy` format are both accepted.

Please download files by hand through the browser, one season at a time. The site asks that its data not be fetched with automated scrapers. See the usage note in the [Data](#data) section.

## Quick Start

```bash
uv run footy db init
uv run footy load --league SP1 --season 2324
uv run footy table --league SP1 --season 2324
```

## CLI Commands

### `footy db init`

Creates the database schema. Does nothing if the schema already exists.

```bash
uv run footy db init
```

| Option | Required | Description |
|---|---|---|
| `--drop` | No | Drops the existing schema before creating it. Asks for confirmation first, since all data is lost. |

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

1. Reads the file with pandas (dates are parsed as `dd/mm/yyyy`).
2. Inserts the league, season and teams if they do not exist yet.
3. Deletes any matches already stored for that season.
4. Inserts the season's matches.

Everything happens in one transaction, so a failure part-way through leaves the database untouched, and re-loading a season replaces it rather than duplicating it. The command reports how many matches and teams were loaded.

The special league name `league` reads from the `fixtures/` directory instead, for example `--league league --season p` loads `fixtures/league-p.csv`.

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

Teams are ranked by points (3 for a win, 1 for a draw), then goal difference, then goals scored. Teams that are still level share the same position.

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

### `footy home-advantage`

Shows the percentage of home wins, draws and away wins in a league season.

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

| Option | Required | Description |
|---|---|---|
| `--league` | Yes | League code. |
| `--season` | Yes | Numeric season code, e.g. `2324`. The season must already be loaded. |
| `--date` | Yes | Match date (`YYYY-MM-DD`). |
| `--home` | Yes | Home team name. Must already exist in the database. |
| `--away` | Yes | Away team name. Must already exist in the database. |
| `--score` | Yes | Full-time score as `H:A`, e.g. `2:1`. |
| `--half-time` | Yes | Half-time score as `H:A`, e.g. `1:0`. |

Invalid input is rejected, either by validation in Python (malformed or negative scores, unknown season or team) or by the database constraints (a half-time score above the full-time score, or a team with two home matches on the same day).

## Data

The `data/` directory contains season CSVs from [football-data.co.uk](https://www.football-data.co.uk/data.php) for three seasons (2022/23, 2023/24 and 2024/25):

| File prefix | League |
|---|---|
| `E0` | English Premier League |
| `SP1` | Spanish La Liga |
| `P1` | Portuguese Primeira Liga |

Only the date, teams, full-time goals and half-time goals are loaded into the database. See `data/notes.txt` for the meaning of every column in the source files.

The `fixtures/` directory holds small hand-verified leagues used to check the standings logic. Load one with `footy load --league league --season p`, then view it with `footy table --league league --season p`.

> **Note:** football-data.co.uk states that its data is free but intended for private individuals only, and not for commercial or data-training products using automated bots, scrapers or AI. This project is personal, non-commercial learning material. If you fork it, do not redistribute the data files.

## Database Schema

```mermaid
erDiagram
    league ||--o{ season : has
    season ||--o{ match : contains
    team ||--o{ match : "plays home"
    team ||--o{ match : "plays away"

    league {
        int league_id PK
        text name UK
    }
    season {
        int season_id PK
        int league_id FK
        text name
    }
    team {
        int team_id PK
        text name UK
    }
    match {
        int match_id PK
        int season_id FK
        date match_date
        int home_team_id FK
        int away_team_id FK
        int FTHG
        int FTAG
        int HTHG
        int HTAG
    }
```

Constraints on `match` that keep the data valid:

- Home and away teams must be different.
- Goals cannot be negative.
- Half-time goals cannot exceed full-time goals.
- A team cannot play two home matches, or two away matches, on the same date in the same season.
- Season, home team and away team must reference existing rows.

The schema is defined in `src/footy_sql/sql/schema-init.sql`.

## Testing

The tests run against a real PostgreSQL database. Use a dedicated test database, because its tables are dropped and recreated during the test run.

```bash
export FOOTY_TEST_DB_URL="postgresql+psycopg://user:password@localhost:5433/footy-sql-test"
uv run pytest
```

The tests check that the schema rejects invalid data: duplicate team names, a team playing itself, negative goals, duplicate matches on the same day, half-time goals above full-time goals, and matches with unknown teams.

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
├── project/
│   └── README.md
├── data/
├── fixtures/
├── pyproject.toml
└── README.md
```

- `__init__.py` – The `footy` command-line interface (Click).
- `db.py` – Database connection and schema creation/removal.
- `loading.py` – Reads season CSVs and loads them into the database.
- `recording.py` – Validates and records a single match result.
- `standings.py` – The league table SQL query and its Python wrapper.
- `stats.py` – Home-advantage statistics.
- `sql/` – Schema definition and drop scripts.
- `project/README.md` – The original project brief this work is based on.
- `tests/` – Schema constraint tests and test database fixtures.
- `data/` – Season CSVs from football-data.co.uk.
- `fixtures/` – Small hand-verified leagues.

## Tech Stack

Python 3.14, PostgreSQL, SQLAlchemy, psycopg 3, pandas, Click, pytest, uv and GitHub Actions.

---
Created by Francisco Figueiredo, 2026
