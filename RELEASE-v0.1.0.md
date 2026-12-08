# HVAC Studio 0.1.0 — Research release

**8 December 2026** | Windows 10/11 x64 | Unsigned research milestone

## Purpose and scope

HVAC Studio was developed to make engineering system research reproducible
across a visual authoring environment, a command-line runner, and Python.
The goal is to keep model logic in Python while giving components explicit
input/output contracts, allowing researchers to connect, inspect and execute
the same model without maintaining separate GUI and script implementations.

This release consolidates the work since the initial June preview builds
through the September 7 workspace revision. It is a research software
snapshot, not a certified building simulation platform or a production
control system. No continued maintenance is promised.

## Design

A component represents an equipment model, controller, transform, or other
calculation unit. Nodes are typed, unit-aware component endpoints. A system
links outputs to inputs and explicitly maps its public interface; components
are never connected by guessing names. The same persisted project and graph
artifacts define the model for all execution paths.

The Go runner loads and validates the contracts, builds a topological
execution plan, and delegates component evaluation to a persistent Python
JSONL worker. The outer graph is acyclic; iterative feedback is represented
inside an explicit solver component. Composite systems expose their child
systems as components and preserve child state. Unit conversions are
explicit in connection metadata.

The desktop application uses Wails and a local Studio UI/API. Project files
remain the source of truth, including the graph, component code, datasets,
parameter sets, scenarios, run records and exported runtime profiles.
The visual canvas layout does not affect numerical execution.

## What is included

- Component-system authoring: inspect, create, duplicate and edit components,
  typed nodes, parameters and states; connect endpoints; map public inputs
  and outputs; persist and rearrange diagrams, including bundled examples.
- Python authoring: contract-derived snippets, source checks, generated
  wrappers preserving user step code, component-linked diagnostics,
  scalar/stateful/vectorized/external executable/composite/solver/ML-backed
  component templates.
- Execution: one-case, scenario batch, ordered time series with carried
  state, and persistent evaluation through the runner; cancellation and
  retry controls, saved run records, latest values on nodes and connections,
  execution order, timings, states, logs and CSV/JSON output.
- Data validation: CSV import including Korean encodings, explicit column
  mappings and missing-value policy, observed-versus-computed scatter and
  residuals, RMSE/MAE/MBE/CVRMSE/R2, high-error rows and saved records.
- Calibration: grid search, differential evolution and least squares;
  bounded candidates, weighted objectives, saved parameter sets and
  before/after validation. The baseline graph remains unchanged until the
  modeller explicitly applies the result.
- Optimization: grid search, differential evolution and custom SDK search
  scripts, bounded decisions and output constraints, candidate feasibility,
  saved scenarios/parameters and repeatable result records.
- Automation and delivery: CLI and Python SDK, persistent sessions, pooled
  independent evaluation and asynchronous interfaces; runtime export
  carrying project artifacts, public IO, helper scripts, and bundled tools
  where selected.
- Packaging: simplified repository layout, repo-local development tools,
  portable Windows builds and a fixed local build location at dist/latest.

## Examples and verification

The repository contains 15 numbered examples, from scalar and custom
components through feed-forward and stateful systems, a chiller-plant-like
system, optimization, runtime-only delivery, generated wrappers, vectorized
execution, external executable adapters, solver boundaries, unit conversion,
composite systems, and AHU/RC/ANN composition.

The release pipeline runs core Go and Python checks, Studio and walkthrough
checks, golden example and invalid-graph validation, documentation and
wording checks, upgrade rehearsal, and package-specific smoke tests.
The portable package test includes launch of the desktop entrypoint and
execution with the bundled CLI and Python runtime, project editing workflows,
runtime export and execution of exported artifacts. Installer verification
checks the payload and installation plan; macOS verification checks the
support bundle and documentation, not a native Mac executable.
The release is published only after these workflow gates complete.
These are software regression and contract checks, not independent
experimental validation of HVAC physics, model accuracy or control safety.

## Downloads

| Asset | Intended use |
| --- | --- |
| hvac-studio-0.1.0-windows-amd64-portable.zip | Main desktop distribution, including executable and support folders |
| hvac-studio-0.1.0-windows-amd64-installer.zip | PowerShell installer bundle wrapping the portable package |
| hvac-studio-runtime-0.1.0-windows-amd64.zip | Headless runner and bundled runtime |
| hvac-studio-0.1.0-macos-universal-experimental.zip | Experimental support material and prerequisites, not a native signed app |
| hvac-studio-docs-0.1.0.zip | Offline documentation |
| hvac-studio-sdk-0.1.0.zip | Python SDK and worker wheels/source distributions |
| SHA256SUMS.txt | SHA-256 verification for the six archives |

Primary platform is Windows 10/11 x64 with Microsoft Edge WebView2 Evergreen
Runtime. The included Python runtime covers the bundled example workflows;
the SDK sources require Python 3.11 or later. Extract the portable archive
and keep all support folders alongside HVAC Studio.exe. Start by running

    .\bin\bcs-env.exe check --root . --json

from the extracted package, then double-click HVAC Studio.exe. For headless
workflows use the runtime archive and the CLI/SDK guides. For the installer,
review its README and installation plan (install.ps1 -PlanOnly).

All artifacts are **unsigned**. This numbered release is intentionally
marked as a GitHub pre-release because stable signed public distribution
requirements have not been satisfied. The macOS support archive is neither
signed nor notarized; Linux packaging, automatic updates, and launching by
.bcsproj file association are not supported. Check the release-trust and
release-manifest files inside the packages. SHA-256 hashes verify integrity,
not publisher identity.

## Compatibility and upgrade

Use a new extracted directory. Keep existing project files, Python sources,
datasets and parameter sets separately rather than overwriting a prior
workspace. The release gate rehearses compatible 0.1.x project migration and
validation; custom components and third-party dependencies still need their
own tests. If an older package is retained, use its matching runtime for
reproduction and re-run representative cases before adopting this snapshot.
Do not treat a successful example as validation of arbitrary components.

Source and guides:
- https://github.com/Gonie-Gonie/hvac-studio/tree/v0.1.0
- https://github.com/Gonie-Gonie/hvac-studio/blob/v0.1.0/docs/architecture.md
- https://github.com/Gonie-Gonie/hvac-studio/blob/v0.1.0/docs/user/quick-start.md
- https://github.com/Gonie-Gonie/hvac-studio/blob/v0.1.0/docs/user/workflows.md
- https://github.com/Gonie-Gonie/hvac-studio/compare/v0.1.0-alpha.5...v0.1.0
