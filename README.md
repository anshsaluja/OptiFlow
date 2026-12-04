# OptiFlow

**Supply-chain resource optimization and disruption analytics**

OptiFlow is a decision-support application for warehouse-to-store allocation. It combines mathematical optimization with scenario analysis to help planners understand trade-offs between transportation cost, demand fulfillment and shortages.

## Features

- **Allocation optimization:** A Scala engine uses Google OR-Tools to generate allocation plans for a warehouse/store network.
- **Scenario Lab:** Compare independently optimized baseline and disruption scenarios across cost, fulfillment, demand and shortage metrics.
- **Decision analytics:** Inspect transportation costs, shortage penalties and changes in service levels through generated reports.
- **Interactive dashboard:** A SvelteKit interface presents allocation results and scenario comparisons.
- **Analytical exports:** DuckDB transforms scenario reports into CSV datasets for further analysis.
- **Workflow orchestration:** An Airflow DAG coordinates report generation, dashboard contract validation and analytics export.

## Architecture

```mermaid
flowchart TD
    A[Warehouse and store datasets] --> B[Scala / OR-Tools optimizer]
    B --> C[Allocation report]
    B --> D[Scenario snapshots]
    C --> E[SvelteKit dashboard]
    D --> E
    D --> F[DuckDB analytics]
    F --> G[Scenario impact CSV]
    H[Airflow orchestration] -.-> B
    H -.-> F
```

The optimization engine and presentation layer are deliberately separated. The dashboard consumes generated JSON reports rather than calculating optimization results in the browser. Scenario comparisons use independent solver runs, making the results reproducible from the same inputs and constraints.

## Technology stack

| Layer | Technology |
| --- | --- |
| Optimization | Scala 2.12, Google OR-Tools, sbt |
| Analytics | Python, DuckDB |
| Frontend | SvelteKit, TypeScript |
| Orchestration | Apache Airflow |
| Local containerization | Docker Compose |
| Continuous integration | GitHub Actions |

## Getting started

### Prerequisites

Java 17, sbt, Node.js 20 and npm. Python 3 is required for analytics. Docker and the Compose plugin are optional for the containerized dashboard.

### 1. Generate optimization reports

From the repository root:

```bash
sbt test
sbt "runMain optiflow.AllocationReportCli datasets/demo output/allocation.json"
sbt "runMain optiflow.ScenarioSnapshotCli datasets/demo output/scenarios"
```

### 2. Launch the dashboard

```bash
cd dashboard
npm install
npm run dev
```

Open [Allocation overview](http://127.0.0.1:5173) or [Scenario Lab](http://127.0.0.1:5173/scenarios).

Regenerate the reports and refresh the dashboard to inspect updated results.

Alternatively, after generating the reports, run `docker compose up` from the repository root. Compose serves the dashboard using the generated reports. See the [Docker guide](docs/docker-local.md).

### 3. Export scenario analytics

From the repository root:

```bash
python3 -m pip install 'duckdb>=1.1,<2'
python3 analytics/scenario_analytics.py output/scenarios output/scenario-impact.csv
```

## Repository structure

| Path | Purpose |
| --- | --- |
| `src/` | Scala optimization engine, CLI entry points and tests |
| `datasets/demo/` | Reproducible demonstration inputs |
| `dashboard/` | SvelteKit application and frontend tests |
| `analytics/` | DuckDB analytics and regression tests |
| `airflow/` | Scenario pipeline DAG and tests |
| `scripts/` | Integration and runtime verification utilities |
| `.github/workflows/` | Continuous integration workflows |

## Testing and reproducibility

```bash
sbt test
(cd dashboard && npm install && npm run check && npm test)
python3 -m unittest discover -s analytics -p 'test_*.py' -v
python3 -m unittest discover -s airflow -p 'test_*.py' -v
```

GitHub Actions defines checks for optimizer regression tests, generated reports, frontend validation, analytics and containerized dashboard integration. See [workflow results](https://github.com/anshsaluja/OptiFlow/actions).

For Airflow runtime verification, install a compatible Airflow environment (the dedicated CI workflow uses Airflow 2.10.5 and Python 3.11), Java, sbt, npm and DuckDB. Install dashboard dependencies, then run:

```bash
python3 scripts/verify-airflow-runtime.py
```

The verifier executes the DAG against a temporary metadata database and validates freshly generated scenario reports against the analytics export. See the [Airflow workflow](.github/workflows/airflow-runtime.yml). Airflow runs separately from the dashboard Compose configuration.

## Engineering scope

OptiFlow uses a reproducible demonstration dataset to illustrate optimization and disruption analysis. Results depend on the supplied demand, costs, constraints and penalty assumptions. The dashboard is a read-only report viewer; optimization is executed through the CLI or orchestration workflow. The project is a local engineering demonstration rather than a hosted production planning service.
