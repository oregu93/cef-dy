# R10 — PCF19 read-only closure / 2026-12-21

Status: read-only verification and method documentation complete; scientific reference acceptance pending. Private numerical details, input spectra, parameters, plots and exact checksums are recorded separately in the private repository and saved reproducibility artifacts. No private numerical results are published here.

- Recovered the existing reproducibility archive and independently verified manifest integrity, matching archived model/parameter receipts, frozen nuisance calibration, input identity, and archived evaluation metrics from saved tables.
- Verified the saved eigenspace projectors and dipole strengths; used traces of the archived projectors to distinguish ground-only Van Vleck susceptibility, intradoublet susceptibility, and finite-temperature interdoublet susceptibility. No new CEF diagonalization, NNLS or parameter optimization.
- Compared low-field endpoint secants and absolute magnetization residuals, preserving their separate meanings. A phenomenological discussion of collective contributions is appropriate; explicit Dy–Fe, Dy–Dy, Fe–Fe exchange was not fitted.
- Reconstructed historical test spectra and standardized residual plots using frozen discovery calibrations; counting uncertainty is not a complete error model. WMSE is not a formal reduced chi-square. Historical holdout is not a new blind experiment; missing coverage cannot be manufactured by calculation.
- Instrument-scenario labels must distinguish the discovery elastic-tail function from the actual CEF kernel. Sensitivity across variants is not a statistical parameter confidence interval.
- Continued evidence triage in [CEF literature ledger addendum](../05_Literature/CEF_LITERATURE_LEDGER_ADDENDUM_2026-12-21.md), including Zvezdin/Matveev, Belov, Nikitin and Klement'ev primary text, and explicit pending primary Schuchert recovery. Preserve distinction between reported, inferred and calculated energy levels, along with non-CEF alternatives.
- Wide parameter search should not be repeated without an evidenced reason. Preserve the model family alternatives, acknowledge unresolved uniqueness and covariance, and prioritize truly independent microscopic and magnetic measurements. Any future expensive calculation runs on the local user machine.

Remaining: owner acceptance; retrieval and QA of original optical and magnetic source data; independent spectral coverage; full error/resolution characterization. Do not mark scientific acceptance as PASS automatically.
