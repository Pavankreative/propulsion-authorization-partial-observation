# Justified Propulsion Activation Under Partial Observation

**Computational research repository** · Version 3.0.0 · 28 November 2026  
**Author:** Pavan Kumar Karsinapu · Independent Researcher, India

This repository contains the computational artefacts supporting research into justified propulsion activation in low-cost electric-vehicle retrofits when the controller has only partial, delayed, or uncertain observations of the physical system.

The work uses the RAIDER SAI electric two-wheeler retrofit as its engineering case. It studies what a controller can legitimately infer from voltage, wheel-motion, command, and timing observations; how a reference authorization controller behaves over a finite input space; and what bounds can be established when a wheel pickup produces no pulse for a specified interval.

> **Evidence boundary.** The repository combines mathematical derivations, executable reference models, exhaustive or bounded computational analyses, generated data, and transcriptions or aggregates from previously reported prototype observations. It is not a new physical test campaign. The archive does not contain the original controller firmware, cycle-level switching traces, or original instrument records. Computational reproduction must not be described as independent experimental validation.

## Research questions and computational components

### 1. Reference authorization controller (`control/`)

The controller is represented as a seven-state reference model with eight Boolean input predicates. The model enumerates the complete one-frame input/state assignment space and checks the resulting state transitions and new enable edges. A separate timed adapter examines discrete event sequences and endpoint combinations under bounded temporal assumptions.

The archive includes the baseline reference model, timed adapter, scenario definitions, bounded-search implementation, output tables, witness traces, qualitative FMEA mapping, and tests. The supplied computations report 1,792 one-frame assignments, eight new enable edges, 458,752 two-frame checks, and a bounded depth-five timed exploration. The timed exploration is a finite, discrete abstraction; it is not an unbounded proof of the historical firmware or a complete verification of a deployed controller.

Fifteen adversarial scenario classes and 138 parameter candidates are represented in the model. Seven scenario classes admit modelled physical-history counterexamples under their stated assumptions. These are counterexamples in a model, not results of physical fault-injection experiments.

### 2. Objective–Evidence–Justification analysis (`theory/`)

The theory scripts construct observation-equivalence cells: physical histories that produce the same modelled observations. They evaluate whether a policy can soundly grant propulsion when the observation cell contains both safe and unsafe histories. Generated CSVs preserve the history cells, policy summaries, qualification boundaries, timing transcription check, and published wheel-table arithmetic comparisons.

The model formalizes the distinction between an observed signal and the physical objective that the signal is intended to support. Its conclusions are conditional on the stated history classes, sensor/interface assumptions, and policy definitions.

### 3. Wheel-pulse observability (`wheel/`)

The wheel model examines physical motion histories that can produce identical accepted Hall-pulse observations, including phase effects, missed pulses, gaps, reversals, delayed onset, and different nominal tyre scenarios. It includes the generation scripts, input geometry, trace and scenario tables, calculated envelopes, decisions, and figures.

The two geometry cases use nominal donor-tyre specifications with the explicit approximation that nominal tyre section height equals nominal section width. The installed Hall-sensor wheel has not been established from the surviving records. These are illustrative geometric scenarios, not measured loaded rolling circumferences. No physical vehicle acceleration cap is asserted by the model.

### 4. Conditional terminal-speed bound (`terminal_bound/`)

For unidirectional motion subject to a one-sided acceleration bound \(A\), a pulse spacing or travel distance \(d\), and a pulse-free interval \(T\), the model considers the minimum distance needed to reach terminal speed \(u\):

\[
M_A(u,T)=\int_0^T \max(0,u-As)\,ds.
\]

Inverting this relation gives the conditional terminal-speed ceiling

\[
U(d,T,A)=
\begin{cases}
\sqrt{2Ad}, & d < AT^2/2,\\[2pt]
d/T+AT/2, & d \ge AT^2/2.
\end{cases}
\]

The scripts compare the analytical expression with finite-mesh optimization checks and generate the tabulated envelope and plots. This bound is conditional on the assumed motion direction, acceleration bound, geometry, and observation interval. The archive does not establish a measured acceleration cap for RAIDER SAI.

### 5. Historical evidence calculations (`evidence/`)

This component recalculates the supplied voltage and speed comparison transcriptions, historical timing entries, aggregate endurance figures, voltage-decision cases, and voltage sensitivity scenarios. The `inputs/` directory contains transcribed values and explicitly labelled scenario assumptions. The `outputs/` directory contains recalculated checks, summary tables, and sensitivity results.

The underlying historical materials have important limits:

- Eight voltage comparison pairs are transcribed. All recorded indicated values are below the corresponding reference values; the sample does not establish a guaranteed uncertainty bound or validate the 42 V threshold margin below the observed reference range.
- Nine speed comparison pairs are transcribed. The largest reported relative discrepancy is 3.0%; the sample does not test the 0.5 km/h wheel-motion threshold.
- Fifty stopwatch entries record command-to-audible-click timing. They are not instrumented electrical or relay-contact timing measurements. The surviving timing transcription and a historical aggregate standard deviation are not fully reconciled.
- The reported endurance aggregate is 4,998 successful switching cycles out of 5,000. The original cycle-level trace and the failure-edge mechanisms are unavailable; this aggregate must not be interpreted as a fleet reliability estimate or a verified failure-rate model.

The voltage, speed, timing, and endurance records belong to the same earlier RAIDER SAI prototype campaign. The data are transcriptions or aggregates, not independently authenticated original laboratory records. They are not an independent replication of the related hardware-implementation study.

## Repository publication status

The overview README, data dictionary, reproducibility report, citation metadata, Zenodo metadata draft, and pinned dependency list are committed in this repository. The complete executable computational archive (models, tests, transcribed inputs, generated outputs, and figures) has been prepared as a separate ZIP package but is **not yet uploaded to this GitHub repository**. Therefore, the module descriptions and reproduction commands below document the prepared archive; they are not evidence that those directories are already present in the current GitHub tree. Treat this repository as an incomplete code/data release until the archive or its extracted contents are added.

## Repository layout

| Path | Contents |
|---|---|
| `control/` | Seven-state reference controller, timed adapter, bounded search, adversarial scenarios, generated outputs, and tests |
| `theory/` | OEJ observation-cell and policy analysis, scripts, generated CSVs, and tests |
| `wheel/` | Wheel-pulse observability model, nominal geometry cases, scenario traces, data tables, figures, and tests |
| `terminal_bound/` | Conditional terminal-speed bound, numerical optimization check, generated envelope, and tests |
| `evidence/` | Historical transcriptions, labelled sensitivity assumptions, recalculation scripts, generated checks, and tests |
| `DATA_DICTIONARY.md` | Field-level definitions and units for the principal CSV datasets |
| `REPRODUCIBILITY.md` | Recorded environment, checksum, test, and reproduction information |
| `CITATION.cff` | Citation metadata for the archive |

| `SHA256SUMS` | SHA-256 digests for files in the computational archive |
| `reproduce.py` | Top-level reproduction entry point |
| `requirements.txt` | Pinned Python dependencies |

## Reproduce the analyses

The recorded reference environment is CPython 3.12 with the package versions pinned in `requirements.txt`. A clean virtual environment is recommended.

```bash
python -m venv .venv
```

Activate the environment, then install the dependencies:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Then install and run:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python reproduce.py
```

The entry point rebuilds the computational datasets, plots, and checks, then runs the five test suites. The reproduction process writes generated outputs into the project directories. Keep an untouched copy of the distributed release when comparing generated results with the originally supplied files. Rendering metadata may vary across environments; compare numerical content and test outcomes rather than expecting every binary plot or PDF to be byte-identical.

Individual modules also expose their own `run.py`, `generate.py`, or test entry points. See the corresponding directory README files and `REPRODUCIBILITY.md` for module-specific instructions and recorded checks.

## Interpretation and limitations

1. **Reference model versus implementation.** The seven-state controller is a formal reference abstraction. The archive does not establish that the historical prototype firmware implemented this exact model.
2. **Bounded analysis versus unbounded verification.** The timed search is bounded by its event depth, alphabet, discrete clock representation, and enumerated endpoint space. Report it as bounded computational exploration.
3. **Modelled counterexamples versus physical fault injection.** A generated witness shows that a model property fails under a selected model history and assumptions. It does not show that the corresponding fault was induced on the physical vehicle.
4. **Transcription versus primary record.** Historical comparison values and aggregate counts are transcribed or recovered values. Original instrument files, firmware, and full cycle-level traces are unavailable.
5. **Nominal scenario versus measured vehicle parameter.** Tyre dimensions, rolling geometry, acceleration caps, observation horizons, and uncertainty budgets used in model scenarios are nominal or assumed unless explicitly identified otherwise.
6. **No independent replication.** The historical observations are shared with a related RAIDER SAI hardware-implementation research manuscript and must not be presented as a second independent physical campaign.
7. **No new physical results.** All outputs in this repository are calculated, simulated, or generated from supplied transcriptions and assumptions. They are not new measurements.

## Download the complete research materials

The complete computational package is committed in this repository as [`Propulsion_Authorization_GitHub_Repository_v3.0.0.zip`](Propulsion_Authorization_GitHub_Repository_v3.0.0.zip). Download that ZIP and extract it to a writable directory to access all 88 files, including the executable Python models, tests, transcribed inputs, generated CSV outputs, figures, source scripts, and checksum manifest. The research subdirectories are packaged inside this ZIP rather than expanded into the repository root.

## Data provenance and reuse

The `evidence/inputs/` values are historical transcriptions or aggregate entries. The `wheel/`, `control/`, `theory/`, and `terminal_bound/` datasets are generated from the disclosed model code, parameters, and assumptions. A subset of comparison fixtures preserves audit results derived from earlier document tables; recreating those document-forensic comparisons requires the private source documents and is not part of the public reproduction workflow.

No explicit open-source or data-reuse licence has been selected for this repository at the time of this release. Public visibility on GitHub does not itself grant permission to redistribute, modify, or reuse the code or data. Rights to legacy project materials should be confirmed before a licence is added or the archive is deposited with a permissive reuse licence.

## Citation

Please cite this GitHub-hosted computational package using the title, author, and version in `CITATION.cff`. No DOI is used for this GitHub-only release. For version-specific reproducibility, cite the repository URL together with the commit SHA or the exact downloadable archive filename.

**Repository:** https://github.com/Pavankreative/propulsion-authorization-partial-observation

## Contact

Pavan Kumar Karsinapu  
Independent Researcher  
India
