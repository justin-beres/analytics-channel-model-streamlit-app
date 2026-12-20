# Channel Analytics Streamlit App

This Python application supports configurable channel economics and remote therapeutic monitoring (RTM) planning. It models staffing capacity, collections, and payment scenarios from submitted assumptions. Simulated outputs are planning estimates, not actual financial performance or guaranteed reimbursement.

## Implemented pages

- **CCC Business Model** — models channel baseline economics for chronic care management and remote patient monitoring.
- **Partnership Model** — evaluates modeled partner economics and payment allocations.
- **PCA Analysis Model** — simulates one patient care assistant's monthly capacity, patient sessions, RTM activity, collections, and fee scenarios.
- **PCA Scenario Comparison** — compares workload and payment arrangements across configured scenario inputs.

The PCA workflow uses configured distributions for patient sessions and session durations. Its stochastic trials use a submitted seed; the same effective inputs and seed are designed to reproduce corresponding results under the same implementation and runtime. This is seeded stochastic simulation, not a purely deterministic analytical model.

## Architecture

The application uses Streamlit pages and routing, composition roots, model-specific application use cases, interface-adapter controllers and presenters, configuration, and visualization components. The code is layered, but does not claim full Clean Architecture compliance. See the [architecture overview](docs/architecture.md), [component diagram](docs/diagrams/component.svg), and [PCA simulation sequence](docs/diagrams/simulation-execution-sequence.svg).

## Technology

- Python 3.12+
- Streamlit
- Plotly and Matplotlib for visualizations
- scikit-learn and tzdata are declared project dependencies

## Development setup and run

From the repository root, create and activate a Python 3.12 virtual environment, then install the project and development dependencies:

    py -3.12 -m venv .venv
    .\.venv\Scripts\Activate.ps1
    python -m pip install -e ".[dev]"

Start the local Streamlit application from the repository root:

    .\.venv\Scripts\python.exe -m streamlit run src/main/main.py

These commands are based on the project dependency declarations and entry point; they were not executed during this documentation update. See the [PCA program runbook](docs/program-runbook.md) for model workflow and interpretation.

## Interpretation and limitations

Outputs depend on configurable model assumptions, including workload distributions, eligibility factors, reference prices, collection realization, and allocation shares. They do not establish a commercial agreement, observed business result, clinical appropriateness, billing eligibility, regulatory compliance, or actual reimbursement. Statistical validity and reimbursement accuracy have not been independently certified.
