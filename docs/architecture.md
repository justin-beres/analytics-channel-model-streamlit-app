# Architecture overview

This document describes the implemented Channel Analytics Streamlit application from static source and configuration review. It is a Profile 2 overview for developers and engineering portfolio readers; it is not a claim of runtime verification or full Clean Architecture compliance.

## Application context

The application provides four Streamlit areas: CCC Business Model, Partnership Model, PCA Analysis Model, and PCA Scenario Comparison. Users edit configurable economic and workload assumptions, submit a model run or comparison, and review tables, summaries, charts, and selected patient-session detail. Some result views support CSV export.

The active workflows calculate in process. PCA requests and published view models are held in Streamlit session state; the reviewed composition does not establish database persistence or an external service dependency for the model calculations. Authentication and Firebase-related modules exist in the repository, but the current main composition does not wire them into these pages.

## Module organization and dependencies

| Area | Implemented responsibility | Representative source |
| --- | --- | --- |
| Domain | Dataclass entities used by selected repository workflows. The PCA simulation primarily exchanges its own request, response, and result DTOs rather than relying on a separate domain service layer. | src/domain/entities.py; src/application/use_cases/pca/pca_analysis_dtos.py |
| Application | Model-specific validation, calculations, simulation, and use cases for channel baseline, partnership, PCA, scenario comparison, and RTM code rules. | src/application/use_cases/ |
| Interface adapters | Controllers map screen inputs into requests and coordinate use cases; presenters turn responses into view models; ports define view-model output contracts. | src/interface_adapters/controllers/, presenters/, ports/, view_models/ |
| Infrastructure | Model configuration and Plotly chart renderers used by screens and result views. | src/infrastructure/config/app_config.py; src/infrastructure/visualization/plotly/ |
| Streamlit GUI | Application shell, router, pages, input sections, result sections, session-state holders, and presentation components. | src/gui/streamlit/ |
| Composition roots | Construct controllers, presenters, page objects, and configured dependencies, then supply them to the Streamlit application. | src/main/main.py; src/main/compose_streamlit_app.py; src/main/compose_pca_analysis.py |

The broad dependency shape is GUI and composition code toward controllers and application use cases; controllers invoke use cases, and presenters construct view models for the GUI to display. Composition roots intentionally reference multiple areas to wire the application.

The implementation does not enforce a strict inward-only dependency rule everywhere. Some Streamlit screens import application DTOs or validation functions and infrastructure configuration or chart renderers directly. Plotly renderers consume interface-adapter view models, and a histogram renderer imports Streamlit. These are observed dependencies, not evidence that the application fully conforms to Clean Architecture. The main entry point currently composes the four business pages; repository authentication modules are not part of that active composition.

## Analytical processing

For PCA analysis, Streamlit input sections collect time availability, session-count and duration distributions, RTM assumptions, allocation shares, fees, wages, seed, and trial count. PcaAnalysisController.prepare_request maps these values and configured prices into a PcaAnalysisRequest. The page validates the request before enabling the Run Model action, and RunPcaAnalysisUseCase.execute validates it again at the application boundary.

The PCA use case derives available patient-session minutes from paid hours, productive time, and coordination time. It generates patient-month candidates from configured triangular distributions, admitting complete workloads while capacity remains. Candidate and draw safeguards can mark a trial incomplete. For admitted patients, the model derives qualifying management minutes, applies the repository's modeled RTM code-unit rules, and calculates reference amounts and expected collections from submitted eligibility and collection-realization assumptions.

After the workload run, PcaAnalysisController coordinates device-service scenario calculations, wage/fee comparison, and collection-split calculations. Separate management and device allocations are calculated from their relevant assumptions. The presenter builds a combined view model, which the session holder stores for Streamlit result sections, charts, and tables. Scenario Comparison reuses workload outputs to compare selected workload modes and payment arrangements.

These are modeled economic calculations. Configured prices, eligibility factors, collection realization, and allocation shares are assumptions supplied to the model; they are not verified commercial agreements, observed collections, billing determinations, or reimbursement guarantees.

## Simulation and summaries

The PCA simulation samples session counts and session durations from configured triangular distributions. Each trial creates its own pseudorandom stream from the submitted random seed plus the trial number. The request supports 1 to 5,000 trials. Safety-limited incomplete trials are counted separately and omitted from valid-trial summaries.

The application aggregates valid trial metrics into mean, median, empirical 10th and 90th percentiles, minimum, and maximum. Patient-level session detail is retained for a selected valid trial, subject to implementation detail limits. Matching effective inputs and seed are designed to reproduce results under the same code and runtime; changes to code, assumptions, configuration, or runtime may change results. Simulation existence does not establish statistical validity, and simulated outcomes are not observed business performance.

## Runtime and deployment

The declared runtime is Python 3.12 or later (pyproject.toml, runtime.txt). Dependencies are declared in pyproject.toml; requirements.txt installs the editable project with development extras. The documented local startup command is in the [README](../README.md#development-setup-and-run). .streamlit/config.toml contains local Streamlit presentation settings.

The reviewed source and configuration establish local Streamlit startup, not a hosted deployment. The existing [deployment illustration](deployment-channel-partner-app.png) shows a GitHub and Streamlit host topology, but that topology has not been independently verified. No editable source for that PNG was located during the audit. Do not treat it as evidence of a live deployment, deployment pipeline, or configured secret store.

## Architecture diagrams

- [Component diagram](diagrams/component.svg) summarizes the main software areas and selected static dependencies. The arrows are labeled as source dependencies and do not represent runtime call order.
- [PCA simulation execution sequence](diagrams/simulation-execution-sequence.svg) traces a submitted PCA run through request preparation, simulation, follow-up calculations, presentation, and rendering.
- The existing deployment PNG is retained as an unverified illustration; it is not used as a verified deployment view.

## Limitations and verification status

- **Implementation:** the active calculation workflows are in-process and use Streamlit session state for published results; this overview does not establish durable persistence or active hosted authentication.
- **Model:** workload distributions, prices, eligibility, collection realization, and allocation controls are configurable model inputs. They represent assumptions and uncertainty, not guaranteed outcomes.
- **Deployment:** hosted topology, GitHub deployment retrieval, and secret-store integration remain unverified.
- **Regulatory and reimbursement:** this documentation does not certify clinical appropriateness, medical necessity, billing eligibility, regulatory compliance, or reimbursement accuracy.
- **Verification:** architecture and behavior claims above come from static source/configuration review. The application, simulations, and tests were not run for this documentation update.
