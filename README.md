# dbt Hello World

[![CI](https://github.com/simonerigoni/dbt_hello_world/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/simonerigoni/dbt_hello_world/actions/workflows/ci.yml?query=branch%3Amain) [![CD](https://github.com/simonerigoni/dbt_hello_world/actions/workflows/cd.yml/badge.svg?branch=main)](https://simonerigoni.github.io/dbt_hello_world/) [![License](https://img.shields.io/github/license/simonerigoni/dbt_hello_world)](LICENSE.md) [![Python](https://img.shields.io/badge/python-3.15-blue)](pyproject.toml) [![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv) [![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit) [![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovatebot)](https://renovatebot.com)

## Introduction

A simple [dbt](https://www.getdbt.com/) Hello World that uses a local [DuckDB](https://duckdb.org/) database, so no server is needed. The raw data comes from two CSV files in the `data` folder, declared as dbt sources and read directly by DuckDB, and a small `country_codes` seed adds reference data. The data goes through three layers:

- **Bronze**: `bronze_customers` and `bronze_orders` are views over the raw sources, unchanged.
- **Silver**: `silver_orders` is an incremental model that keeps only the completed orders, casts the types and adds the customer details. After the first run it only processes the new orders.
- **Gold**: `gold_revenue_by_country` is a table with the orders, revenue and average order value per country, plus the country code and region from the seed. `gold_customer_segments` and `gold_customer_cohorts` are dbt Python models: the first gives every customer a `high`, `medium` or `low` segment by revenue, the second computes the monthly retention of customers grouped by the month of their first completed order.

The `dbt_hello_world` package in `src/dbt_hello_world` has a `dbt-hello-world` command line tool that generates new random data, runs the dbt project and prints the gold layer, draws the lineage graph and generates the static docs.

The project also shows:

- **Tests**: `unique`, `not_null`, `relationships` (every order has an existing customer) and `accepted_values` (completed or cancelled).
- **Singular test**: `tests/assert_gold_revenue_matches_silver.sql` fails if the gold revenue differs from the sum of the silver order amounts.
- **Unit test**: `models/silver/unit_tests.yml` checks that `silver_orders` keeps only the completed orders, with the customer details.
- **Snapshot**: `customers_snapshot` keeps the history of the customers (slowly changing dimension type 2).
- **Incremental model**: `silver_orders` uses `order_id` as unique key and, with `is_incremental()`, only reads the orders from the latest loaded date onwards.
- **Custom generic test**: `is_positive` in `tests/generic/is_positive.sql` checks that a column is greater than 0, or at least 0 with `allow_zero: true`.
- **Package**: [dbt_utils](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/), whose `not_empty_string` test checks the silver customer names.
- **Contract**: `gold_revenue_by_country` has an enforced contract, so the build fails if a column name or data type changes.
- **Source freshness**: the sources have a `_loaded_at` column and a `freshness` block with only `warn_after` of 1 day. The sample data is from early 2026, so `dbt source freshness` always warns but never fails.
- **Exposure**: `revenue_dashboard`, a made-up dashboard on the gold layer, so the lineage graph ends in a consumer.
- **Semantic layer**: the `orders` semantic model on `silver_orders`, with the `total_revenue` and `number_of_orders` metrics, and the `metricflow_time_spine`.
- **Descriptions**: every source, seed, model and column is described in the YAML files, the longer ones with `{% docs %}` blocks from `models/docs.md`.
- **Analysis**: `analyses/top_customers_by_revenue.sql` lists the top 3 customers by revenue. It is compiled but never built.
- **Python models**: with dbt-duckdb they run inside DuckDB, and `dbt.ref` returns a DuckDB relation, so they need no pandas.
- **Macro**: `safe_divide` divides and rounds, returning null when the denominator is 0. The gold model uses it for the average order value.

## Software and Libraries

This project uses Python 3.15 and the most important packages are:

- [uv](https://docs.astral.sh/uv/)
- [dbt-core](https://www.getdbt.com/)
- [dbt-duckdb](https://github.com/duckdb/dbt-duckdb)
- [DuckDB](https://duckdb.org/)
- [matplotlib](https://matplotlib.org/)
- [SQLFluff](https://sqlfluff.com/) with `sqlfluff-templater-dbt`

## Data

Have a look at the `data` folder and its [DATA.md](data/DATA.md) file.

## Local configuration

To set up a local environment and install all dependencies, run `uv sync` from the project folder.

Then run the checks with:

```bash
uv run pre-commit run --all-files
uv run pytest
```

## Code Quality

Code quality is maintained through automated checks and linting using pre-commit. You can change the hooks in `.pre-commit-config.yaml`.

To trigger the pre-commit hooks without an actual commit you can run `uv run pre-commit run --all-files -v`.

It is also possible to run manually the individual tools:

- `uv run ruff check --fix`
- `uv run ruff format .`
- `uv run pyright .`
- `uv run sqlfluff lint dbt_project`
- `uv run sqlfluff fix dbt_project`

The SQL files are linted with [SQLFluff](https://sqlfluff.com/) and its dbt templater, which renders the Jinja with dbt before checking the SQL. The settings are in `.sqlfluff`. The dbt templater compiles the project, so run `uv run dbt deps` in `dbt_project` first.

## Testing

Tests are implemented using `pytest` and coverage is tracked with `pytest-cov`.

- `tests/test_generator.py`: the same seed always gives the same valid data, apart from `_loaded_at`.
- `tests/test_cli.py`: the arguments and the defaults of every command, with dbt replaced by a fake.
- `tests/test_lineage.py`: the layout of the lineage graph, its JSON description and the drawing.
- `tests/test_dbt_project.py`: the integration tests. They copy `dbt_project` and `data` to a temporary folder, so nothing touches the local DuckDB file, then run `dbt build` twice, `dbt source freshness`, `dbt compile`, `dbt docs generate --static` and SQLFluff, run the project on generated data, and check that `images/dbt-dag.json` is up to date. If that last check fails, run `uv run dbt-hello-world lineage` and commit both files.

The detailed coverage report is generated by the pre-commit hook and it is available in [COVERAGE.md](COVERAGE.md) file.

It is also possible to run manually the individual tests:

- `uv run pytest`
- `uv run pytest tests/test_generator.py tests/test_cli.py tests/test_lineage.py`, only the fast unit tests
- `uv run pytest tests/test_dbt_project.py::test_dbt_build`

## Running the code

The easiest way is the `dbt-hello-world` command line tool, from the root of the repository:

| Command | What it does |
| --- | --- |
| `uv run dbt-hello-world run` | Runs `dbt deps` if the packages are missing, `dbt build` and `dbt source freshness` on the committed sample data, then prints the gold tables |
| `uv run dbt-hello-world generate` | Writes new random `raw_customers.csv` and `raw_orders.csv` to `temp/data` |
| `uv run dbt-hello-world run --data temp/data` | Same as `run`, on the generated data |
| `uv run dbt-hello-world all` | `generate` and then `run --full-refresh` on the new data, in one go |
| `uv run dbt-hello-world lineage` | Draws `images/dbt-dag.png` and writes `images/dbt-dag.json` |
| `uv run dbt-hello-world docs` | Generates the static docs (`dbt docs generate --static`) and opens `dbt_project/target/static_index.html` in the browser, the same file the Pages workflow publishes |

`docs` takes `--data` like `run`, and `--no-open` to write the HTML file without opening it. `generate` and `all` take `--customers` (default 10), `--orders` (default 50), `--seed` (default 42), `--output` (default `temp/data`) and `--loaded-at`. The same seed always gives the same data; only `_loaded_at` changes, so the freshness check passes on freshly generated data. Run `uv run dbt-hello-world --help` or `uv run dbt-hello-world <command> --help` for all the options.

### Using generated data

`generate` writes the CSVs to `temp/data`, which Git ignores, so the committed samples in `data` are never overwritten. `run --data temp/data` sets `DBT_HELLO_WORLD_DATA` to that folder (in `sources.yml` it defaults to `../data`) and `DBT_HELLO_WORLD_DATABASE` to a `dbt_hello_world.duckdb` file inside it, so the incremental model and the snapshot of one data set never mix with another.

After generating new data into the same folder, use `run --data temp/data --full-refresh` so the incremental model and the snapshot start from scratch. `all` does both steps in one go.

The same thing works with plain dbt, from the `dbt_project` folder:

```bash
DBT_HELLO_WORLD_DATA=../temp/data DBT_HELLO_WORLD_DATABASE=../temp/data/dbt_hello_world.duckdb uv run dbt build
```

### With plain dbt

All the dbt files are in the `dbt_project` folder. From there, run `uv run dbt deps` to install `dbt_utils`, then `uv run dbt build` to load the seed, build the models and the snapshot and run the tests. The data ends up in the local `dbt_hello_world.duckdb` file.

To see the gold layer, run `uv run dbt show --select gold_revenue_by_country`. `dbt show` cannot preview Python models, so use `uv run dbt-hello-world run` to see `gold_customer_segments` and `gold_customer_cohorts`.

The metrics are parsed and validated by dbt, but querying them needs [MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow), which is not a dependency but can be run on the fly with uv, for example after a `dbt build`:

```bash
uv run --with dbt-metricflow mf query --metrics total_revenue,number_of_orders --group-by order__country
uv run --with dbt-metricflow mf query --metrics total_revenue --group-by metric_time__month
```

## Basic dbt commands

Run them from the `dbt_project` folder, prefixed with `uv run`.

| Command | What it does |
| --- | --- |
| `dbt parse` | Parses the project and writes `target/manifest.json`, a quick check of the YAML and Jinja |
| `dbt debug` | Checks the installation, `profiles.yml` and the database connection |
| `dbt deps` | Installs the packages listed in `packages.yml` |
| `dbt seed` | Loads the CSV files in `seeds` into the database |
| `dbt run` | Builds the models |
| `dbt run --full-refresh` | Rebuilds the incremental models from scratch |
| `dbt snapshot` | Runs the snapshots |
| `dbt test` | Runs the data tests and the unit tests |
| `dbt test --select test_type:unit` | Runs only the unit tests |
| `dbt test --select test_type:singular` | Runs only the singular tests in `tests` |
| `dbt test --select test_name:is_positive` | Runs only the `is_positive` custom generic test |
| `dbt source freshness` | Checks how old the raw data is, using `_loaded_at` |
| `dbt build` | Runs seeds, models, snapshots and tests in dependency order |
| `dbt run --select silver_orders+` | Builds `silver_orders` and everything downstream of it |
| `dbt show --select gold_revenue_by_country` | Previews the rows of a model |
| `dbt compile` | Writes the compiled SQL of the models, tests and analyses to `target` without running it |
| `dbt ls` | Lists the resources in the project |
| `dbt docs generate` | Generates the documentation and the lineage graph |
| `dbt docs generate --static` | Generates the documentation as a single `target/static_index.html` file |
| `dbt docs serve` | Serves the documentation in the browser |
| `dbt clean` | Deletes the `target` and `dbt_packages` folders |

## Lineage graph

The lineage graph of the project, with the same colors as in the dbt docs, from the sources to the exposure and the metrics. It is drawn by `uv run dbt-hello-world lineage`, which also writes `images/dbt-dag.json`, a text description of the graph used by the tests. After changing the project, run it again to update both files.

![dbt lineage graph](images/dbt-dag.png)

The dbt docs, with the interactive lineage graph, are published on GitHub Pages at [simonerigoni.github.io/dbt_hello_world](https://simonerigoni.github.io/dbt_hello_world/). The CD workflow in `.github/workflows/cd.yml` builds the project and deploys the static docs on every push to `main`.

To browse the docs locally, run `uv run dbt-hello-world docs` from the root of the repository (`--no-open` only writes the file). From the `dbt_project` folder you can also run `uv run dbt docs generate` and then `uv run dbt docs serve` for the interactive docs.

## List of activities

In the [TODO.md](TODO.md) file you can find the list of tasks and ongoing activities.

## Licensing and acknowledgements

Have a look at [LICENSE.md](LICENSE.md).

## Outro

I hope this repository was interesting and thank you for taking the time to check it out. On my Medium you can find a more in depth [story](https://medium.com/@simone-rigoni01/hello-world-from-dbt-ec4c4315056c). Let me know if you have any question and if you like the content that I create feel free to [buy me a coffee](https://www.buymeacoffee.com/simonerigoni).
