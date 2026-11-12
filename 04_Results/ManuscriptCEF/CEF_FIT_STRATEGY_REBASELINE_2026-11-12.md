# CEF fit strategy rebaseline — 2026-11-12

Status: **working scientific checkpoint**  
Branch: `work/manuscript-cef-fit-v1`  
Input code commit reviewed: `3765aec755fcf709065fb853897d190ff5bc730d`

## 1. What the completed exploratory run established

The 10 K user-executed exploratory pipeline is useful as a **diagnostic landscape probe**, not as the final CEF inference.

Established diagnostics:

- 56 retained search candidates from seven fixed BF-005 assignment branches.
- Best exploratory INS loss occurs in D7/D6 branches, but the loss is not a calibrated chi-square and does not identify a unique physical solution.
- Frozen magnetic comparison changes the preferred ordering; D6-R4 gives the best normalized M(H) shape among the retained candidates.
- Stage-08 wavefunction/g-tensor analysis shows qualitatively distinct ground-doublet classes (biaxial and near-Ising, with different easy-axis directions).
- Independent McPhase 5.6 checks on D6-R1, D6-R4, D7-R2 and F022/D6-R2 reproduce the CEF spectrum and directional ground-doublet g response at the numerical precision of the validation procedure.
- Frozen low-energy extrapolation to BF-002 predicts a strong ~4 meV single-ion CEF signal for all four shortlisted representatives, while the measured data above the already-frozen background do not show the corresponding feature. This is a strong diagnostic mismatch, but not yet a statistically calibrated exclusion limit.
- A simple uniform effective term `-h_ex J_b`, scanned through `h_ex = 0...0.5 meV`, does not remove the BF-002/BF-005 mismatch while preserving the 18–20 meV feature. This specific exchange-rescue model is therefore disfavoured as an immediate next step.

No retained candidate is promoted to a final/accepted set of `B_l^m`.

## 2. Scientific objective

Obtain one or a small number of physically adequate Dy3+ CEF parameter sets that:

1. reproduce the CEF-related TAIPAN features and relative INS intensities within the experimentally observable region;
2. do not predict grossly incompatible strong transitions in regions where TAIPAN has demonstrated sensitivity;
3. predict physically plausible anisotropic `M(H)`, susceptibility and ground-doublet g tensor;
4. remain stable enough under search initialization/domain changes to be regarded as solution families rather than optimizer accidents;
5. provide reproducible energy levels, Kramers projectors/wavefunctions and neutron transition matrix elements;
6. admit uncertainty/sensitivity envelopes for parameters and derived observables;
7. are compared post hoc with independent literature spectroscopy, magnetization, susceptibility and g-tensor information.

A unique global optimum is not required if several observationally acceptable families remain.

## 3. Evidence policy

### Fit inputs

Primary parameter inference should be driven by project TAIPAN data plus explicitly declared physics/instrument constraints.

### Literature

Literature CEF energies, published `B_l^m`, g tensors, magnetization and susceptibility are primarily **independent validation/comparison data**, not hidden fitting targets.

Literature may inform only broad physically plausible search scales/domains. Exact DyFeO3 literature values must not become narrow hard bounds without explicit disclosure, because that would weaken the independence of the final comparison.

### Exchange

Magnetic exchange remains **outside the baseline CEF fit**. It may later be used to estimate/explain residual discrepancies after an adequate zero-exchange single-ion CEF model is obtained.

## 4. Constraint hierarchy before the next global search

### Layer A — symmetry and single-ion physics

Build a reviewed constraint map before fitting:

- Dy3+: `J=15/2`, eight Kramers doublets for a time-reversal-invariant CEF Hamiltonian.
- Local Dy-site symmetry and the corresponding allowed Stevens operator set in one explicit coordinate convention.
- Structural/point-charge estimates used as scales, seeds and sanity checks, not as exact truth.
- Candidate-specific neutron transition tensors and matrix elements.
- Positivity, ordering, degeneracy and normalization identities.

Important limitation: local symmetry does **not** by itself create broad forbidden energy intervals. In low symmetry, sharp neutron selection rules may be weak. A level is "hidden" only after its transition strength, polarization, thermal population, overlap and instrumental accessibility are evaluated.

### Layer B — TAIPAN observability

Separate three classes:

1. **strictly unavailable**: outside measured/kinematically accessible E-Q coverage or otherwise undefined;
2. **weakly observable / unresolved**: suppressed by matrix elements, polarization, form factor, thermal population, resolution, overlap or background;
3. **measured with sensitivity but not observed**: usable as a censored/non-detection constraint only when the sensitivity model is explicit.

The observability map should include:

- measured E and Q coverage;
- per-point Q direction and magnetic polarization factor;
- Dy3+ form factor;
- `k_f/k_i` kinematics;
- sample temperature and state populations;
- energy resolution and unresolved-line overlap;
- background behaviour;
- scan masks / normalization blocks;
- positive-feature windows and independently justified non-detection/sensitivity windows.

This map should define where hidden levels are physically and experimentally admissible before the next large search.

## 5. Recommended search architecture

Do not assume the present 56-candidate ensemble exhausts the physically relevant parameter space.

Use a staged search:

1. **bare/effective point-charge model**  
   Re-establish a structural baseline and physically meaningful parameter scales. Effective charges may be varied in a small-dimensional model.

2. **bounded CrysFieldExplorer search**  
   Use the reviewed Cs parameter convention and physically motivated domains. Retain multiple converged families; do not select only the lowest loss.

3. **direct 15-parameter refinement only where justified**  
   Refine promising families against TAIPAN observables and observability constraints. Do not insert literature CEF energies as targets.

4. **independent validation**  
   Compare retained families with M(H), susceptibility, g tensor and independent spectroscopic literature without refitting to those data.

5. **cross-software validation**  
   Recalculate accepted representatives with PyCrystalField and/or McPhase, including levels, wavefunctions/projectors, g tensor, M(H), susceptibility and neutron matrix elements.

This architecture is consistent with published PyCrystalField and CrysFieldExplorer practice: point-charge models are useful as starting/physical-sensibility guides, low-symmetry neutron-only fits can be underdetermined, and multiple acceptable solutions should be checked against independent magnetic observables.

## 6. Stopping criterion

Stop refinement when one to three solution families satisfy all of the following at a level justified by available experimental precision:

- TAIPAN positive features: acceptable energies, shapes and relative intensities;
- TAIPAN observable null regions: no gross unobserved strong CEF transitions;
- correct qualitative magnetic anisotropy and reasonable M(H) scale;
- g-tensor anisotropy qualitatively correct and quantitatively compatible within uncertainty/sensitivity;
- susceptibility qualitatively/quantitatively reasonable where reliable data exist;
- stability under reasonable changes of initialization and search domain;
- parameter and observable uncertainty/sensitivity envelopes available;
- wavefunctions/projectors and transition matrix elements exported reproducibly;
- independent software cross-check passed;
- post-fit literature comparison does not reveal a material physical contradiction.

Conventional Gaussian parameter errors must not be reported unless the objective/noise model supports that interpretation. Otherwise use profile, ensemble, bootstrap or search-domain sensitivity intervals and propagate them to observables.

## 7. Immediate next step

Do **not** continue with a literature-energy gate or a more complicated exchange fit.

Next:

1. construct the Layer-A symmetry/single-ion constraint map;
2. construct the Layer-B TAIPAN observability map;
3. use those maps to define the next PCM/CrysFieldExplorer search domains and censored/non-detection handling;
4. only then launch a new global search/refinement cycle.

The current 56 candidates remain available as diagnostic benchmarks for testing the redesigned constraints and forward model.
