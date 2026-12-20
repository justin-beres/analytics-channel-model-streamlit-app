# PCA Economic Model — Runbook

This runbook focuses on the PCA Analysis Model and PCA Scenario Comparison pages. The application also has CCC Business Model and Partnership Model pages; see the [README](../README.md) for the application overview.

## Environment and startup

Use Python 3.12 or later and follow the [development setup and startup instructions](../README.md#development-setup-and-run). From the repository root, the documented command starts the local Streamlit application. The setup and startup commands were checked against the project manifests and entry point but were not executed as part of this documentation update.

For module organization and the PCA execution path, see the [architecture overview](architecture.md), [component diagram](diagrams/component.svg), and [simulation execution sequence](diagrams/simulation-execution-sequence.svg).

## Program purpose

The PCA Economic Model estimates the staffing capacity and financial results of delivering Remote Therapeutic Monitoring (RTM) services through a patient care assistant (PCA).

It compares fixed service fees, percentage allocations of RTM collections, and combinations of those payments.

Results are planning estimates based on submitted assumptions. The program does not determine clinical appropriateness, establish billing eligibility, or predict actual reimbursement.



## Modeling approach

Each simulation trial represents one PCA working for one month.

The model calculates available patient-service time from paid hours, productive time, and coordination time. It samples patient session counts and session durations from the configured distributions, then admits complete patient-month workloads until the available capacity is reached.

For each trial, the model calculates:

- Patients served, sessions delivered, and patient-session minutes.
- Qualifying RTM management time and modeled management-code units.
- Expected device-service units using population-level device-day weights.
- Reference amounts and expected collections after eligibility and
  collection-realization adjustments.
- Partner allocations.
- Partner fixed payments, total receipts, and amounts remaining after PCA wages.
- Partner collections remaining after partner payments.

Management and device collection shares are applied separately to each component’s total realized collections.

Device-day assumptions are independent of patient-session minutes. Installing a device or providing PCA contact does not automatically establish device-service billing eligibility.



## Application pages

### PCA Analysis Model

Evaluates one submitted set of assumptions across the selected number of simulation trials.

Results include staffing capacity, modeled CPT-code contributions, collection allocations, fixed-fee funding, PCA wage costs, and combined fixed-plus-percentage payments per patient-month.

The “Collection Splits per Patient” section calculates:

Partner total payment =
fixed fee + Partner management receipts + Partner device receipts

Partner available collections =
total collections − practitioner receipts − Partner total payment



### PCA Scenario Comparison

Evaluates multiple combinations of session-count modes, session-duration modes, device inclusion, and allocation shares.

The base assumptions come from configured defaults or a snapshot of the last successfully submitted PCA request. Workload-mode overrides preserve the base distributions’ minimum and maximum values.

The “Fixed Fee + Collection Share Comparison” section evaluates candidate fixed fees and percentage allocations using shared workload trial outputs. It includes paired zero-percentage benchmark arrangements.

The validation section supports reconciliation with a saved PCA Analysis run when workload and other effective assumptions match.



## Execution and saved results

Calculations run only after the user selects the relevant Run button.

Successful runs publish a saved request and result. Subsequent input edits may mark those results stale. Displayed results continue to represent the submitted assumptions until another successful run replaces them.

Arrangement selectors, display filters, and chart controls operate on published results without rerunning the workload simulation.



## Interpretation of results

Per-patient summaries are calculated within each valid positive-patient trial before aggregation. Zero-patient trials are excluded from undefined per-patient ratios and reported separately. Incomplete trials are excluded from valid-trial summaries.

Averages and percentiles describe the modeled trial outcomes; they are not guarantees.

Negative balances are retained to show modeled funding shortfalls.



## Reproducibility

The model uses a submitted random seed and trial count. Matching effective inputs and seed settings should reproduce the corresponding calculations.

To reconcile results across pages, compare the saved assumptions, including distribution bounds and modes, device assumptions, allocation shares, eligibility factors, reimbursement amounts, fixed fee, PCA wage, seed, and trial count.
